# toio追いかけっこプロジェクト

## 概要
toio×2台＋USBカメラを使ったROS2（Humble）追いかけっこシステム。

- toio①：キーボードで手動操作（逃げ役）
- toio②：カメラ映像からtoio①を検出し自律追跡（追い役）

## 環境
- Ubuntu 22.04 / ROS2 Humble
- Python 3.10+
- toio.py（Sony公式SDK）

## ワークスペースセットアップ

```bash
# 外部依存パッケージのクローン
sudo apt install python3-vcstool
vcs import src < toio.repos

# 依存パッケージインストール
source /opt/ros/humble/setup.bash
rosdep install -y -i --from-paths src

# ビルド
colcon build --symlink-install
source install/setup.bash
```

## コーディングルール
- `print()`禁止 → ROS2ノードは`get_logger()`、Python単体は`logging`
- 関数には必ずdocstringを書く
- コメントは日本語でOK
- 非同期処理は`asyncio`を使う
- ROSノードは1ファイル1ノードを原則とする
- ROSトピック名はハードコード禁止（パラメータ化する）

## パッケージ構成
```
src/
├── toio_ros2/          # 外部: BLE接続ドライバ（toio.repos管理）
├── toio_navigation/    # 外部: Nav2統合（toio.repos管理）
├── toio_description/   # 外部: URDF（toio.repos管理）
├── keyboard_controller/ # 自作: toio①キーボード操作
├── camera_tracker/     # 自作: USBカメラ→toio①位置検出
└── chase_controller/   # 自作: toio②自律追跡
```

## 標準ワークフロー
1. `/grill-with-docs` — 要件の深掘り・弱点洗い出し
2. `/to-prd` — PRD（仕様書）作成
3. `/to-issues` — IssueへPRD分解
4. `/tdd` — TDDで実装
5. `/zoom-out` — 全体俯瞰
6. `/handoff` — セッション引き継ぎ
