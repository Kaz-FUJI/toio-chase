# HANDOFF.md — toio追いかけっこプロジェクト

## このドキュメントの目的
claude.aiでの会話内容をClaude Codeへ引き継ぐための文書。
以下の内容を把握した上で作業を開始すること。

---

## プロジェクト概要

**目標**: toio×2台＋USBカメラを使ったROS2上の追いかけっこシステムを実装する。
また、このプロジェクトを**他のプログラム実装にも応用できる雛形**として設計する。

### ハードウェア構成
- SONY toio ×2台（BLE接続）
- USBカメラ ×1台
- PC（Ubuntu + ROS2 Humble想定）

### ロール
- **toio①**：キーボードで手動操作（逃げ役）
- **toio②**：カメラ映像からtoio①を検出し自律追跡（追い役）

---

## 技術スタック

| 項目 | 内容 |
|---|---|
| 言語 | Python 3.10+ |
| ROS2 | Humble |
| ナビゲーション | nav2 / nav2_simple_commander |
| 画像処理 | OpenCV, NumPy |
| toio接続 | toio.py（Sony公式Python SDK）|
| toio ROS2基盤 | https://github.com/atinfinity/toio_navigation |
| テスト | pytest |

---

## システム設計

```
toio①（手動）              toio②（追跡）
    ↑                            ↑
キーボードノード          nav2追跡ノード
                                  ↑
                            画像処理ノード
                                  ↑
                            USBカメラノード
```

### ROSトピック設計
| トピック名 | 型 | 説明 |
|---|---|---|
| /camera/image_raw | sensor_msgs/Image | カメラ映像 |
| /toio1/cmd_vel | geometry_msgs/Twist | toio①速度指令 |
| /toio2/cmd_vel | geometry_msgs/Twist | toio②速度指令 |
| /toio1/pose | geometry_msgs/PoseStamped | toio①推定位置 |
| /toio2/pose | geometry_msgs/PoseStamped | toio②推定位置 |
| /tracker/target_pose | geometry_msgs/PoseStamped | 追跡目標座標 |

### ディレクトリ構成
```
toio_chase_ws/
├── CLAUDE.md
├── CONTEXT.md
├── src/
│   ├── toio_driver/
│   │   ├── CLAUDE.md
│   │   └── toio_driver_node.py
│   ├── camera_tracker/
│   │   ├── CLAUDE.md
│   │   └── tracker_node.py
│   ├── keyboard_controller/
│   │   ├── CLAUDE.md
│   │   └── keyboard_node.py
│   └── chase_controller/
│       ├── CLAUDE.md
│       └── chase_node.py
```

---

## 標準ワークフロー（mattpocock/skillsベース）

このプロジェクトでは以下のスキルを標準として使用する。

```
① /grill-with-docs   ← 要件の深掘り・弱点洗い出し・CONTEXT.md更新
② /to-prd            ← 議論をPRD（仕様書）に変換
③ /to-issues         ← PRDをIssueに分解（1Issue=1機能）
④ /tdd               ← 各IssueをTDDで実装（Red→Green→Refactor）
⑤ /zoom-out          ← 実装後に全体を俯瞰・確認
⑥ /handoff           ← セッションが長くなったら引き継ぎ
```

### バグ発生時
```
/diagnose → 原因特定
/tdd      → 修正＋回帰テスト
```

---

## エージェント構成（CLAUDE.md用）

```markdown
### Critic（/grill-me担当）
- 計画・設計の弱点を厳しく指摘する
- 「もし〇〇が失敗したら？」を必ず問う
- Plannerの前に必ず実行する
- toio固有の確認事項：
  - BLE接続が切れたときの挙動
  - カメラ検出失敗時のフォールバック
  - toio②がtoio①に追いついた場合の停止条件

### Planner
- Criticの指摘を反映して設計を確定する
- 処理フローと依存関係を整理する

### Issuer
- 確定した設計をIssue形式に変換する
- 1Issue = 1機能 = 1テストケースを原則とする

### Coder（TDD）
- テストを先に書く（Red）
- 最小実装（Green）
- リファクタリング（Refactor）

### Reviewer
- テストカバレッジを確認する
- パフォーマンス・遅延（リアルタイム処理）を確認する
```

---

## コーディングルール

- `print()`禁止 → ROS2ノードは`get_logger()`、Python単体は`logging`モジュールを使う
- 関数には必ずdocstringを書く
- コメントは日本語でOK
- 非同期処理は`asyncio`を使う
- 画像データは`np.ndarray`で統一する
- ROSノードは1ファイル1ノードを原則とする
- ROSトピック名はハードコード禁止（パラメータ化する）

---

## 作業順序（必ず守る）

1. `toio_navigation`リポジトリのクローンとtoio単体接続確認
2. USBカメラ映像のROSトピック取得確認
3. toio①のキーボード操作実装
4. 画像処理でtoio①の位置検出
5. toio②がtoio①を追跡する自律ナビゲーション実装

---

## まだ決まっていないこと（要Grill）

- toioの識別方法（色？ARマーカー？）
- nav2のマップ管理方法（固定マップ vs マップなし）
- 追いかけっこの終了条件

---

## 参考リンク

- toio_navigation: https://github.com/atinfinity/toio_navigation
- toio.py（Sony公式）: https://github.com/toio/toio.py
- mattpocock/skills: https://github.com/mattpocock/skills
- nav2_simple_commander: https://index.ros.org/p/nav2_simple_commander/
