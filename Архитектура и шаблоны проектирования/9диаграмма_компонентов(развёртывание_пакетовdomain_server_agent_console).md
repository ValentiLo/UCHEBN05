# Диаграмма компонентов и развёртывания ИС «Космический бой»

Раздел оформляет **архитектурную модель** системы в нотации **UML Component Diagram** и **Deployment Diagram**. Основа — пакетная структура из практической части (`domain` / `server` / `agent` / `console`) и результаты предыдущих разделов (классы, состояния, сценарии).

Документ включает: обзорную диаграмму компонентов, детальные интерфейсы, диаграмму развёртывания, диаграмму артефактов, потоки данных и трассируемость.

---

## 1. Назначение и границы

### 1.1. Что моделируется
- **Компоненты** (логические модули) и их **интерфейсы** (порты).
- **Развёртывание** (физические узлы: процессы, контейнеры, порты).
- **Зависимости** между компонентами (кто кого импортирует).

### 1.2. Что НЕ моделируется
- Внутренняя структура классов (см. диаграмму классов).
- Жизненный цикл сессии (см. диаграмму состояний).
- Бизнес-правила (см. анализ области).

### 1.3. Ключевые архитектурные принципы
| Принцип | Проявление |
|---------|-----------|
| **Hexagonal (Ports & Adapters)** | Домен в центре, адаптеры по краям |
| **Строгая направленность зависимостей** | `server`/`agent`/`console` → `domain`, но не наоборот |
| **Bounded Contexts** | `domain` (core), `agent` (supporting), `console` (generic) |
| **Published Language** | JSON-протокол между сервером и клиентами |
| **Shared Nothing** | `agent` и `console` не знают друг о друге |

---

## 2. Диаграмма компонентов (обзорная)

```mermaid
flowchart TB
    subgraph INFRA["Infrastructure / Runtime"]
        subgraph SERVER_PROC["Процесс: Server"]
            SRV[["«component»<br/>@space/server<br/>GameServer"]]
        end
        subgraph AGENT_PROC["Процесс: Agent (×2)"]
            AGT[["«component»<br/>@space/agent<br/>BotAgent"]]
        end
        subgraph CONSOLE_PROC["Процесс: Console"]
            CON[["«component»<br/>@space/console<br/>ObserverClient"]]
        end
    end

    subgraph LIB["Библиотека (npm package)"]
        DOM[["«component»<br/>@space/domain<br/>Domain Model"]]
    end

    SRV -->|import| DOM
    AGT -.->|не импортирует domain<br/>своя модель| AGT
    CON -.->|не импортирует domain| CON

    SRV <-->|WebSocket<br/>JSON| AGT
    SRV <-->|WebSocket<br/>JSON| CON

    style DOM fill:#e1f5e1,stroke:#2e7d32
    style SRV fill:#e3f2fd,stroke:#1565c0
    style AGT fill:#fff3e0,stroke:#ef6c00
    style CON fill:#f3e5f5,stroke:#6a1b9a
```


![Диаграммакомпонентов(обзорная)](Диаграммакомпонентов(обзорная).png)

> 🔑 **Ключевое:** только `server` импортирует `@space/domain`. `agent` и `console` — независимые клиенты, общающиеся по протоколу.

---

## 3. Детальная диаграмма компонентов (с интерфейсами)

```mermaid
flowchart LR
    subgraph SERVER["«component» GameServer (@space/server)"]
        direction TB
        WS_IN(("«port»<br/>WS Inbound"))
        WS_OUT(("«port»<br/>WS Outbound"))
        CMD_H["«component»<br/>CommandHandler"]
        LOOP["«component»<br/>GameLoop"]
        SESSION["«component»<br/>GameSession"]
    end

    subgraph DOMAIN["«component» DomainModel (@space/domain)"]
        BF[«component»<br/>Battlefield]
        SH[«component»<br/>Ship]
        TP[«component»<br/>Torpedo]
        VO[«component»<br/>Vec / Direction]
    end

    subgraph AGENT["«component» BotAgent (@space/agent)"]
        STRAT["«component»<br/>Strategy"]
        AG_WS["«component»<br/>WsClient"]
    end

    subgraph CONSOLE["«component» ObserverClient (@space/console)"]
        RENDER["«component»<br/>Renderer"]
        CON_WS["«component»<br/>WsClient"]
    end

    %% Server internal wiring
    WS_IN --> CMD_H
    CMD_H --> BF
    LOOP --> BF
    SESSION --> LOOP
    SESSION --> BF
    BF --> SH
    BF --> TP
    SH --> VO
    TP --> VO

    %% Server external
    LOOP --> WS_OUT

    %% Agent
    AG_WS <-->|«interface»<br/>ICommandSender| WS_IN
    WS_OUT <-->|«interface»<br/>IStateReceiver| AG_WS
    STRAT --> AG_WS

    %% Console
    CON_WS <-->|«interface»<br/>IStateReceiver| WS_OUT
    RENDER --> CON_WS

    style DOMAIN fill:#e1f5e1
    style SERVER fill:#e3f2fd
    style AGENT fill:#fff3e0
    style CONSOLE fill:#f3e5f5
```

