# GRAVITY アプリケーション設計書

GRAVITY プラットフォーム上で Web ゲーム（シングル／マルチプレイ）・AI アプリを設計／実装するための共通仕様書（マスター設計書）を公開するリポジトリです。

対象環境は GRAVITY iPhone アプリ（iOS WebKit In-App WebView）、GRAVITY AgentSDK v1.0.2、HTML5 Canvas 2D / WebGL (Three.js)、Vanilla JavaScript (ESModule)、Web Audio API です。

## バージョン一覧

| バージョン | ファイル | 備考 |
|---|---|---|
| 5.5.0 | [GRAVITY_master_v5.5.0.md](./GRAVITY_master_v5.5.0.md) | BaaS外部保存版（最新）：永続化はQRセーブとBaaS外部保存の2方式を対等の選択肢として併記し、BaaS外部保存の設計（複数アプリ共用テーブル・信頼レベルの限界）を新設。2026-12-23のGRAVITY実機実証に基づく |
| 5.4.0 | [GRAVITY_master_v5.4.0.md](./GRAVITY_master_v5.4.0.md) | 制作特化版：シングル時のAgentSDK要否・反応猶予の数値デフォルト・SafeStorage永続性の注意・高精細焼き込みテクスチャ・結果画面設計を追加 |
| 5.3.0 | [GRAVITY_master_v5.3.0.md](./GRAVITY_master_v5.3.0.md) | 実戦知見統合版：全13タイトルの実装分析から汎用設計パターンを取り込み（単一ファイル構成プロファイル・公平性保証型生成・入力救済セット・QRセーブ等） |
| 5.2.1 | [GRAVITY_master_v5.2.1.md](./GRAVITY_master_v5.2.1.md) | 整合性是正版：目次リンク修正・壁時計シフト初期化バグ是正・ユーザー情報取得タイムアウト規定追加・数値基準の全章統一 |
| 5.2.0 | [GRAVITY_master_v5.2.0.md](./GRAVITY_master_v5.2.0.md) | 実機検証フィードバック統合版（プール冪等クリア・120Hz描画上限・WebGL/Web Audio実戦是正・固定中心ジョグ＆幽霊タッチ自己修復・DOM 3パスバッチ・決定論的AI検証規約追加） |

新しいバージョンが発行されたら、バージョン入りのファイル名で追加し、この一覧に追記します。最新版を使う場合は、一覧のいちばん新しいバージョンを参照してください。
