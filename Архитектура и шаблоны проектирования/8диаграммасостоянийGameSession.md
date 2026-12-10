# Диаграмма состояний `GameSession` (жизненный цикл боя)

Раздел оформляет **динамическую модель** жизненного цикла игровой сессии в нотации **UML State Machine Diagram**. Основа — спецификации сценариев (UC-05, UC-06, UC-07) и диаграмма классов.

Документ включает: обзорную диаграмму, детальные состояния, переходы, guard-условия, действия, инварианты и трассируемость.

---

## 1. Назначение и границы

### 1.1. Что моделируется
Жизненный цикл **одной игровой сессии** (`GameSession`) — от создания до уничтожения. Объект управления — класс `GameSession` из прикладного слоя.

### 1.2. Ключевые вопросы, на которые отвечает диаграмма
- В каком состоянии может находиться сессия?
- Какие события вызывают переходы?
- Какие guard-условия должны выполняться?
- Какие действия выполняются при входе/выходе/переходе?
- Что происходит при аномалиях (обрыв, таймаут, ничья)?

### 1.3. Связь с другими артефактами
| Артефакт | Связь |
|----------|-------|
| Use Case (UC-05, UC-06, UC-07) | Триггеры переходов |
| Диаграмма классов | `GameSession`, `Battlefield` |
| Бизнес-правила | Guard-условия (BR-14, BR-15) |
| API-протокол | События (`STATE`, `GAME_OVER`) |

---

## 2. Обзорная диаграмма состояний

```mermaid
stateDiagram-v2
    [*] --> Created : new GameSession()

    Created --> Waiting : start()
    note right of Created
        Поле не инициализировано
        Клиентов нет
    end note

    Waiting --> Active : bothPlayersConnected
    note right of Waiting
        Поле инициализировано
        Флотилии расставлены
        Ждём 2 агентов
    end note

    Active --> Active : tick() / winner=null
    note right of Active
        setInterval(300ms)
        tick → broadcast STATE
    end note

    Active --> Finished : winner≠null
    note right of Finished
        GAME_OVER отправлен
        setInterval остановлен
    end note

    Waiting --> Aborted : timeout / operatorStop
    Active --> Aborted : operatorStop / fatalError

    Finished --> [*] : cleanup()
    Aborted --> [*] : cleanup()
```

![Обзорная_диаграмма_состояний](Обзорная_диаграмма_состояний.png)

---

## 3. Детальная диаграмма (с действиями и guard-условиями)

```mermaid
stateDiagram-v2
    [*] --> Created

    state "Created\n(Создана)" as Created {
        [*] --> InitField : entry / initBattlefield()
        InitField --> FleetReady : addShips(P1) + addShips(P2)
        FleetReady --> [*]
    }

    state "Waiting\n(Ожидание игроков)" as Waiting {
        [*] --> Listen : entry / openWebSocket()
        Listen --> Listen : clientConnected / registerClient
        Listen --> BothReady : connectedCount == 2
        BothReady --> [*]
    }

    state "Active\n(Активный бой)" as Active {
        [*] --> Ticking : entry / startInterval(300ms)
        Ticking --> Ticking : tick() [winner == null] / broadcast(STATE)
        Ticking --> GameEnding : tick() [winner != null]
        GameEnding --> [*]
    }

    state "Finished\n(Завершена)" as Finished {
        [*] --> Notify : entry / broadcast(GAME_OVER)
        Notify --> Stopped : stopInterval()
        Stopped --> [*]
    }

    state "Aborted\n(Прервана)" as Aborted {
        [*] --> LogAbort : entry / log("aborted", reason)
        LogAbort --> [*]
    }

    Created --> Waiting : start() / initField, openWS
    Waiting --> Active : bothPlayersConnected / startInterval
    Active --> Finished : winner != null / stopInterval, broadcast
    Waiting --> Aborted : timeout(60s) / log
    Active --> Aborted : fatalError / log
    Finished --> [*] : cleanup()
    Aborted --> [*] : cleanup()
```

![Детальнаядиаграмма](Детальнаядиаграмма.png)

> 💡 В нотации UML: `event [guard] / action`. Например: `tick() [winner == null] / broadcast(STATE)`.

---

## 4. Спецификация состояний

### 4.1. Состояние `Created` (Создана)