![диаграмма_компонентов](диаграмма_компонентов.png)

---

## 4. Спецификация компонентов

### 4.1. `@space/domain` — Domain Model

| Поле | Значение |
|------|----------|
| **Стереотип** | `«component»`, `«library»` |
| **Bounded Context** | Core Domain |
| **Ответственность** | Чистая бизнес-логика боя: правила, инварианты, симуляция |
| **Тип артефакта** | npm-пакет (библиотека) |
| **Зависимости** | **НЕТ** (ни `ws`, ни `JSON`, ни `console`) |
| **Экспорт** | `Battlefield`, `Ship`, `Torpedo`, `Vec`, `Direction` |
| **Потребители** | Только `@space/server` |

**Предоставляемые интерфейсы (порты):**
| Интерфейс | Метод | Назначение |
|-----------|-------|-----------|
| `IBattlefield` | `tick(): void` | Шаг симуляции |
| `IBattlefield` | `snapshot(): StateDTO` | Снапшот для транспорта |
| `IBattlefield` | `winner(): number \| null` | Определение победителя |
| `IShip` | `moveForward()`, `rotate()` | Управление кораблём |
| `ICommandSink` | `findShip()`, `spawnTorpedo()` | Точка входа команд |

**Требования:**
- **Изоляция**: нет импортов из `server`, `agent`, `console`, `ws`, `fs`, `net`.
- **Детерминизм**: никакой случайности; порядок операций фиксирован.
- **Тестируемость**: 100% unit-тестов без моков инфраструктуры.

---

### 4.2. `@space/server` — GameServer

| Поле | Значение |
|------|----------|
| **Стереотип** | `«component»`, `«application»` |
| **Bounded Context** | Core Domain (Application + Infrastructure) |
| **Ответственность** | Принимать WebSocket, применять команды, симулировать, рассылать состояние |
| **Тип артефакта** | Node.js процесс |
| **Зависимости** | `@space/domain`, `ws`, `@types/ws` |

**Внутренние компоненты:**
| Компонент | Ответственность | Связь с доменом |
|-----------|-----------------|-----------------|
| `WsInboundAdapter` | Приём соединений, парсинг сообщений | → `CommandHandler` |
| `CommandHandler` | ACL: JSON → команды домена | → `Battlefield` |
| `GameLoop` | `setInterval(300)`, вызов `tick()` | → `Battlefield` |
| `GameSession` | Жизненный цикл (Created→…→Finished) | → `Battlefield`, `GameLoop` |
| `WsOutboundAdapter` | Broadcast `STATE`, `GAME_OVER` | ← `GameLoop` |
| `JsonCodec` | Сериализация/десериализация | — |

**Предоставляемые порты:**
| Порт | Протокол | Назначение |
|------|----------|-----------|
| `WS Inbound` | WebSocket `ws://:8080` | Приём команд |
| `WS Outbound` | WebSocket | Рассылка состояния |

**Требуемые интерфейсы (от домена):**
- `IBattlefield` (tick, snapshot, winner, findShip, spawnTorpedo)
- `IShip` (moveForward, rotate)

---

### 4.3. `@space/agent` — BotAgent

| Поле | Значение |
|------|----------|
| **Стереотип** | `«component»`, `«client»` |
| **Bounded Context** | Supporting (Agent Context) |
| **Ответственность** | Анализировать состояние, принимать решения, отправлять команды |
| **Тип артефакта** | Node.js процесс |
| **Зависимости** | `ws` (только транспорт; **не** `@space/domain`) |

**Внутренние компоненты:**
| Компонент | Ответственность |
|-----------|-----------------|
| `WsClient` | Подключение, приём `STATE`, отправка `COMMAND` |
| `Strategy` | Алгоритм выбора действия (двигаться/повернуть/стрелять) |
| `LocalModel` | Собственная (упрощённая) модель мира для анализа |

