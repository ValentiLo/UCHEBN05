# Диаграмма последовательности: Graceful Shutdown (IS-09)

Раздел оформляет **детальную диаграмму последовательности** для сценария корректного завершения работы сервера. Это расширение IS-09 из предыдущего раздела с полной проработкой порядка действий, таймаутов и обработки ошибок.

Основа — диаграмма состояний `GameSession` (переход `Active → Aborted`), спецификация UC-06 (A1) и диаграмма компонентов.

---

## 1. Назначение и границы

### 1.1. Что моделируется
- **Корректное завершение** серверного процесса по сигналу ОС (`SIGINT`, `SIGTERM`).
- Порядок освобождения ресурсов: таймеры → уведомления → сокеты → процесс.
- Обработка зависаний на каждом шаге (таймауты).

### 1.2. Что НЕ моделируется
- Штатное завершение боя по победе (это IS-01, переход `Active → Finished`).
- Аварийное падение процесса (это IS-08, `Active → Aborted` через `fatal`).
- Перезапуск сервера (вне рамок практикума).

### 1.3. Ключевое отличие от «просто kill»
| Аспект | `kill -9` (SIGKILL) | Graceful shutdown (SIGINT/SIGTERM) |
|--------|---------------------|-------------------------------------|
| Таймеры | Обрываются | Останавливаются явно |
| Клиенты | Теряют соединение молча | Получают `GAME_OVER {reason}` |
| WebSocket | RST | Корректный close-frame (1001) |
| Логи | Могут потеряться | Дописываются (flush) |
| Ресурсы | Утечка | Освобождены |

---

## 2. Диаграмма последовательности (основной поток)

```mermaid
sequenceDiagram
    autonumber
    actor OS as ОС (SIGINT/SIGTERM)
    participant SRV as Server
    participant LOOP as GameLoop
    participant SESS as GameSession
    participant WS as WebSocketServer
    participant CLI as Клиенты (Agent×2 + Console)
    participant LOG as Logger

    Note over SRV,LOOP: state = Active, interval идёт

    OS->>SRV: SIGINT (Ctrl+C)
    SRV->>SRV: isShuttingDown = true
    SRV->>LOG: info("shutdown initiated")

    rect rgb(255, 245, 230)
        Note over SRV,LOOP: Шаг 1 — остановить симуляцию
        SRV->>LOOP: stopInterval()
        LOOP-->>SRV: intervalId cleared
        Note over LOOP: новые tick() не запускаются
    end

    rect rgb(230, 245, 255)
        Note over SRV,WS: Шаг 2 — уведомить клиентов
        SRV->>WS: broadcast(GAME_OVER {reason:"shutdown"})
        WS-->>CLI: GAME_OVER {reason:"shutdown"}
        Note over CLI: клиенты корректно завершают работу
    end

    rect rgb(230, 255, 230)
        Note over SRV,WS: Шаг 3 — закрыть сокеты
        SRV->>WS: closeAll(code=1001, reason="server shutdown")
        WS-->>CLI: close frame (1001)
        CLI-->>WS: close ack
        WS-->>SRV: all connections closed
    end

    rect rgb(255, 230, 230)
        Note over SRV,LOG: Шаг 4 — финализация
        SRV->>SESS: markAborted("shutdown")
        SRV->>LOG: info("shutdown complete")
        SRV->>LOG: flush()
    end

    SRV->>OS: process.exit(0)
```

---

## 3. Детальная диаграмма (с таймаутами и ошибками)

```mermaid
sequenceDiagram
    autonumber
    actor OS as ОС
    participant SRV as Server
    participant LOOP as GameLoop
    participant WS as WebSocketServer
    participant CLI as Клиенты
    participant LOG as Logger

    OS->>SRV: SIGINT
    SRV->>SRV: if (isShuttingDown) return
    SRV->>SRV: isShuttingDown = true

    SRV->>LOOP: stopInterval()
    LOOP-->>SRV: ok

    SRV->>WS: broadcast(GAME_OVER)
    alt broadcast успешен
        WS-->>CLI: GAME_OVER
        WS-->>SRV: ok
    else клиент не отвечает
        WS-->>SRV: timeout(2s) per client
        SRV->>LOG: warn("client X did not ack")
    end

    SRV->>SRV: startShutdownTimer(5s)

    SRV->>WS: closeAll(1001)
    alt все закрылись < 5s
        WS-->>SRV: all closed
        SRV->>SRV: cancelShutdownTimer()
    else таймаут 5s
        SRV->>LOG: error("close timeout, forcing exit")
        SRV->>OS: process.exit(1)
    end

    SRV->>LOG: info("shutdown complete")
    SRV->>LOG: flush()
    SRV->>OS: process.exit(0)
```

