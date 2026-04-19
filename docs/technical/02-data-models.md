# 技術仕様2：データモデル

主要クラス・JSON スキーマの定義。

## クラス設計概要

```
Game
  ├─ GameState
  │    ├─ currentStage: Stage
  │    ├─ currentMap: Map
  │    ├─ turn: number
  │    ├─ money: number
  │    ├─ carryOverUnits: Unit[]
  │    └─ settings: Settings
  │
  ├─ TurnManager
  └─ EventBus

Stage
  └─ maps: Map[]

Map
  ├─ grid: Tile[][]
  ├─ units: Unit[]
  ├─ facilities: Facility[]
  └─ weather: Weather

Unit
  ├─ def: UnitDefinition
  ├─ pos: {x, y}
  ├─ hp, fuel, ammo, exp, rank
  └─ state: idle | moved | attacked | done
```

---

## Unit（ユニット）

### JavaScript クラス

```javascript
// js/models/Unit.js
export class Unit {
  constructor(definition, owner, pos) {
    this.id = generateUnitId();
    this.def = definition;                  // 定義（静的）
    this.owner = owner;                     // 'player' | 'enemy' | 'friendly'
    this.pos = { x: pos.x, y: pos.y };

    this.hp = 1;                            // 新規生産時は1
    this.hpMax = definition.hp;
    this.fuel = definition.fuel;
    this.fuelMax = definition.fuel;
    this.ammo = definition.ammo;
    this.ammoMax = definition.ammo;
    this.exp = 0;
    this.rank = 0;

    this.state = 'idle';                    // 'idle' | 'moved' | 'acted' | 'done'
    this.stored = null;                     // 格納中の施設ID
    this.loaded = [];                       // 輸送しているユニット
  }

  canMove() { return this.state === 'idle' && this.fuel > 0; }
  canAttack() { return this.state !== 'acted' && this.state !== 'done' && this.ammo > 0; }

  takeDamage(amount) {
    this.hp = Math.max(0, this.hp - amount);
    return this.hp === 0;
  }

  isDestroyed() { return this.hp <= 0; }
  isFullyHealed() { return this.hp >= this.hpMax; }

  canEvolve() { return this.exp >= 100 && this.def.evolvesTo.length > 0; }

  endTurn() {
    this.state = 'idle';
  }
}
```

### ユニット定義 JSON（`data/units.json`）

```json
{
  "tank_pz3d": {
    "id": "tank_pz3d",
    "name": "III号戦車D型",
    "type": "tank_medium",
    "faction": "germany",
    "hp": 22,
    "attack": 15,
    "range": [1, 1],
    "move": 7,
    "armor": 6,
    "vision": 3,
    "weight": 16,
    "fuel": 60,
    "ammo": 20,
    "price": 4000,
    "evolvesTo": ["tank_pz3j"],
    "canTransport": [],
    "isAir": false,
    "isNaval": false,
    "sprite": "de_pz3d.png"
  }
}
```

---

## Facility（施設：都市・基地）

### JavaScript クラス

```javascript
// js/models/Facility.js
export class Facility {
  constructor(config) {
    this.id = config.id;
    this.type = config.type;                // 'city' | 'base' | 'port' | 'airfield' | 'fortress'
    this.name = config.name;
    this.pos = { x: config.x, y: config.y };
    this.owner = config.owner;              // 'player' | 'enemy' | 'friendly' | 'neutral'
    this.role = config.role || 'normal';    // 'player_main' | 'attack_target' | 'route_exit' | 'normal'

    this.durability = config.durability;
    this.durabilityMax = config.durabilityMax;
    this.price = config.price || 0;         // 占領時の報酬

    this.connectedMap = config.connectedMap || null;  // 接続先マップID
    this.storedUnits = [];                  // 格納中ユニット
    this.maxStored = this.calcMaxStored();
  }

  calcMaxStored() {
    return Math.floor(this.durability / 50) + 1;
  }

  canStore(unit) {
    if (this.storedUnits.length >= this.maxStored) return false;
    if (unit.def.isAir && !['airfield', 'base'].includes(this.type)) return false;
    if (unit.def.isNaval && !['port'].includes(this.type)) return false;
    return true;
  }

  repair(unit, amount) {
    unit.hp = Math.min(unit.hpMax, unit.hp + amount);
    unit.fuel = Math.min(unit.fuelMax, unit.fuel + amount);
    unit.ammo = Math.min(unit.ammoMax, unit.ammo + amount);
  }

  changeOwner(newOwner) {
    this.owner = newOwner;
    // 格納中の敵ユニットは撃破扱い（本ver では鹵獲なし）
    this.storedUnits = this.storedUnits.filter(u => u.owner === newOwner);
  }
}
```

