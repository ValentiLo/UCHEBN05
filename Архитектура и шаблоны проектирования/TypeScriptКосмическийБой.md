Отличный выбор! TypeScript идеально подходит для этой задачи: строгая типизация поможет четко описать домен, а Node.js отлично работает с WebSocket и консолью.

Давайте сделаем это в виде **монорепозитория** (один проект с несколькими пакетами), чтобы было удобно запускать.

---

## Структура проекта

Создайте папку `space-battle` и внутри нее:

```
space-battle/
├── package.json          (корневой)
├── tsconfig.base.json
├── packages/
│   ├── domain/           (чистая логика, без зависимостей)
│   ├── server/           (WebSocket сервер + игровой цикл)
│   ├── agent/            (бот)
│   └── console/          (клиент-наблюдатель)
```

---

## Шаг 1: Инициализация монорепозитория

**`package.json` (корень):**
```json
{
  "name": "space-battle",
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "build": "tsc -b",
    "start:server": "npm run start -w @space/server",
    "start:agent1": "npm run start -w @space/agent -- --player=1",
    "start:agent2": "npm run start -w @space/agent -- --player=2",
    "start:console": "npm run start -w @space/console"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "ts-node": "^10.9.2",
    "@types/node": "^20.10.0"
  }
}
```

**`tsconfig.base.json`:**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "composite": true,
    "declaration": true,
    "outDir": "dist"
  }
}
```

Установите зависимости:
```bash
npm install
```

---

## Шаг 2: Пакет `domain` (Ядро DDD)

**`packages/domain/package.json`:**
```json
{
  "name": "@space/domain",
  "version": "1.0.0",
  "main": "dist/index.js",
  "types": "dist/index.d.ts"
}
```

**`packages/domain/tsconfig.json`:**
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "rootDir": "src", "outDir": "dist" },
  "include": ["src"]
}
```

**`packages/domain/src/index.ts`:**
```typescript
export type Direction = 0 | 1 | 2 | 3; // 0=UP, 1=RIGHT, 2=DOWN, 3=LEFT

export interface Vec { x: number; y: number; }

export class Ship {
  public alive = true;
  constructor(
    public readonly id: number,
    public readonly owner: number, // 1 или 2
    public pos: Vec,
    public dir: Direction
  ) {}

  rotate(clockwise: boolean): void {
    this.dir = ((this.dir + (clockwise ? 1 : 3)) % 4) as Direction;
  }

  moveForward(field: Battlefield): void {
    this.pos = this.nextPos();
  }

  nextPos(): Vec {
    const d = this.dir;
    const dx = d === 1 ? 1 : d === 3 ? -1 : 0;
    const dy = d === 0 ? -1 : d === 2 ? 1 : 0;
    return { x: this.pos.x + dx, y: this.pos.y + dy };
  }
}

export class Torpedo {
  public alive = true;
  constructor(
    public pos: Vec,
    public dir: Direction,
    public readonly owner: number
  ) {}

  step(): void {
    const dx = this.dir === 1 ? 1 : this.dir === 3 ? -1 : 0;
    const dy = this.dir === 0 ? -1 : this.dir === 2 ? 1 : 0;
    this.pos = { x: this.pos.x + dx, y: this.pos.y + dy };
  }
}

export class Battlefield {
  ships: Ship[] = [];
  torpedoes: Torpedo[] = [];

  constructor(public width = 20, public height = 20) {}

  inBounds(p: Vec): boolean {
    return p.x >= 0 && p.x < this.width && p.y >= 0 && p.y < this.height;
  }

  addShip(owner: number, id: number, pos: Vec, dir: Direction): Ship {
    const s = new Ship(id, owner, pos, dir);
    this.ships.push(s);
    return s;
  }

  findShip(owner: number, id: number): Ship | undefined {
    return this.ships.find(s => s.owner === owner && s.id === id && s.alive);
  }

  spawnTorpedo(ship: Ship): void {
    const p = ship.nextPos();
    if (!this.inBounds(p)) return;
    this.torpedoes.push(new Torpedo(p, ship.dir, ship.owner));
  }

  /** Один такт симуляции */
  tick(): void {
    // 1. Двигаем торпеды
    for (const t of this.torpedoes) {
      if (!t.alive) continue;
      t.step();
      if (!this.inBounds(t.pos)) { t.alive = false; continue; }
      // попадание?
      const hit = this.ships.find(
        s => s.alive && s.owner !== t.owner && s.pos.x === t.pos.x && s.pos.y === t.pos.y
      );
      if (hit) { hit.alive = false; t.alive = false; }
    }
    this.torpedoes = this.torpedoes.filter(t => t.alive);
    this.ships = this.ships.filter(s => s.alive);
  }

  winner(): number | null {
    const alive1 = this.ships.some(s => s.owner === 1);
    const alive2 = this.ships.some(s => s.owner === 2);
    if (!alive1 && !alive2) return 0; // ничья
    if (!alive1) return 2;
    if (!alive2) return 1;
    return null;
  }

  snapshot() {
    return {
      width: this.width,
      height: this.height,
      ships: this.ships.map(s => ({ id: s.id, owner: s.owner, x: s.pos.x, y: s.pos.y, dir: s.dir })),
      torpedoes: this.torpedoes.map(t => ({ x: t.pos.x, y: t.pos.y, dir: t.dir, owner: t.owner }))
    };
  }
}
```