**Предоставляемые порты:**
- Исходящий WebSocket-клиент к `ws://localhost:8080`.

**Почему НЕ импортирует `@space/domain`:**
- Агент — **автономный** контекст со своей моделью (Published Language).
- Снижение связности: изменение домена не ломает бота (только протокол).
- Безопасность: агент не «видит» внутренние классы сервера.

**Запуск:**
```bash
node dist/index.js --player=1   # P1
node dist/index.js --player=2   # P2
```

---

### 4.4. `@space/console` — ObserverClient

| Поле | Значение |
|------|----------|
| **Стереотип** | `«component»`, `«client»` |
| **Bounded Context** | Generic (UI) |
| **Ответственность** | Визуализация поля и событий в терминале |
| **Тип артефакта** | Node.js процесс |
| **Зависимости** | `ws` (только транспорт; **не** `@space/domain`) |

**Внутренние компоненты:**
| Компонент | Ответственность |
|-----------|-----------------|
| `WsClient` | Подписка на `STATE` / `GAME_OVER` |
| `Renderer` | ANSI-отрисовка сетки, кораблей, торпед |
| `EventLog` | Панель событий с временными метками |

**Предоставляемые порты:**
- Исходящий WebSocket к `ws://localhost:8080`.
- **Вывод**: stdout (ANSI).

---

## 5. Интерфейсы (порты и контракты)

### 5.1. Сводная таблица интерфейсов

| ID | Интерфейс | Поставщик | Потребитель | Тип |
|----|-----------|-----------|-------------|-----|
| I-01 | `IBattlefield` | `@space/domain` | `@space/server` | TypeScript-интерфейс |
| I-02 | `IStateReceiver` | `@space/server` (WS Outbound) | `@space/agent`, `@space/console` | JSON-схема |
| I-03 | `ICommandSender` | `@space/agent` | `@space/server` (WS Inbound) | JSON-схема |
| I-04 | `IRenderer` | `@space/console` | (внутренний) | — |

### 5.2. I-02: `IStateReceiver` (Published Language)

```json
{
  "type": "STATE",
  "data": {
    "width": 20, "height": 20,
    "ships": [{"id":1,"owner":1,"x":2,"y":10,"dir":1}],
    "torpedoes": [{"x":3,"y":10,"dir":1,"owner":1}]
  }
}
```

**Событие:**
```json
{ "type": "GAME_OVER", "winner": 2 }
```

### 5.3. I-03: `ICommandSender`

```json
{
  "type": "COMMAND",
  "player": 1,
  "shipId": 1,
  "action": "MOVE" | "ROTATE_CW" | "ROTATE_CCW" | "FIRE"
}
```

### 5.4. Контрактные обязательства

| Интерфейс | Гарантии поставщика | Требования потребителя |
|-----------|---------------------|------------------------|
| I-01 | `tick()` идемпотентен по порядку, `snapshot()` консистентен | Вызывать `tick` раз в 300 мс |
| I-02 | `STATE` приходит не реже 1/300 мс, `GAME_OVER` — один раз | Игнорировать неизвестные типы |
| I-03 | Команды обрабатываются в порядке поступления | Валидный `player`, `shipId`, `action` |

---

## 6. Диаграмма развёртывания (Deployment)

### 6.1. Физическая топология

```mermaid
flowchart TB
    subgraph HOST["Хост-машина (localhost)"]
        subgraph NODE1["Node.js процесс #1<br/>«device» :8080"]
            SRV_D[«artifact» server/dist/index.js]
        end
        subgraph NODE2["Node.js процесс #2<br/>«device»"]
            AGT1_D[«artifact» agent/dist/index.js<br/>--player=1]
        end
        subgraph NODE3["Node.js процесс #3<br/>«device»"]
            AGT2_D[«artifact» agent/dist/index.js<br/>--player=2]
        end
        subgraph NODE4["Node.js процесс #4<br/>«device» tty"]
            CON_D[«artifact» console/dist/index.js]
        end
    end

    AGT1_D <-->|«TCP»<br/>WS :8080| SRV_D
    AGT2_D <-->|«TCP»<br/>WS :8080| SRV_D
    CON_D <-->|«TCP»<br/>WS :8080| SRV_D
```


![Физическаятопология](Физическаятопология.png)

### 6.2. Спецификация узлов