---

## 4. Пошаговая спецификация

### Шаг 0. Получение сигнала

| Аспект | Значение |
|--------|----------|
| **Сигналы** | `SIGINT` (Ctrl+C), `SIGTERM` (docker stop, systemd) |
| **Обработчик** | `process.on('SIGINT', handler)` |
| **Защита от повторного входа** | Флаг `isShuttingDown` |
| **Лог** | `info("shutdown initiated")` |

```typescript
let isShuttingDown = false;

function onShutdown(signal: string): void {
  if (isShuttingDown) return;
  isShuttingDown = true;
  logger.info(`shutdown initiated (${signal})`);
  void gracefulShutdown();
}

process.on('SIGINT',  () => onShutdown('SIGINT'));
process.on('SIGTERM', () => onShutdown('SIGTERM'));
```

> ⚠️ **Повторный Ctrl+C** во время shutdown — игнорируется (флаг). Это защищает от двойного освобождения ресурсов.

---

### Шаг 1. Остановка игрового цикла

| Аспект | Значение |
|--------|----------|
| **Действие** | `clearInterval(intervalId)` |
| **Почему первым** | Прекратить мутацию состояния до уведомления клиентов |
| **Инвариант** | После шага 1 `tick()` больше не вызывается |
| **Ошибка** | Не бросает исключений; идемпотентен |

```typescript
if (intervalId !== null) {
  clearInterval(intervalId);
  intervalId = null;
  logger.info('game loop stopped');
}
```

**Порядок важен:** если сначала закрыть WS, а потом остановить цикл — `tick()` может попытаться broadcast в закрытые сокеты.

---

### Шаг 2. Уведомление клиентов

| Аспект | Значение |
|--------|----------|
| **Сообщение** | `{type:"GAME_OVER", reason:"shutdown", winner:null}` |
| **Семантика** | Не победа, а прерывание |
| **Таймаут на клиента** | 2 с (не блокировать shutdown) |
| **Ошибка** | Лог `warn`, продолжаем |

```typescript
const notice = { type: 'GAME_OVER', reason: 'shutdown', winner: null };
for (const client of clients) {
  if (client.readyState === WebSocket.OPEN) {
    client.send(JSON.stringify(notice));
  }
}
```

**Почему `winner: null`:** бой не завершён по правилам (нет победителя). Клиент должен отличить это от ничьей (`winner: 0`).

---

### Шаг 3. Закрытие WebSocket-соединений

| Аспект | Значение |
|--------|----------|
| **Код закрытия** | `1001` (Going Away) |
| **Причина** | `"server shutdown"` |
| **Порядок** | Сначала `close()`, затем ждём `close`-события |
| **Таймаут** | 5 с на всё |
| **Ошибка** | Форсированный выход `exit(1)` |

```typescript
async function closeAll(code = 1001, reason = 'server shutdown'): Promise<void> {
  const closes = [...clients].map(c => new Promise<void>(resolve => {
    if (c.readyState === WebSocket.CLOSED) return resolve();
    c.once('close', () => resolve());
    c.close(code, reason);
  }));
  await Promise.all(closes);
}
```

**Коды закрытия WebSocket (RFC 6455):**

| Код | Значение | Когда использовать |
|-----|----------|-------------------|
| 1000 | Normal closure | Штатное завершение боя |
| **1001** | **Going Away** | **Graceful shutdown сервера** |
| 1008 | Policy Violation | Лимит клиентов |
| 1011 | Internal Error | Fatal error |

---

### Шаг 4. Финализация

| Действие | Назначение |
|----------|-----------|
| `session.markAborted("shutdown")` | Зафиксировать состояние в логах/метриках |
| `logger.info("shutdown complete")` | Финальная запись |
| `logger.flush()` | Дописать буферы на диск (pino/winston) |
| `process.exit(0)` | Выход с кодом успеха |

---

## 5. Таймауты и защита от зависаний

### 5.1. Матрица таймаутов

| Этап | Таймаут | Действие при истечении |
|------|---------|-----------------------|
| Broadcast `GAME_OVER` | 2 с на клиента | Лог `warn`, идём дальше |
| Закрытие WS | 5 с суммарно | `process.exit(1)` |
| Flush логов | 1 с | `process.exit(1)` |

### 5.2. Общий watchdog

```typescript
const watchdog = setTimeout(() => {
  logger.error('shutdown timeout, forcing exit');
  process.exit(1);
}, 10_000);
watchdog.unref(); // не держит event loop
```

> **10 секунд** — предельное время на весь graceful shutdown. Если что-то зависло — принудительный выход, чтобы не блокировать `docker stop` / systemd.