> 🎯 Здесь нет ни слова про сеть, JSON или консоль. Это чистая логика — сердце DDD.

---

## Шаг 3: Пакет `server`

Установим WebSocket:
```bash
npm install ws -w @space/server
npm install -D @types/ws -w @space/server
```

**`packages/server/package.json`:**
```json
{
  "name": "@space/server",
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": {
    "@space/domain": "1.0.0",
    "ws": "^8.14.0"
  }
}
```

**`packages/server/tsconfig.json`:**
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "rootDir": "src", "outDir": "dist" },
  "references": [{ "path": "../domain" }],
  "include": ["src"]
}
```

**`packages/server/src/index.ts`:**
```typescript
import { WebSocketServer, WebSocket } from 'ws';
import { Battlefield, Direction } from '@space/domain';

const PORT = 8080;
const TICK_MS = 300;

const field = new Battlefield(20, 20);
field.addShip(1, 1, { x: 2, y: 10 }, 1);
field.addShip(1, 2, { x: 2, y: 11 }, 1);
field.addShip(1, 3, { x: 2, y: 12 }, 1);

field.addShip(2, 1, { x: 17, y: 10 }, 3);
field.addShip(2, 2, { x: 17, y: 11 }, 3);
field.addShip(2, 3, { x: 17, y: 12 }, 3);

const wss = new WebSocketServer({ port: PORT });
const clients = new Set<WebSocket>();

function broadcast(msg: any) {
  const data = JSON.stringify(msg);
  for (const c of clients) if (c.readyState === WebSocket.OPEN) c.send(data);
}

wss.on('connection', ws => {
  clients.add(ws);
  ws.send(JSON.stringify({ type: 'STATE', data: field.snapshot() }));

  ws.on('message', raw => {
    try {
      const cmd = JSON.parse(raw.toString());
      if (cmd.type === 'COMMAND') handleCommand(cmd);
    } catch {}
  });
  ws.on('close', () => clients.delete(ws));
});

function handleCommand(cmd: any) {
  const { player, shipId, action } = cmd;
  const ship = field.findShip(player, shipId);
  if (!ship) return;

  if (action === 'ROTATE_CW') ship.rotate(true);
  else if (action === 'ROTATE_CCW') ship.rotate(false);
  else if (action === 'MOVE') {
    const p = ship.nextPos();
    if (field.inBounds(p)) ship.moveForward(field);
  }
  else if (action === 'FIRE') field.spawnTorpedo(ship);
}

let gameOver = false;
setInterval(() => {
  if (gameOver) return;
  field.tick();
  const w = field.winner();
  broadcast({ type: 'STATE', data: field.snapshot() });
  if (w !== null) {
    gameOver = true;
    broadcast({ type: 'GAME_OVER', winner: w });
    console.log(`Game over! Winner: ${w}`);
  }
}, TICK_MS);

console.log(`Server started on ws://localhost:${PORT}`);
```

---

## Шаг 4: Пакет `agent` (бот)

**`packages/agent/package.json`:**
```json
{
  "name": "@space/agent",
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "dependencies": { "ws": "^8.14.0" }
}
```

**`packages/agent/tsconfig.json`:**
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "rootDir": "src", "outDir": "dist" },
  "include": ["src"]
}
```

**`packages/agent/src/index.ts`:**
```typescript
import WebSocket from 'ws';

const player = Number(process.argv.find(a => a.startsWith('--player='))?.split('=')[1]);
if (!player) { console.error('Укажите --player=1 или --player=2'); process.exit(1); }

const ws = new WebSocket('ws://localhost:8080');

let state: any = null;
let myShipId = 1;

ws.on('open', () => console.log(`Agent P${player} connected`));

ws.on('message', raw => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'STATE') {
    state = msg.data;
    decide();
  }
  if (msg.type === 'GAME_OVER') {
    console.log(`Game over, winner=${msg.winner}`);
    process.exit(0);
  }
});

function send(shipId: number, action: string) {
  ws.send(JSON.stringify({ type: 'COMMAND', player, shipId, action }));
}

function decide() {
  if (!state) return;
  const myShips = state.ships.filter((s: any) => s.owner === player);
  if (myShips.length === 0) return;
  const ship = myShips[0];
  const enemies = state.ships.filter((s: any) => s.owner !== player);
  if (enemies.length === 0) return;

  // ближайший враг
  const enemy = enemies.reduce((a: any, b: any) =>
    dist(ship, a) <= dist(ship, b) ? a : b
  );

  const dx = enemy.x - ship.x;
  const dy = enemy.y - ship.y;

  // Если враг на одной линии — стреляем
  if (dx === 0 || dy === 0) {
    const wantDir = dx > 0 ? 1 : dx < 0 ? 3 : dy > 0 ? 2 : 0;
    if (ship.dir === wantDir) { send(ship.id, 'FIRE'); return; }
    const next = (ship.dir + 1) % 4;
    send(ship.id, next === wantDir ? 'ROTATE_CW' : 'ROTATE_CCW');
    return;
  }

  // Иначе поворачиваем к цели
  const wantDir = Math.abs(dx) > Math.abs(dy) ? (dx > 0 ? 1 : 3) : (dy > 0 ? 2 : 0);
  if (ship.dir !== wantDir) {
    const cw = (ship.dir + 1) % 4;
    send(ship.id, cw === wantDir ? 'ROTATE_CW' : 'ROTATE_CCW');
  } else {
    send(ship.id, 'MOVE');
  }
}

function dist(a: any, b: any) { return Math.abs(a.x - b.x) + Math.abs(a.y - b.y); }
```

