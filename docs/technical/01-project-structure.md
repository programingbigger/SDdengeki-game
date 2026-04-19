# 技術仕様1：プロジェクト構造

## ディレクトリ構成

```
SDdengeki-webgame/
├── index.html                    # エントリポイント
├── README.md                     # 開発者向け説明
├── assets/                       # 静止素材
│   ├── images/
│   │   ├── units/                # ユニットアイコン（PNG）
│   │   │   ├── de_pz3d.png
│   │   │   ├── de_bf109e.png
│   │   │   └── ...
│   │   ├── terrain/              # 地形タイル
│   │   │   ├── plain.png
│   │   │   ├── forest.png
│   │   │   └── ...
│   │   ├── facilities/           # 施設アイコン
│   │   │   ├── city_own.png
│   │   │   ├── city_enemy.png
│   │   │   └── ...
│   │   └── ui/                   # UI素材
│   │       ├── cursor.png
│   │       ├── panel_bg.png
│   │       └── ...
│   └── audio/                    # 音声素材（任意）
│       ├── bgm/
│       └── se/
├── data/                         # ゲームデータ（JSON）
│   ├── units.json                # 全ユニット定義
│   ├── terrain.json              # 地形定義
│   ├── compatibility.json        # 兵種相性表
│   ├── stages/                   # ステージデータ
│   │   ├── tutorial-1.json
│   │   ├── tutorial-2.json
│   │   ├── tutorial-3.json
│   │   ├── poland-1-bydgoszcz.json
│   │   ├── poland-2-poznan.json
│   │   ├── poland-3-warszaw.json
│   │   ├── norway-1-kristiansand.json
│   │   └── norway-2-stavanger.json
│   └── dialogues/                # 台詞・イベントテキスト
│       ├── tutorial.json
│       ├── poland.json
│       └── norway.json
├── css/
│   ├── reset.css                 # CSS リセット
│   ├── main.css                  # 全体レイアウト
│   ├── map.css                   # マップ表示
│   ├── ui.css                    # UI パネル・ボタン
│   ├── unit.css                  # ユニット表示
│   └── animations.css            # アニメーション
├── js/
│   ├── main.js                   # エントリポイント
│   ├── core/                     # ゲームコア
│   │   ├── Game.js               # ゲーム管理
│   │   ├── GameState.js          # 状態管理
│   │   ├── TurnManager.js        # ターン進行
│   │   └── EventBus.js           # イベント通知
│   ├── models/                   # データモデル
│   │   ├── Unit.js               # ユニット
│   │   ├── Facility.js           # 施設
│   │   ├── Map.js                # マップ
│   │   ├── Stage.js              # ステージ
│   │   └── Weather.js            # 天候
│   ├── systems/                  # 各種システム
│   │   ├── MovementSystem.js     # 移動計算
│   │   ├── CombatSystem.js       # 戦闘計算
│   │   ├── VisionSystem.js       # 索敵計算
│   │   ├── ProductionSystem.js   # 生産管理
│   │   ├── ExperienceSystem.js   # 経験値・進化
│   │   └── WeatherSystem.js      # 天候変化
│   ├── ai/                       # 敵AI
│   │   ├── EnemyAI.js            # AI 本体
│   │   ├── Strategy.js           # 戦略
│   │   └── Pathfinder.js         # A* 経路探索
│   ├── ui/                       # UI コンポーネント
│   │   ├── MapRenderer.js        # マップ描画
│   │   ├── UnitRenderer.js       # ユニット描画
│   │   ├── InfoPanel.js          # 情報パネル
│   │   ├── MenuPanel.js          # メニュー
│   │   ├── DialogueBox.js        # 台詞ボックス
│   │   ├── BattleScene.js        # 戦闘シーン
│   │   └── TitleScreen.js        # タイトル画面
│   ├── utils/                    # ユーティリティ
│   │   ├── Grid.js               # グリッド計算
│   │   ├── Random.js             # 乱数
│   │   ├── Storage.js            # LocalStorage 管理
│   │   └── Loader.js             # アセットローダー
│   └── data/                     # データアクセス
│       ├── UnitData.js           # ユニットデータ読込
│       ├── TerrainData.js        # 地形データ読込
│       └── StageData.js          # ステージデータ読込
└── tests/                        # 単体テスト（任意）
    ├── combat.test.js
    └── movement.test.js
```