| Узел | Артефакт | Порт | Протокол | Роль |
|------|----------|------|----------|------|
| Node.js #1 | `server/dist/index.js` | `8080` | WebSocket | Источник истины |
| Node.js #2 | `agent/dist/index.js --player=1` | — (клиент) | WebSocket | Игрок 1 |
| Node.js #3 | `agent/dist/index.js --player=2` | — (клиент) | WebSocket | Игрок 2 |
| Node.js #4 | `console/dist/index.js` | — (клиент) | WebSocket | Наблюдатель |

### 6.3. Вариант с Docker Compose

```mermaid
flowchart TB
    subgraph DOCKER["Docker network: space-battle"]
        subgraph C1["container: server"]
            S[«artifact»<br/>:8080]
        end
        subgraph C2["container: agent1"]
            A1[«artifact»]
        end
        subgraph C3["container: agent2"]
            A2[«artifact»]
        end
        subgraph C4["container: console"]
            O[«artifact»]
        end
    end
    A1 <-->|ws://server:8080| S
    A2 <-->|ws://server:8080| S
    O <-->|ws://server:8080| S
```

![DockerCompose](DockerCompose.png)


**Соответствие `docker-compose.yml`:**
```yaml
services:
  server:  { build: ./packages/server, ports: ["8080:8080"] }
  agent1:  { build: ./packages/agent, command: ["--player=1"], depends_on: [server] }
  agent2:  { build: ./packages/agent, command: ["--player=2"], depends_on: [server] }
  console: { build: ./packages/console, depends_on: [server], tty: true }
```

---

## 7. Диаграмма артефактов (Artifacts)

```mermaid
flowchart LR
    subgraph SRC["Исходники (TS)"]
        S1[domain/src/index.ts]
        S2[server/src/index.ts]
        S3[agent/src/index.ts]
        S4[console/src/index.ts]
    end
    subgraph BUILD["Сборка (tsc -b)"]
        B1[domain/dist/*.js + .d.ts]
        B2[server/dist/index.js]
        B3[agent/dist/index.js]
        B4[console/dist/index.js]
    end
    subgraph RUNTIME["Runtime (node)"]
        R1[Process #1: server]
        R2[Process #2: agent P1]
        R3[Process #3: agent P2]
        R4[Process #4: console]
    end

    S1 --> B1
    S2 --> B2
    S3 --> B3
    S4 --> B4
    B1 --> R1
    B2 --> R1
    B3 --> R2
    B3 --> R3
    B4 --> R4
```

![Artifacts](Artifacts.png)

**Порядок сборки (важен!):**
1. `@space/domain` → `tsc -b` (создаёт `.d.ts` для потребителей).
2. `@space/server` → `tsc -b` (импортирует `@space/domain`).
3. `@space/agent`, `@space/console` → `tsc -b` (независимы).

---

## 8. Потоки данных (Data Flow)

### 8.1. Команда: Agent → Server → Domain

```
[Agent.Strategy]
   │ COMMAND {FIRE, shipId=1}
   ▼
[WS Inbound :8080]
   ▼
[CommandHandler] (ACL: parse + validate)
   ▼
[Battlefield.findShip → spawnTorpedo]
   ▼
[Domain state изменён]
```

### 8.2. Состояние: Domain → Server → Clients

```
[GameLoop.tick()]
   ▼
[Battlefield.tick()] → [snapshot()]
   ▼
[WsOutboundAdapter.broadcast(STATE)]
   ├──► [Agent.WsClient] → [Strategy]
   └──► [Console.WsClient] → [Renderer]
```

### 8.3. Матрица потоков

| Поток | Источник | Приёмник | Данные | Частота |
|-------|----------|----------|--------|---------|
| F1 | Agent | Server | `COMMAND` | по решению стратегии |
| F2 | Server | Agent | `STATE` | 300 мс |
| F3 | Server | Console | `STATE` | 300 мс |
| F4 | Server | все | `GAME_OVER` | 1 раз |
| F5 | Server | Domain | `tick()` | 300 мс |

---

## 9. Правила зависимостей (Dependency Rules)

### 9.1. Разрешённые зависимости

| Компонент | Может импортировать |
|-----------|---------------------|
| `@space/domain` | **только** стандартную библиотеку TypeScript (нет внешних) |
| `@space/server` | `@space/domain`, `ws` |
| `@space/agent` | `ws` (без `@space/domain`) |
| `@space/console` | `ws` (без `@space/domain`) |

### 9.2. Запрещённые зависимости (архитектурные инварианты)