---

## Шаг 5: Пакет `console` (клиент-наблюдатель)

**`packages/console/package.json`:**
```json
{
  "name": "@space/console",
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": { "build": "tsc", "start": "node dist/index.js" },
  "dependencies": { "ws": "^8.14.0" }
}
```

**`packages/console/tsconfig.json`:**
```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": { "rootDir": "src", "outDir": "dist" },
  "include": ["src"]
}
```

**`packages/console/src/index.ts`:**
```typescript
import WebSocket from 'ws';

const ws = new WebSocket('ws://localhost:8080');

ws.on('message', raw => {
  const msg = JSON.parse(raw.toString());
  if (msg.type === 'STATE') render(msg.data);
  if (msg.type === 'GAME_OVER') {
    console.log(`\n🏆 Победил игрок ${msg.winner}`);
    process.exit(0);
  }
});

function render(s: any) {
  const grid: string[][] = Array.from({ length: s.height }, () =>
    Array(s.width).fill('.')
  );

  for (const t of s.torpedoes) grid[t.y][t.x] = '*';
  for (const sh of s.ships) {
    const arrow = ['^', '>', 'v', '<'][sh.dir];
    grid[sh.y][sh.x] = sh.owner === 1 ? arrow : `\x1b[31m${arrow}\x1b[0m`;
  }

  const out = '\x1b[2J\x1b[H' + // clear + home
    grid.map(r => r.join(' ')).join('\n') +
    '\n\nСиние (P1) = ваш флот, Красные (P2) = враг, * = торпеда\n';
  process.stdout.write(out);
}
```

---

## Шаг 6: Сборка и запуск

```bash
# 1. Установить зависимости (в корне)
npm install

# 2. Собрать всё (важен порядок: сначала domain)
cd packages/domain && npx tsc -b
cd ../server && npx tsc -b
cd ../agent && npx tsc -b
cd ../console && npx tsc -b
cd ../..

# 3. Запустить в 4 терминалах:

# Терминал 1 — сервер
node packages/server/dist/index.js

# Терминал 2 — агент 1
node packages/agent/dist/index.js --player=1

# Терминал 3 — агент 2
node packages/agent/dist/index.js --player=2

# Терминал 4 — наблюдатель
node packages/console/dist/index.js
```

Или через npm-скрипты из корня:
```bash
npm run start:server
npm run start:agent1
npm run start:agent2
npm run start:console
```

---

## Что вы получили (по DDD)

| Слой | Пакет | Что внутри |
|------|-------|------------|
| **Domain** | `@space/domain` | `Ship`, `Torpedo`, `Battlefield` — чистая логика, ноль зависимостей |
| **Application** | `@space/server` | Игровой цикл, обработка команд, `GameSession` |
| **Infrastructure** | `@space/server` | WebSocket, JSON-транспорт |
| **Presentation (бот)** | `@space/agent` | Простая ИИ-логика через тот же API |
| **Presentation (UI)** | `@space/console` | ANSI-рендер состояния |

---

## Идеи для развития

1. **Тесты домена** — `npm i -D jest ts-jest`, покрыть `Battlefield.tick()` (попадания, границы, победа).
2. **Туман войны** — сервер отдаёт агенту только клетки в радиусе, `console` видит всё.
3. **Очередность ходов** — сейчас `tick` каждые 300 мс; можно ввести строгие ходы с подтверждением.
4. **Docker Compose** — три контейнера: server, agent×2 (или N), console (файл `docker-compose.yml` с `depends_on`).
5. **Domain Events** — `ShipDestroyed`, `TorpedoHit` — отправлять отдельным типом сообщения в клиент.

Если хотите, могу написать следующий шаг: **Jest-тесты для домена** или **docker-compose.yml** для запуска всей связки одной командой.
