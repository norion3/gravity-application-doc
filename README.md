# GRAVITY アプリケーション設計書

GRAVITY プラットフォーム上で Web ゲーム（シングル／マルチプレイ）・AI アプリを設計／実装するための共通仕様書（マスター設計書）を公開するリポジトリです。

対象環境は GRAVITY iPhone アプリ（iOS WebKit In-App WebView）、GRAVITY AgentSDK v1.0.2、HTML5 Canvas 2D / WebGL (Three.js)、Vanilla JavaScript (ESModule)、Web Audio API です。

## バージョン一覧

| バージョン | ファイル | 備考 |
|---|---|---|
| 5.2.0 | [GRAVITY_master_v5.2.0.md](./GRAVITY_master_v5.2.0.md) | 実機検証フィードバック統合版（プール冪等クリア・120Hz描画上限・WebGL/Web Audio実戦是正・固定中心ジョグ＆幽霊タッチ自己修復・DOM 3パスバッチ・決定論的AI検証規約追加） |

新しいバージョンが発行されたら、バージョン入りのファイル名で追加し、この一覧に追記します。最新版を使う場合は、一覧のいちばん新しいバージョンを参照してください。
