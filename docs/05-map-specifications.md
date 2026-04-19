# 05. マップ仕様

## 5.1 マップの基本構造

- マップは **ヘックスグリッド** または **スクエアグリッド** のいずれか。
  - 実装しやすさと視認性のバランスから、本プロジェクトでは **スクエアグリッド** を推奨。
- 標準サイズ：**20 × 15 マス**（小マップ）〜 **30 × 20 マス**（大マップ）。
- 各マスは 1 つの **地形タイプ** を持ち、その上に **ユニット** や **施設** が存在します。

## 5.2 地形タイプ一覧

| ID | 地形名 | 移動コスト | 防御補正 | 視界補正 | 備考 |
|----|--------|:---:|:---:|:---:|------|
| `plain` | 平原 | 1 | +0% | 0 | 標準地形 |
| `forest` | 森林 | 2 | +20% | -1 | 歩兵が有利 |
| `mountain` | 山岳 | 3 | +40% | +1 | 車両進入困難 |
| `river` | 川 | 3 | -20% | 0 | 渡河判定あり |
| `sea` | 海 | - | 0 | 0 | 艦船のみ進入可 |
| `road` | 道路 | 0.5 | -10% | 0 | 高速移動 |
| `rail` | 鉄道 | 0.5 | -10% | 0 | 輸送列車専用 |
| `city` | 都市 | 1 | +30% | 0 | 格納可能施設 |
| `base` | 基地 | 1 | +20% | 0 | 航空基地・格納可能 |
| `port` | 港湾 | 1 | +20% | 0 | 艦艇基地 |
| `airfield` | 飛行場 | 1 | +20% | 0 | 航空機格納 |
| `fortress` | 要塞 | 1 | +50% | +1 | 強固な守備拠点 |
| `forbidden` | 進入禁止 | ∞ | - | - | 地形扱い |

## 5.3 施設（都市・基地・接続地点）

### 施設の共通パラメータ

```json
{
  "id": "city_warszaw",
  "type": "city",
  "name": "ワルシャワ",
  "x": 15,
  "y": 7,
  "owner": "enemy",
  "role": "attack_target",
  "durability": 250,
  "durabilityMax": 300,
  "price": 62400,
  "connectedMap": null,
  "storedUnits": []
}
```

### 施設の役割（`role`）

| role | 意味 | マップ上の色 |
|------|------|-------------|
| `player_main` | プレイヤー本拠地 | 青（自軍色）旗 |
| `attack_target` | 攻略目標 | 赤旗 |
| `enemy` | 敵都市 | 赤（敵軍色）旗 |
| `friendly` | 友軍都市 | 紫 |
| `route_exit` | 離脱ルート（接続地点） | 黄色枠 |

### 接続地点のルール
- マップ端の都市が `connectedMap: "next_map_id"` を持つと、他マップに繋がる。
- プレイヤーは自軍ユニットをその都市に移動して「離脱」を選ぶと、次のマップへ持ち越せる。
- 敵は接続地点経由で援軍として登場する（マップ外から出現）。

## 5.4 マップのファイル形式

マップは **JSON ファイル** で定義します。以下の構造を推奨：

```json
{
  "id": "poland_warszaw",
  "name": "ワルシャワ",
  "sizeX": 30,
  "sizeY": 20,
  "startDate": "1939-09-01",
  "turnLimit": 80,
  "bonusTurn": 40,
  "bonusReward": "artillery_150mm",
  "weatherInitial": "clear",
  "terrain": [
    ["plain","plain","forest","river",...],
    ...
  ],
  "facilities": [
    {
      "id": "city_warszaw",
      "type": "city",
      "role": "attack_target",
      "x": 15, "y": 7,
      "owner": "enemy",
      "durability": 250,
      "durabilityMax": 300
    }
  ],
  "units": [
    {
      "unitId": "pz3d_01",
      "type": "tank_pz3d",
      "owner": "player",
      "x": 2, "y": 10,
      "facing": "east"
    }
  ],
  "connections": [
    { "facilityId": "exit_west", "nextMap": "poland_bydgoszcz" }
  ],
  "enemyReinforcements": [
    { "turn": 5, "from": "exit_east", "units": ["7tp", "7tp"] }
  ]
}
```

## 5.5 マップ描画の実装方針

### (A) CSS Grid 版（推奨：軽量・実装容易）
```css
.map {
  display: grid;
  grid-template-columns: repeat(var(--map-cols), 48px);
  grid-template-rows: repeat(var(--map-rows), 48px);
}

.tile {
  width: 48px;
  height: 48px;
  background-image: var(--tile-bg);
}
```

### (B) `<canvas>` 版（大規模マップ向け）
- マップが 40×30 以上になる場合は Canvas 描画を推奨。
- スクロール・ズームの実装が容易。

## 5.6 天候の仕様

| 天候 | 変化確率 | 効果 |
|------|----------|------|
| 晴れ（clear） | 60% | 通常 |
| 曇り（cloudy） | 25% | 視界 -1 |
| 雨（rainy） | 10% | 航空機発進不可、視界半減 |
| 雪（snowy） | 5% | 航空機発進不可、艦艇以外攻撃不可、移動力半減 |

天候は毎ターン更新。天候 OFF 設定時は常に `clear` 固定。

## 5.7 索敵・視界の計算

```
1. ユニットごとに視界（vision）パラメータを参照
2. ユニット位置から vision マス以内のマスを「見える」とマーク
3. 森林マスは視界を -1 減衰
4. 敵ユニットが見えるマスにいれば、種類と位置を表示
5. 未発見の敵は「？」マーク
```

索敵 OFF 時は全マスが常に可視。