| Поле | Значение |
|------|----------|
| **Имя** | Created |
| **Тип** | Начальное (initial) |
| **Описание** | Объект `GameSession` создан, но поле боя не инициализировано |
| **Входное действие** | — (или `new GameSession()`) |
| **Внутренние действия** | `entry / initBattlefield()` — создать `Battlefield(20,20)` |
| **Выходное действие** | `exit / log("session created")` |
| **Инвариант** | `battlefield == null` до entry; `!= null` после entry |
| **Допустимые события** | `start()` |
| **Недопустимые события** | `tick()`, `command()`, `winner()` — игнорируются |

**Внутренние подсостояния:**
1. `InitField` — создание поля.
2. `FleetReady` — расстановка 3 кораблей P1 + 3 кораблей P2 (`addShip`).

---

### 4.2. Состояние `Waiting` (Ожидание игроков)

| Поле | Значение |
|------|----------|
| **Имя** | Waiting |
| **Тип** | Составное (composite) |
| **Описание** | Поле готово, WebSocket открыт, ожидается подключение двух агентов |
| **Входное действие** | `entry / openWebSocket(8080)` |
| **Внутренние действия** | `clientConnected / registerClient(client)` |
| **Выходное действие** | `exit / log("both players connected")` |
| **Инвариант** | `connectedCount ≤ 2` |
| **Таймаут** | 60 секунд (guard на переход в `Aborted`) |

**Внутренние подсостояния:**
1. `Listen` — ожидание подключений; счётчик `connectedCount` растёт.
2. `BothReady` — `connectedCount == 2`, готов к старту.

**Альтернативы:**
- Если пришёл только 1 агент → остаётся в `Listen`.
- Если подключился наблюдатель — не считается игроком (не влияет на `connectedCount`).
- Таймаут 60 с → переход в `Aborted`.

---

### 4.3. Состояние `Active` (Активный бой)

| Поле | Значение |
|------|----------|
| **Имя** | Active |
| **Тип** | Составное (composite) |
| **Описание** | Идёт бой; каждые 300 мс выполняется `tick()`, состояние рассылается клиентам |
| **Входное действие** | `entry / startInterval(tick, 300)` |
| **Внутренние действия** | `tick() [winner == null] / battlefield.tick(); broadcast(STATE)` |
| **Выходное действие** | `exit / stopInterval()` |
| **Инвариант** | `battlefield != null && !gameOver` |
| **Допустимые события** | `tick()`, `command()`, `clientDisconnected()` |

**Внутренние подсостояния:**
1. `Ticking` — циклический такт симуляции.
2. `GameEnding` — победитель определён, идёт подготовка к завершению.

**Обработка команд в состоянии `Active`:**
```
command(cmd) / validate + apply to battlefield
```
> ⚠️ Команды принимаются **только** в `Active`. В `Waiting`/`Finished` — игнорируются.

**Разрыв соединения в `Active`:**
- Если отключился агент — бой **продолжается**, корабли «замирают».
- Если отключились оба — переход в `Aborted` (нет смысла симулировать).

---

### 4.4. Состояние `Finished` (Завершена)

| Поле | Значение |
|------|----------|
| **Имя** | Finished |
| **Тип** | Конечное (final-ish, до cleanup) |
| **Описание** | Бой окончен, определён победитель, клиенты уведомлены |
| **Входное действие** | `entry / broadcast(GAME_OVER {winner})` |
| **Внутренние действия** | `entry / log("game finished", winner)` |
| **Выходное действие** | `exit / closeConnections()` |
| **Инвариант** | `winner != null && gameOver == true` |
| **Допустимые события** | `cleanup()` |
| **Недопустимые события** | `tick()`, `command()` — игнорируются |

**Внутренние подсостояния:**
1. `Notify` — рассылка `GAME_OVER`.
2. `Stopped` — интервал остановлен, ожидание закрытия.

---

### 4.5. Состояние `Aborted` (Прервана)

| Поле | Значение |
|------|----------|
| **Имя** | Aborted |
| **Тип** | Конечное (аномальное) |
| **Описание** | Сессия прервана до завершения (таймаут, ошибка, сигнал оператора) |
| **Входное действие** | `entry / log("aborted", reason)` |
| **Внутренние действия** | `entry / broadcast(GAME_OVER {winner: null, reason})` (опц.) |
| **Выходное действие** | `exit / closeConnections()` |
| **Инвариант** | `winner == null` |
| **Допустимые события** | `cleanup()` |