---

## Map（マップ）

### JavaScript クラス

```javascript
// js/models/Map.js
export class Map {
  constructor(config) {
    this.id = config.id;
    this.name = config.name;
    this.sizeX = config.sizeX;
    this.sizeY = config.sizeY;
    this.turnLimit = config.turnLimit;
    this.bonusTurn = config.bonusTurn;
    this.bonusReward = config.bonusReward;

    this.terrain = config.terrain;          // 2D 配列 string[][]
    this.facilities = config.facilities.map(f => new Facility(f));
    this.units = [];                        // Unit インスタンス配列

    this.enemyReinforcements = config.enemyReinforcements || [];
    this.connections = config.connections || [];
  }

  getTileAt(x, y) {
    if (x < 0 || x >= this.sizeX || y < 0 || y >= this.sizeY) return null;
    return this.terrain[y][x];
  }

  getUnitAt(x, y) {
    return this.units.find(u => u.pos.x === x && u.pos.y === y && !u.stored);
  }

  getFacilityAt(x, y) {
    return this.facilities.find(f => f.pos.x === x && f.pos.y === y);
  }

  getAttackTargets() {
    return this.facilities.filter(f => f.role === 'attack_target');
  }

  isClear() {
    const targets = this.getAttackTargets();
    return targets.every(f => f.owner === 'player');
  }
}
```

### マップ JSON（`data/stages/poland-3-warszaw.json`）

```json
{
  "id": "poland-3-warszaw",
  "name": "ワルシャワ",
  "sizeX": 30,
  "sizeY": 20,
  "startDate": "1939-09-01",
  "turnLimit": 80,
  "bonusTurn": 40,
  "bonusReward": "artillery_150mm",
  "weatherInitial": "clear",
  "terrain": [
    ["plain","plain","forest","forest","river","river","plain","..."],
    ["...", "..."]
  ],
  "facilities": [
    {
      "id": "city_warszaw",
      "type": "city",
      "name": "ワルシャワ市街",
      "role": "attack_target",
      "x": 22, "y": 8,
      "owner": "enemy",
      "durability": 250,
      "durabilityMax": 300,
      "price": 43200
    },
    {
      "id": "city_player_base",
      "type": "city",
      "name": "第XIX軍団",
      "role": "player_main",
      "x": 2, "y": 12,
      "owner": "player",
      "durability": 200,
      "durabilityMax": 300
    }
  ],
  "units": [
    {
      "unitType": "tank_pz3d",
      "owner": "player",
      "storedIn": "city_player_base",
      "exp": 100,
      "rank": 1,
      "hp": 22
    }
  ],
  "connections": [
    { "facilityId": "exit_east", "nextMap": "norway-1-kristiansand" }
  ],
  "enemyReinforcements": [
    { "turn": 5, "from": "exit_north", "units": ["7tp", "7tp", "polish_infantry"] },
    { "turn": 15, "from": "exit_north", "units": ["pzl11"] }
  ]
}
```

---

## Stage（ステージ全体）

### JavaScript クラス

```javascript
// js/models/Stage.js
export class Stage {
  constructor(config) {
    this.id = config.id;
    this.name = config.name;
    this.mapIds = config.mapIds;            // ['poland-1-...', 'poland-2-...', ...]
    this.currentMapIndex = 0;
    this.turnsUsed = 0;
  }

  getCurrentMapId() {
    return this.mapIds[this.currentMapIndex];
  }

  advanceMap() {
    this.currentMapIndex++;
    if (this.currentMapIndex >= this.mapIds.length) {
      return null;                          // ステージクリア
    }
    return this.mapIds[this.currentMapIndex];
  }
}
```