## エントリポイント

### `index.html`
```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>電撃戦 Web版</title>
  <link rel="stylesheet" href="css/reset.css" />
  <link rel="stylesheet" href="css/main.css" />
  <link rel="stylesheet" href="css/map.css" />
  <link rel="stylesheet" href="css/ui.css" />
  <link rel="stylesheet" href="css/unit.css" />
  <link rel="stylesheet" href="css/animations.css" />
</head>
<body>
  <!-- タイトル画面 -->
  <div id="screen-title" class="screen">...</div>

  <!-- ゲーム画面 -->
  <div id="screen-game" class="screen hidden">
    <div id="map-container">
      <div id="map"></div>
    </div>
    <div id="ui-top"></div>
    <div id="ui-side"></div>
    <div id="ui-bottom"></div>
  </div>

  <!-- 戦闘シーン -->
  <div id="screen-battle" class="screen hidden">...</div>

  <!-- ダイアログ -->
  <div id="dialog-container"></div>

  <script type="module" src="js/main.js"></script>
</body>
</html>
```

### `js/main.js`
```javascript
import { Game } from './core/Game.js';
import { TitleScreen } from './ui/TitleScreen.js';

async function bootstrap() {
  const title = new TitleScreen();
  title.show();

  title.on('newGame', () => {
    const game = new Game();
    game.start('tutorial-1');
  });

  title.on('loadGame', (saveData) => {
    const game = new Game();
    game.load(saveData);
  });
}

bootstrap();
```

## モジュール間の依存関係

```
main.js
  ↓
Game.js ──┬── GameState.js
          ├── TurnManager.js
          ├── MapRenderer.js ── Map.js
          ├── CombatSystem.js ── Unit.js
          ├── MovementSystem.js
          ├── EnemyAI.js ── Pathfinder.js
          └── EventBus.js（全体で共有）
```

## 画面フロー

```
[タイトル画面]
    │
    ├─[新規ゲーム]──→ [ステージ選択]──→ [ゲーム画面]
    │                                     │
    ├─[続きから]────→ [セーブロード]──→ [ゲーム画面]
    │                                     │
    └─[設定]                               │
                                           ▼
                                  [マップクリア画面]
                                           │
                                           ▼
                                  [次のマップへ or 分岐]
                                           │
                                           ▼
                                   [エンディング]
                                           │
                                           ▼
                                    [タイトル画面]
```

## ビルド・実行方法

本プロジェクトは **ビルド不要のピュア ES Modules** で動作します。

```bash
# 開発用ローカルサーバ
npx http-server . -p 8080
# または
python3 -m http.server 8080

# ブラウザで http://localhost:8080 を開く
```

## 依存ライブラリ

本プロジェクトは **外部ライブラリを極力使わない** 方針。
ただし、以下のライブラリは使用検討の候補：

- `howler.js` — オーディオ再生（BGM・SE）
- 自作 A* 実装 or `pathfinding.js` — AI の経路探索
- CSS のみで UI をまかなう

フレームワーク（React, Vue 等）は使用しません。

## コーディング規約

- **ES Modules（`import`/`export`）** を使用。
- クラスは PascalCase、変数・関数は camelCase。
- ファイル名は **クラス名と一致**（例：`Unit.js` に `class Unit`）。
- JSDoc コメントで型情報を補完（TypeScript は任意導入可）。
- `const` を基本とし、`let` は再代入が必要な時のみ。
- DOM 操作は `ui/` 配下に集約し、`core/` や `systems/` からは直接触らない。

## セーブデータ形式

セーブデータは `localStorage` に JSON で保存：

```javascript
// Save 形式
{
  "version": "1.0.0",
  "currentStageId": "poland-2-poznan",
  "turn": 15,
  "date": "1939-09-16",
  "money": 28500,
  "carryOverUnits": [...],  // 次マップに持ち越すユニット一覧
  "settings": {
    "visionRule": true,
    "weatherRule": true,
    "battleScene": false
  },
  "globalStats": {
    "totalTurns": 95,
    "enemiesDefeated": 47,
    "unitsLost": 3
  }
}
```

キー名：`SDdengeki_save_slot1`, `SDdengeki_save_slot2`, `SDdengeki_save_slot3`（3スロット）。