**Причины перехода в `Aborted`:**
| Причина | Из состояния | Guard |
|---------|--------------|-------|
| Таймаут ожидания | Waiting | `elapsed > 60s` |
| Ctrl+C оператора | Waiting, Active | `signal SIGINT` |
| Фатальная ошибка симуляции | Active | `exception in tick()` |
| Отключение обоих агентов | Active | `connectedPlayers == 0` |

---

## 5. Таблица переходов

| № | Из | Событие | Guard | Действие | В |
|---|----|---------|-------|----------|---|
| T1 | [*] | `new GameSession()` | — | `initBattlefield()` | Created |
| T2 | Created | `start()` | `battlefield != null` | `openWebSocket()` | Waiting |
| T3 | Waiting | `clientConnected` | `role == "agent"` | `registerClient()` | Waiting (self) |
| T4 | Waiting | `bothPlayersConnected` | `connectedCount == 2` | `startInterval()` | Active |
| T5 | Waiting | `timeout` | `elapsed > 60s` | `log("timeout")` | Aborted |
| T6 | Active | `tick()` | `winner == null` | `battlefield.tick(); broadcast(STATE)` | Active (self) |
| T7 | Active | `tick()` | `winner != null` | `broadcast(GAME_OVER)` | Finished |
| T8 | Active | `command(cmd)` | `valid(cmd)` | `apply(cmd)` | Active (self) |
| T9 | Active | `operatorStop` | — | `log("stopped")` | Aborted |
| T10 | Active | `fatalError` | — | `log("error")` | Aborted |
| T11 | Active | `bothAgentsDisconnected` | `connectedPlayers == 0` | `log("no players")` | Aborted |
| T12 | Finished | `cleanup()` | — | `closeConnections()` | [*] |
| T13 | Aborted | `cleanup()` | — | `closeConnections()` | [*] |

---

## 6. Действия (entry / exit / do)

### 6.1. Сводная таблица

| Состояние | entry | do (внутреннее) | exit |
|-----------|-------|-----------------|------|
| Created | `initBattlefield()`, `addShips×6` | — | `log("created")` |
| Waiting | `openWebSocket()` | `registerClient()` | `log("ready")` |
| Active | `startInterval(300)` | `tick()`, `broadcast(STATE)` | `stopInterval()` |
| Finished | `broadcast(GAME_OVER)` | — | `closeConnections()` |
| Aborted | `log(reason)` | — | `closeConnections()` |

### 6.2. Псевдокод жизненного цикла

```typescript
class GameSession {
  private state: 'Created' | 'Waiting' | 'Active' | 'Finished' | 'Aborted' = 'Created';
  private battlefield: Battlefield;
  private intervalId: TimerId | null = null;
  private connectedAgents = 0;

  constructor() {
    this.battlefield = this.initBattlefield();
    this.addFleets();
    this.state = 'Created';
    this.log('created');
  }

  start(): void {
    this.assertState('Created');
    this.openWebSocket();
    this.state = 'Waiting';
  }

  onClientConnected(role: 'agent' | 'observer'): void {
    if (role === 'agent') this.connectedAgents++;
    if (this.state === 'Waiting' && this.connectedAgents === 2) {
      this.startInterval();
      this.state = 'Active';
    }
  }

  private onTick(): void {
    if (this.state !== 'Active') return;
    this.battlefield.tick();
    const winner = this.battlefield.winner();
    if (winner !== null) {
      this.stopInterval();
      this.broadcast({ type: 'GAME_OVER', winner });
      this.state = 'Finished';
      return;
    }
    this.broadcast({ type: 'STATE', data: this.battlefield.snapshot() });
  }

  abort(reason: string): void {
    if (this.state === 'Finished' || this.state === 'Aborted') return;
    this.stopInterval();
    this.log(`aborted: ${reason}`);
    this.state = 'Aborted';
    this.cleanup();
  }

  private cleanup(): void {
    this.closeConnections();
    this.log('cleanup');
  }
}
```

---

## 7. Инварианты жизненного цикла