### 5.3. Почему таймауты обязательны

| Без таймаута | С таймаутом |
|--------------|-------------|
| Зависший клиент блокирует shutdown навсегда | Через 5 с — принудительный выход |
| `docker stop` убивает через 10 с (SIGKILL) | Успеваем корректно закрыться |
| Риск «зомби»-процесса | Гарантированное завершение |

---

## 6. Обработка ошибок на каждом шаге

| Шаг | Возможная ошибка | Обработка |
|-----|-----------------|-----------|
| 0 | Повторный сигнал | Игнор (флаг `isShuttingDown`) |
| 1 | `clearInterval` с `null` | Проверка `if (intervalId !== null)` |
| 2 | `send()` в закрытый сокет | Проверка `readyState === OPEN` |
| 2 | Клиент не отвечает | Таймаут 2 с, лог `warn` |
| 3 | `close()` завис | Watchdog 5 с → `exit(1)` |
| 4 | Ошибка flush | Лог в stderr, `exit(1)` |

---

## 7. Диаграмма состояний процесса (state machine)

```mermaid
stateDiagram-v2
    [*] --> Running

    Running --> ShuttingDown : SIGINT / SIGTERM
    note right of ShuttingDown
        isShuttingDown = true
        повторные сигналы игнорируются
    end note

    ShuttingDown --> StoppingLoop : entry / stopInterval()
    StoppingLoop --> Notifying : loop stopped
    Notifying --> Closing : broadcast sent
    Closing --> Finalizing : all closed
    Finalizing --> [*] : exit(0)

    Notifying --> Closing : timeout(2s)
    Closing --> ForcedExit : timeout(5s)
    ForcedExit --> [*] : exit(1)

    Running --> ForcedExit : uncaught exception
    note right of ForcedExit
        аварийный выход
        лог в stderr
    end note
```

---

## 8. Диаграмма деятельности (activity)

```mermaid
flowchart TD
    S([SIGINT/SIGTERM]) --> A{isShuttingDown?}
    A -- Да --> Z1([игнорировать])
    A -- Нет --> B[isShuttingDown = true]
    B --> C[log: shutdown initiated]
    C --> D[clearInterval]
    D --> E[log: loop stopped]
    E --> F[watchdog = 10s]
    F --> G[broadcast GAME_OVER]
    G --> H{все клиенты ответили?}
    H -- Нет --> I[log warn, ждать 2с]
    H -- Да --> J[closeAll: 1001]
    I --> J
    J --> K{все закрылись < 5с?}
    K -- Да --> L[clearWatchdog]
    K -- Нет --> M[log error]
    M --> N([exit 1])
    L --> O[session.markAborted]
    O --> P[log: shutdown complete]
    P --> Q[logger.flush]
    Q --> R([exit 0])
```

---

## 9. Псевдокод полной реализации

```typescript
class Server {
  private isShuttingDown = false;
  private intervalId: NodeJS.Timeout | null = null;

  init(): void {
    process.on('SIGINT',  () => this.shutdown('SIGINT'));
    process.on('SIGTERM', () => this.shutdown('SIGTERM'));
  }

  async shutdown(signal: string): Promise<void> {
    if (this.isShuttingDown) return;
    this.isShuttingDown = true;
    logger.info(`shutdown initiated (${signal})`);

    const watchdog = setTimeout(() => {
      logger.error('shutdown timeout, forcing exit');
      process.exit(1);
    }, 10_000);
    watchdog.unref();

    try {
      // Шаг 1: остановить цикл
      if (this.intervalId !== null) {
        clearInterval(this.intervalId);
        this.intervalId = null;
        logger.info('game loop stopped');
      }

      // Шаг 2: уведомить клиентов
      const notice = JSON.stringify({
        type: 'GAME_OVER', reason: 'shutdown', winner: null
      });
      for (const client of this.clients) {
        if (client.readyState === WebSocket.OPEN) {
          client.send(notice);
        }
      }
      logger.info(`notified ${this.clients.size} clients`);

      // Шаг 3: закрыть WS
      await this.closeAll(1001, 'server shutdown');
      logger.info('all connections closed');

      // Шаг 4: финализация
      this.session.markAborted('shutdown');
      logger.info('shutdown complete');
      logger.flush();

      clearTimeout(watchdog);
      process.exit(0);
    } catch (err) {
      logger.error(`shutdown failed: ${err}`);
      process.exit(1);
    }
  }

  private closeAll(code: number, reason: string): Promise<void> {
    const closes = [...this.clients].map(c =>
      new Promise<void>(resolve => {
        if (c.readyState === WebSocket.CLOSED) return resolve();
        c.once('close', () => resolve());
        c.close(code, reason);
      })
    );
    return Promise.race([
      Promise.all(closes).then(() => {}),
      new Promise<void>((_, reject) =>
        setTimeout(() => reject(new Error('close timeout')), 5_000)
      )
    ]);
  }
}
```

