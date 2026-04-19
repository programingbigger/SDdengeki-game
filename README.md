# スタンダード大戦略・電撃戦 Web版 再現プロジェクト

## プロジェクト概要

本プロジェクトは、PlayStation 2 用シミュレーションゲーム **「スタンダード大戦略・電撃戦」** を参考に、
**HTML / JavaScript / CSS** でブラウザ上で動作する簡易版を再現するための設計ドキュメント群です。

ドイツ第三帝国の視点で第二次世界大戦前半（1939 〜 1941 年）を戦う、**ヘックス型ターン制戦略シミュレーション** を作ります。

## ドキュメント構成

設計書は以下の順に読むことを想定しています。

### 1. 企画・ルール（ゲームデザイン）

| # | ファイル | 内容 |
|---|----------|------|
| 01 | [docs/01-game-overview.md](docs/01-game-overview.md) | ゲーム全体の概要・世界観・ゲームフロー |
| 02 | [docs/02-basic-rules.md](docs/02-basic-rules.md) | 基本ルール（ユニット耐久値・格納・天候・索敵など） |
| 03 | [docs/03-combat-system.md](docs/03-combat-system.md) | 戦闘システム（通常攻撃・地形攻撃・対空迎撃） |
| 04 | [docs/04-units-weapons.md](docs/04-units-weapons.md) | ユニット・兵器仕様（歩兵・戦車・航空機・艦艇） |
| 05 | [docs/05-map-specifications.md](docs/05-map-specifications.md) | マップ・地形・都市と基地・接続地点 |

### 2. ステージ仕様

| # | ファイル | 内容 |
|---|----------|------|
| 06 | [docs/stages/00-tutorial.md](docs/stages/00-tutorial.md) | **はじめに**（軍事演習：チュートリアル） |
| 07 | [docs/stages/01-poland.md](docs/stages/01-poland.md) | **ステージ1** ポーランド戦（3マップ） |
| 08 | [docs/stages/02-norway.md](docs/stages/02-norway.md) | **ステージ2** ノルウェー戦（2マップ） |

### 3. 技術仕様（実装ガイド）

| # | ファイル | 内容 |
|---|----------|------|
| 09 | [docs/technical/01-project-structure.md](docs/technical/01-project-structure.md) | プロジェクトのファイル構成（HTML/JS/CSS） |
| 10 | [docs/technical/02-data-models.md](docs/technical/02-data-models.md) | データモデル（ユニット・マップ・ステージ） |
| 11 | [docs/technical/03-ui-design.md](docs/technical/03-ui-design.md) | UI設計（画面レイアウト・操作方法） |

## 技術スタック

- **HTML5**（セマンティックな構造、`<canvas>` または CSS Grid でマップ描画）
- **Vanilla JavaScript (ES Modules)**（フレームワーク非依存）
- **CSS3**（グリッドレイアウト、アニメーション、レスポンシブ対応）
- **ローカルストレージ**（セーブデータ保存）

## ステージ構成（本プロジェクトで再現する範囲）

```
はじめに（軍事演習）
  └─ 軍事演習-1 基本 → 軍事演習-2 生産 → 軍事演習-3 索敵

ステージ1 ポーランド戦「ファル・ヴァイス」
  └─ マップ1 ビドゴシチ → マップ2 ポズナニ → マップ3 ワルシャワ

ステージ2 ノルウェー戦「ヴェーゼル演習」
  └─ マップ1 クリスチャンセン → マップ2 スタヴァンゲル
```

## 参考資料

ゲーム原作の攻略情報は以下の攻略サイトを参考にしました：
- **スタンダード大戦略・電撃戦 攻略**（<https://kamurai.sakura.ne.jp/simulation/SDdengeki/>）

本プロジェクトは学習・研究目的の非商用・個人制作リメイクです。原作ゲームの著作権は株式会社システムソフト・アルファーに帰属します。