### ステージ JSON（`data/stages.json`）

```json
{
  "tutorial": {
    "id": "tutorial",
    "name": "はじめに（軍事演習）",
    "mapIds": ["tutorial-1", "tutorial-2", "tutorial-3"]
  },
  "poland": {
    "id": "poland",
    "name": "ファル・ヴァイス（ポーランド戦）",
    "mapIds": ["poland-1-bydgoszcz", "poland-2-poznan", "poland-3-warszaw"]
  },
  "norway": {
    "id": "norway",
    "name": "ヴェーゼル演習（ノルウェー戦）",
    "mapIds": ["norway-1-kristiansand", "norway-2-stavanger"]
  }
}
```

---

## Weather（天候）

```javascript
// js/models/Weather.js
export class Weather {
  constructor(initial = 'clear') {
    this.current = initial;
    this.forecast = [];
    this.generateForecast(5);
  }

  getEffects() {
    const effects = {
      clear:   { vision: 0, airOperable: true,  navalOnly: false, moveMultiplier: 1.0 },
      cloudy:  { vision: -1, airOperable: true,  navalOnly: false, moveMultiplier: 1.0 },
      rainy:   { vision: -1, airOperable: false, navalOnly: false, moveMultiplier: 1.0 },
      snowy:   { vision: -2, airOperable: false, navalOnly: true,  moveMultiplier: 0.5 }
    };
    return effects[this.current];
  }

  advanceTurn() {
    this.current = this.forecast.shift() || this.generateNext();
    this.generateForecast(5);
  }

  generateNext() {
    const rand = Math.random();
    if (rand < 0.60) return 'clear';
    if (rand < 0.85) return 'cloudy';
    if (rand < 0.95) return 'rainy';
    return 'snowy';
  }
}
```

---

## GameState（ゲーム状態）

```javascript
// js/core/GameState.js
export class GameState {
  constructor() {
    this.currentStage = null;
    this.currentMap = null;
    this.turn = 1;
    this.date = new Date('1939-09-01');
    this.money = 10000;
    this.maxUnits = 10;

    this.carryOverUnits = [];               // 次マップに持ち越すユニット
    this.defeatedEnemies = 0;
    this.lostUnits = 0;
    this.totalTurns = 0;

    this.settings = {
      visionRule: true,
      weatherRule: true,
      battleScene: false,
      showUnstored: true
    };

    this.phase = 'player';                  // 'player' | 'enemy'
  }

  addMoney(amount) { this.money += amount; }
  spendMoney(amount) {
    if (this.money < amount) return false;
    this.money -= amount;
    return true;
  }
}
```

---

## EventBus（イベント通知）

モジュール間の疎結合化のためのシンプルなイベントバス：

```javascript
// js/core/EventBus.js
export class EventBus {
  constructor() {
    this.handlers = new Map();
  }

  on(event, handler) {
    if (!this.handlers.has(event)) this.handlers.set(event, []);
    this.handlers.get(event).push(handler);
  }

  off(event, handler) {
    const list = this.handlers.get(event);
    if (!list) return;
    const i = list.indexOf(handler);
    if (i >= 0) list.splice(i, 1);
  }

  emit(event, data) {
    (this.handlers.get(event) || []).forEach(h => h(data));
  }
}
```

### 主要イベント一覧

| イベント名 | 発火タイミング | データ |
|-----------|--------------|--------|
| `unit:moved` | ユニット移動後 | `{ unit, from, to }` |
| `unit:attacked` | 攻撃実行後 | `{ attacker, defender, damage }` |
| `unit:destroyed` | ユニット撃破時 | `{ unit }` |
| `unit:evolved` | 進化実行時 | `{ unit, newDef }` |
| `facility:captured` | 施設占領時 | `{ facility, newOwner }` |
| `turn:start` | ターン開始 | `{ owner, turn }` |
| `turn:end` | ターン終了 | `{ owner, turn }` |
| `weather:changed` | 天候変化 | `{ from, to }` |
| `stage:cleared` | マップクリア | `{ mapId, turnsUsed }` |
| `stage:failed` | タイムオーバー等 | `{ reason }` |