| Запрет | Причина | Как проверить |
|--------|---------|---------------|
| `domain → ws` | Домен не знает о транспорте | `grep "from 'ws'" packages/domain` → пусто |
| `domain → server/agent/console` | Домен не зависит от потребителей | граф импортов |
| `agent → domain` | Агент — автономный контекст | `grep "@space/domain" packages/agent` → пусто |
| `console → domain` | UI не знает о бизнес-логике | то же |
| `agent ↔ console` | Shared Nothing | нет прямых импортов |

**Инструмент проверки:** `dependency-cruiser` или ESLint-правило `no-restricted-imports`.

---

## 10. Трассируемость: компоненты ↔ Use Case ↔ Требования

| Компонент | Use Case | Функция ГОСТ | Файл |
|-----------|----------|--------------|------|
| `GameServer` | UC-01, UC-05 | Ф-01, Ф-05 | `server/src/index.ts` |
| `WsInboundAdapter` | UC-01, UC-03 | Ф-01, Ф-03 | `server/src/index.ts` |
| `CommandHandler` | UC-03 | Ф-03 | `server/src/index.ts` |
| `GameLoop` | UC-02, UC-06 | Ф-02, Ф-06 | `server/src/index.ts` |
| `GameSession` | UC-05, UC-06 | Ф-05, Ф-06 | `server/src/index.ts` |
| `WsOutboundAdapter` | UC-02, UC-04 | Ф-02, Ф-04 | `server/src/index.ts` |
| `DomainModel` | UC-03, UC-07 | Ф-03, Ф-07 | `domain/src/index.ts` |
| `BotAgent` | UC-01, UC-03 | Ф-01, Ф-03 | `agent/src/index.ts` |
| `ObserverClient` | UC-01, UC-04 | Ф-01, Ф-04 | `console/src/index.ts` |

**Полнота:** каждый компонент покрывает ≥ 1 Use Case. ✅

---

## 11. Ключевые архитектурные решения (ADR в контексте компонентов)

| Решение | Альтернатива | Обоснование |
|---------|-------------|-------------|
| `domain` — отдельный npm-пакет | Папка внутри `server` | Физическая изоляция: невозможно случайно импортировать `ws` |
| `agent` не импортирует `domain` | Переиспользовать `Ship` в агенте | Автономность контекста; Published Language |
| Один WebSocket-порт для всех | Отдельные порты для агентов/наблюдателей | Простота; роль определяется контекстом |
| JSON вместо gRPC | gRPC + protobuf | Проще отладка, читаемый лог; трафик мал |
| 4 отдельных процесса | Один процесс с модулями | Демонстрация распределённости; изоляция сбоев |
| Docker Compose опционален | Kubernetes | Практикум локальный, K8s избыточен |

---

## 12. Расширяемость архитектуры

| Расширение | Изменение компонентов |
|-----------|----------------------|
| Новый тип агента (сильный ИИ) | +новый пакет `@space/agent-ml`, без изменения сервера |
| Web-клиент | +`@space/web-ui` вместо `console`, тот же протокол |
| REST API для истории | +`@space/gateway`, `@space/persistence` |
| Несколько сессий | `server` масштабируется горизонтально + Redis pub/sub |
| Туман войны | `domain` + `snapshot(playerId)`; `agent` использует только свои данные |
| Наблюдение метрик | +Prometheus-экспортёр в `server` |

---

## 13. Итог раздела

| Аспект | Результат |
|--------|-----------|
| **Компонентов** | 4 верхнеуровневых + 9 внутренних |
| **Интерфейсов** | 4 (I-01…I-04), из них 2 — Published Language |
| **Узлов развёртывания** | 4 (localhost) / 4 (Docker) |
| **Артефактов** | 4 (dist-файлы) |
| **Правил зависимостей** | 4 разрешённых + 5 запрещённых |
| **Потоков данных** | 5 (F1–F5) |
| **Покрытие Use Case** | 100% (см. §10) |

**Полный комплект проектной документации теперь включает:**
1. ✅ Анализ предметной области
2. ✅ Use Case-диаграмма
3. ✅ Спецификации сценариев (ГОСТ 34 / UML)
4. ✅ Диаграмма классов (статика домена)
5. ✅ Диаграмма состояний `GameSession` (динамика)
6. ✅ **Диаграмма компонентов и развёртывания** (архитектура)

Это замыкает модель **«требования → домен → статика → динамика → архитектура»**. Следующий логичный артефакт — **диаграмма последовательности для интеграционных сценариев** (уже частично построена в §9) или **план тестирования** с трассировкой к сценариям.