| ID | Инвариант | Проверка |
|----|-----------|----------|
| INV-01 | `Created → Waiting` только после `battlefield != null` | `assertState` |
| INV-02 | `Active` только при `connectedAgents == 2` | guard T4 |
| INV-03 | `tick()` выполняется только в `Active` | ранний `return` |
| INV-04 | `Finished` только при `winner != null` | guard T7 |
| INV-05 | `Aborted` только при `winner == null` | по построению |
| INV-06 | Интервал активен **только** в `Active` | `startInterval`/`stopInterval` |
| INV-07 | После `Finished`/`Aborted` нет переходов назад | `assertState` |
| INV-08 | `cleanup()` вызывается ровно один раз | флаг `cleaned` |

---

## 8. Матрица «Состояние × Событие»

| Событие \ Состояние | Created | Waiting | Active | Finished | Aborted |
|---------------------|:-------:|:-------:|:------:|:--------:|:-------:|
| `start()` | ✅→Waiting | ❌ | ❌ | ❌ | ❌ |
| `clientConnected` | ❌ | ✅ | ✅ (observer) | ❌ | ❌ |
| `bothPlayersConnected` | ❌ | ✅→Active | ❌ | ❌ | ❌ |
| `tick()` | ❌ | ❌ | ✅ | ❌ | ❌ |
| `command(cmd)` | ❌ | ❌ | ✅ | ❌ | ❌ |
| `winner ≠ null` | ❌ | ❌ | ✅→Finished | ❌ | ❌ |
| `timeout` | ❌ | ✅→Aborted | ❌ | ❌ | ❌ |
| `operatorStop` | ❌ | ✅→Aborted | ✅→Aborted | ❌ | ❌ |
| `fatalError` | ❌ | ✅→Aborted | ✅→Aborted | ❌ | ❌ |
| `cleanup()` | ❌ | ❌ | ❌ | ✅→[*] | ✅→[*] |

> ✅ — обрабатывается; ❌ — игнорируется. Это **защита от недопустимых переходов** (state machine guard).

---

## 9. Диаграмма последовательности: типичный жизненный цикл

```mermaid
sequenceDiagram
    autonumber
    participant OP as Оператор
    participant GS as GameSession
    participant BF as Battlefield
    participant WS as WebSocket
    participant A1 as Агент P1
    participant A2 as Агент P2
    participant OB as Наблюдатель

    OP->>GS: new GameSession()
    GS->>BF: initBattlefield()
    GS->>BF: addShip×6
    Note over GS: state = Created

    OP->>GS: start()
    GS->>WS: openWebSocket(8080)
    Note over GS: state = Waiting

    A1->>WS: connect
    WS->>GS: clientConnected(agent P1)
    GS->>GS: connectedAgents=1

    A2->>WS: connect
    WS->>GS: clientConnected(agent P2)
    GS->>GS: connectedAgents=2
    GS->>GS: startInterval(300)
    Note over GS: state = Active

    loop каждые 300 мс
        GS->>BF: tick()
        BF-->>GS: state
        alt winner == null
            GS->>WS: broadcast(STATE)
            WS-->>A1: STATE
            WS-->>A2: STATE
            WS-->>OB: STATE
        else winner != null
            GS->>GS: stopInterval()
            GS->>WS: broadcast(GAME_OVER)
            WS-->>A1: GAME_OVER
            WS-->>A2: GAME_OVER
            WS-->>OB: GAME_OVER
            Note over GS: state = Finished
        end
    end

    OP->>GS: cleanup()
    GS->>WS: closeConnections()
    Note over GS: state = [*]
```


![ЖИЗНЕНцИклДиаграммапоследовательности](ЖИЗНЕНцИклДиаграммапоследовательности.png)


---

## 10. Обработка аномалий (сценарии отказа)

### 10.1. Агент не подключился вовремя

```
Waiting --(timeout 60s)--> Aborted
```
- Логируется `timeout waiting for players`.
- Клиентам (если есть) отправляется `GAME_OVER {reason: "timeout"}`.
- Ресурсы освобождаются.

### 10.2. Оба агента отключились в бою

```
Active --(connectedPlayers == 0)--> Aborted
```
- Симуляция бессмысленна → прерываем.
- Лог `no active players`.

### 10.3. Фатальная ошибка в `tick()`

```
Active --(exception)--> Aborted
```
- `try/catch` вокруг `tick()`.
- Лог с стектрейсом.
- Остановка интервала.