---

## 10. Поведение клиентов при получении shutdown

### 10.1. Агент

```typescript
ws.on('message', raw => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'GAME_OVER' && msg.reason === 'shutdown') {
    console.log('Сервер завершает работу, выходим');
    process.exit(0);
  }
});
```

### 10.2. Наблюдатель

```typescript
ws.on('message', raw => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'GAME_OVER' && msg.reason === 'shutdown') {
    console.log('\n⏹ Сервер остановлен оператором');
    process.exit(0);
  }
});
```

### 10.3. Что видит пользователь

| Клиент | До shutdown | После |
|--------|-------------|-------|
| Agent | Отправляет команды | `"Сервер завершает работу"`, exit 0 |
| Console | Рисует поле | `"⏹ Сервер остановлен"`, exit 0 |
| Оператор | Видит логи | `shutdown complete`, exit 0 |

---

## 11. Сравнение сценариев завершения

| Сценарий | Триггер | Переход состояния | Клиенты | Код выхода |
|----------|---------|-------------------|---------|-----------|
| **IS-09 (этот)** | SIGINT/SIGTERM | Active → Aborted | `GAME_OVER {reason:shutdown}` | 0 |
| IS-01 (победа) | `winner ≠ null` | Active → Finished | `GAME_OVER {winner:1\|2}` | 0 |
| IS-05 (ничья) | `winner = 0` | Active → Finished | `GAME_OVER {winner:0}` | 0 |
| IS-08 (fatal) | Exception | Active → Aborted | `GAME_OVER {reason:fatal}` | 1 |
| SIGKILL | `kill -9` | — (обрыв) | Молча теряют связь | 137 |

---

## 12. Трассируемость

| Элемент диаграммы | Use Case | Компонент | Код |
|-------------------|----------|-----------|-----|
| `SIGINT` handler | UC-06 A1 | Server | `process.on('SIGINT')` |
| `stopInterval()` | UC-06 | GameLoop | `clearInterval` |
| `broadcast(GAME_OVER)` | UC-06 | WS Outbound | `send(notice)` |
| `closeAll(1001)` | UC-06 | WS Adapter | `client.close(1001)` |
| `markAborted` | Диаграмма состояний | GameSession | `state = 'Aborted'` |
| `exit(0)` | UC-06 | Server | `process.exit(0)` |

---

## 13. Ключевые проектные решения

| Решение | Альтернатива | Обоснование |
|---------|-------------|-------------|
| Порядок: loop → notify → close → exit | close → loop → exit | Иначе `tick()` пишет в закрытые сокеты |
| Код закрытия 1001 | 1000 | 1001 семантически точнее: «сервер уходит» |
| `reason: "shutdown"` в GAME_OVER | Просто close | Клиент должен отличить от победы |
| Таймаут 5 с на закрытие | Ждать бесконечно | Защита от зависших клиентов |
| Watchdog 10 с | Нет | Гарантия завершения (docker stop ждёт 10 с) |
| Флаг `isShuttingDown` | Нет | Защита от двойного SIGINT |
| `process.exit(0)` явный | Неявный выход | Контроль кода выхода (CI/CD) |

---

## 14. Итог раздела

| Аспект | Результат |
|--------|-----------|
| **Диаграмм** | 3 (последовательности основной, детальный; состояний; деятельности) |
| **Этапов shutdown** | 4 (loop → notify → close → finalize) |
| **Таймаутов** | 3 (2 с, 5 с, 10 с) |
| **Обработчиков сигналов** | 2 (`SIGINT`, `SIGTERM`) |
| **Кодов выхода** | 2 (0 — штатно, 1 — ошибка) |
| **Трассируемость** | UC-06 A1, диаграмма состояний, компоненты |

Диаграмма **замыкает эксплуатационную модель**: показывает, как система корректно завершает работу без потери данных и «висящих» клиентов. Это последний «динамический» артефакт перед переходом к **плану тестирования** и **руководству оператора**.

**Полный комплект проектной документации:**
1. ✅ Анализ предметной области
2. ✅ Use Case-диаграмма
3. ✅ Спецификации сценариев (ГОСТ 34 / UML)
4. ✅ Диаграмма классов (статика домена)
5. ✅ Диаграмма состояний `GameSession`
6. ✅ Диаграмма компонентов и развёртывания
7. ✅ Диаграммы последовательности для интеграционных сценариев
8. ✅ **Graceful shutdown (IS-09)**