### 10.4. Оператор нажал Ctrl+C

```
Waiting/Active --(SIGINT)--> Aborted
```
- Graceful shutdown: закрыть WS, лог, выход.
- Не переходит в `Finished` (боя не было завершено).

### 10.5. Ничья

```
Active --(tick(): winner == 0)--> Finished
```
- `winner = 0` — валидное значение, не `null`.
- `GAME_OVER {winner: 0}`.
- Переход в `Finished` (не в `Aborted`).

---

## 11. Трассируемость: состояния ↔ Use Case ↔ Код

| Состояние | Триггер-UC | Метод в коде |
|-----------|-----------|--------------|
| Created | UC-05 (start) | `new GameSession()`, `initBattlefield()` |
| Waiting | UC-01 (connect) | `openWebSocket()`, `onClientConnected()` |
| Active | UC-02, UC-03 | `startInterval()`, `onTick()`, `handleCommand()` |
| Finished | UC-06, UC-07 | `onTick()` → `stopInterval()` + broadcast |
| Aborted | UC-06 (A1, A2) | `abort(reason)`, `cleanup()` |

| Переход | Use Case | Бизнес-правило |
|---------|----------|----------------|
| Waiting → Active | UC-01 (2 агента) | BR-12 (3 корабля на флот) |
| Active → Finished | UC-07 (победитель) | BR-14, BR-15 |
| Active → Aborted | UC-06 A1 | — |
| Waiting → Aborted | UC-01 A1 | — |

---

## 12. Ключевые проектные решения

| Решение | Альтернатива | Обоснование |
|---------|-------------|-------------|
| 5 состояний (Created, Waiting, Active, Finished, Aborted) | 3 состояния (idle/running/over) | Явное разделение «до старта» и «аномалия»; проще тестировать |
| `Waiting` с таймаутом | Ждать бесконечно | Предотвращает «зависшие» сессии |
| `Finished` и `Aborted` — разные состояния | Одно «Terminated» | Разные postconditions: победитель vs причина |
| Self-transition в `Active` на `tick` | Отдельное состояние `Ticking` | `tick` — внутреннее действие, не смена состояния |
| Команды только в `Active` | Принимать в `Waiting` | В `Waiting` нет смысла применять (не сбалансированы флоты) |
| `winner == 0` — в `Finished` | В `Aborted` | Ничья — валидный исход боя, не ошибка |
| `cleanup()` из `Finished` и `Aborted` | Автоматический выход | Явный переход к `[*]`, единая точка освобождения |

---

## 13. Расширяемость диаграммы

| Точка расширения | Как изменится диаграмма |
|------------------|-------------------------|
| Пауза боя | +состояние `Paused`, переходы `Active ⇄ Paused` |
| Несколько раундов | +состояние `Intermission` (между боями) |
| Матчмейкинг | +состояние `Matching` (поиск игроков) перед `Waiting` |
| Replay | +состояние `Playback` (воспроизведение событий) |
| Сохранение в БД | `entry / persist()` в `Finished` |
| Туман войны | не влияет на state machine |

---

## 14. Итог раздела

| Аспект | Результат |
|--------|-----------|
| **Состояний** | 5 (+ 6 внутренних подсостояний) |
| **Переходов** | 13 (T1–T13) |
| **Инвариантов** | 8 (INV-01…INV-08) |
| **Аномальных сценариев** | 5 (таймаут, обрыв, ошибка, Ctrl+C, ничья) |
| **Покрытие UC** | UC-01, UC-05, UC-06, UC-07 — 100% |
| **Соответствие коду** | `GameSession` в `server/src/index.ts` |

Диаграмма состояний **замыкает динамическую модель**: она показывает, как жизненный цикл `GameSession` проходит через состояния, какие события допустимы, и как система защищается от недопустимых переходов.

**Комплект проектной документации теперь включает:**
1. ✅ Анализ предметной области
2. ✅ Use Case-диаграмма
3. ✅ Спецификации сценариев (ГОСТ 34 / UML)
4. ✅ Диаграмма классов (статика домена)
5. ✅ **Диаграмма состояний `GameSession`** (динамика)

Следующий логичный артефакт — **диаграмма компонентов** (развёртывание пакетов `domain` / `server` / `agent` / `console`) и **диаграмма последовательности** для конкретных сценариев (уже частично построена в §9).
