# GRAVITY Webゲーム ＆ AIアプリ開発 汎用マスター設計書

**ドキュメントバージョン**: 5.2.1（整合性是正版：目次アンカーリンク修正・壁時計シフト初期化バグ是正・`getMyUserInfo` タイムアウト規定追加・数値基準の全章統一）  
**対象読者**: GRAVITYプラットフォーム上で新規Webゲーム（シングル／マルチプレイ）・AIアプリを設計／実装する人間エンジニアおよび開発AI  
**対象環境**: **GRAVITY iPhoneアプリ（iOS WebKit In-App WebView）専用**（※iPhoneでの起動・操作のみを対象）, GRAVITY AgentSDK (v1.0.2), `slme://internal` URIスキーム, HTML5 Canvas 2D / WebGL (Three.js), Vanilla JavaScript (ESModule), Web Audio API  
**本書の目的**: 特定のゲームタイトルやジャンルに依存せず、GRAVITY iPhoneアプリ内WebViewで 60FPS / 120Hz ProMotion 環境下でも破綻なく安定稼働するWebアプリ／ゲームの**開発AI進行規約・標準アーキテクチャ・iOS WebKit最適化・物理/描画/音響/入力/UI描画工学・マルチプレイ通信規格および障害防御策**を重複・矛盾なく体系化した恒久的リファレンス（SSOT）。

---

## AI クイックナビゲーション（開発タイプ別の必読マップ）

本書は、**「全ゲーム共通（シングル・マルチ両用）」**と**「マルチプレイ専用」**を明確に分離しています。開発AIは最初に案件種別を判定し、該当パートを厳守してください。

| 開発するアプリの種別 | 必読パート・章 | スキップ可能な章 |
| :--- | :--- | :--- |
| **シングルプレイ専用ゲーム**<br>（パズル・アクション・スコアアタック等） | **第0章** ＋ **PART 1（第1章〜第7章）** ＋ **PART 3（第11章〜第12章の共通欄）** | **PART 2（第8章〜第10章）** は原則不要（※ユーザー情報取得のみ行う場合は第8章 8.1 のみ参照） |
| **マルチプレイ対応ゲーム**<br>（リアルタイム対戦・協力・ソロ共存等） | **全パート必読**（第0章 ＋ PART 1 ＋ **PART 2（第8章〜第10章）** ＋ PART 3） | なし（すべて適用） |
| **描画方式の選択** | **2D Canvas**：第5章 5.3(2D) / 第7章 7.2(固定アスペクト or フルスクリーン)<br>**3D WebGL (Three.js)**：第4章 4.1(ロスト防護) / 第5章 5.3(3D) / 第5章 5.4 | 使用しない描画方式の項目のみスキップ |

### 絶対禁止事項トップ 10（違反＝即致命的障害）
1. **許可前の無断コード生成・提案外箇所の勝手な修正・部分省略出力・架空シミュレーション統計の創作**（第0章）
2. **開発者側での `<iframe src="ゲーム本体">` 読み込み**（例外：`slme://internal` 遷移用の 0×0 非表示 `<iframe>` キックのみ必須）（第1章・第2章）
3. **サブフォルダ配置・先頭 `/` のルート相対パス・ESModule `?v=` クエリの部分更新**（第1章・第3章）
4. **共有配列の再代入（参照乖離）** ＆ **タイマー未解除による旧セッション誤発火**（第3章）
5. **可変 `dt` のみの物理積分・`frameCount` 依存演出・壁時計 `Date.now()` 無保護**（第4章）
6. **物理衝突イベント内での剛体直接削除・判定タイマーの 1 フレーム即 0 リセット・共有判定バッファの弾かれ後未無効化**（第4章）
7. **Canvas 上の `backdrop-filter` / `ctx.shadowBlur`・毎フレームの `ctx.font` 結合・`getBoundingClientRect()`**（第5章・第7章）
8. **音のデフォルトON・`suspended`/`interrupted` 中の通常発音予約（復帰時爆音）・画面復帰時のハード初期化漏れ・BGM復帰バースト無保護**（第6章）
9. **音量ボタンやUIボタンへの絵文字流用（自前描画の怠慢）・`<input>` 例外漏れ・操作中断での強制発射**（第7章）
10. **【マルチ専用】`sendMessage` の UTF-8 1024B 超過・`receiveMessage` 多重登録・同一アカウント複数端末検証**（第8章・第9章）

---

## 目次

*   **[第0章：【最優先・共通】開発AI 絶対厳守ワークフロー ＆ コード生成規約](#第0章最優先共通開発ai-絶対厳守ワークフロー--コード生成規約)**
    *   0.1 絶対厳守の基本方針（無断コード生成禁止・許可制進行・提案外修正の厳禁・決定論的検証の誠実性）
    *   0.2 コード生成時の 6 大出力ルール（ヘッダー・フォーマット・保存可能形式・全コード・1フェーズ1ファイル・完了報告）
    *   0.3 AI 開発標準サイクル ＆ ユーザー指示別アクション早見表

### PART 1：全ゲーム共通基盤（シングルプレイ・マルチプレイ両用） `[共通]`
*   **[第1章 `[共通]`：配信アーキテクチャ（Minimal Loader・完全絶対URL・ESModuleキャッシュ統一）](#第1章-共通配信アーキテクチャminimal-loader完全絶対urlesmoduleキャッシュ統一)**
    *   1.1 システム全体レイヤー図（iPhone専用構成）
    *   1.2 開発者側 `<iframe>` 読み込み厳禁の理由（合法例外との明確な区別）
    *   1.3 URL解決メカニズム・完全絶対URL規約・ルート相対パス厳禁・ESModuleキャッシュ統一原則
    *   1.4 Minimal Loader（Layer 1）標準構成・自律DOMマウント順序・CDNバージョン固定・白フラッシュ防止
*   **[第2章 `[共通]`：GRAVITY プラットフォーム共通連携（環境判定・公式スコア送信・ネイティブ遷移）](#第2章-共通gravity-プラットフォーム共通連携環境判定公式スコア送信ネイティブ遷移)**
    *   2.1 環境判定の厳格分離（`isInAppWebView` vs `hasAgentSDK`）
    *   2.2 GRAVITY公式スコア送信仕様（`window.parent.postMessage` ＆ 確定瞬間1回限定・デバッグ時遮断・競技保護）
    *   2.3 内部ネイティブルーティング（`slme://internal` 5大コマンド ＆ 404黒画面クラッシュ3大対策）
*   **[第3章 `[共通]`：物理フラット配置・論理4層アーキテクチャ・状態管理・本番衛生規約](#第3章-共通物理フラット配置論理4層アーキテクチャ状態管理本番衛生規約)**
    *   3.1 物理フラット配置（サブフォルダ禁止）と論理4層レイヤー構成テンプレート（共通／マルチ分離表）
    *   3.2 配列インプレース更新原則・種別明示フラグ・`NaN`/`Infinity` 防護
    *   3.3 状態パージの一元化・非同期タイマー完全解放（世代管理）・`localStorage` 安全ラッパー
    *   3.4 開始待機状態の進行停止原則 ＆ デバッグ機能の 3 層遮断ルール
*   **[第4章 `[共通]`：ゲームループ・時間保護・物理演算・空間衝突最適化](#第4章-共通ゲームループ時間保護物理演算空間衝突最適化)**
    *   4.1 `rAF` 単一保証・復帰時 `dt` クランプ・WebGLコンテキストロスト防護（非破壊再構築）
    *   4.2 60Hz基準 固定タイムステップ＆サブステップ駆動（30Hz / 60Hz / 120Hz ProMotion でシミュレーション刻み一致）
    *   4.3 iPhoneバックグラウンド復帰時の壁時計タイマー破壊防止（仮想時計 / アクティブ選別シフト）
    *   4.4 物理ステップと破棄・生成のイベントキュー分離（排他ロック）・バッチ位置適用・共有判定バッファ即時無効化＆1攻撃1ヒット保証
    *   4.5 完全ゼロアロケーション空間ハッシュ（32bit負座標対応キー）・CCD 3大ワープ誤爆防止
    *   4.6 壁際スライディング・同座標NaN防護・判定タイマー高速減衰（ヒステリシス）
*   **[第5章 `[共通]`：メモリ管理（GC根絶）＆ レンダリング最適化（2D Canvas / 3D WebGL）](#第5章-共通メモリ管理gc根絶-レンダリング最適化2d-canvas--3d-webgl)**
    *   5.1 CPU負荷・GCスパイク根絶（純粋算術丸め・事前確保バッファ・O(1)プール管理＆全確保配列基準クリア）
    *   5.2 GPU・Retina DPR上限制御・120Hz描画上限アキュムレータ・時間ベース演出・リザルト静止省電力
    *   5.3 Canvas 2D 最適化（`shadowBlur`禁止・フォント量子化キャッシュ・バッチ描画）＆ 3D WebGL 最適化（`InstancedMesh`・キャッシュ・テクセルスナップ追従シャドウ・背景フラット化）
    *   5.4 カメラ・追従ラベル描画工学（マルチスケールグリッド・逆算スケーリング・3フレーム分散キャッシュ・`try-finally`保護）
*   **[第6章 `[共通]`：Web Audio API 動的音響エンジン（デフォルトOFF・画面復帰ハード初期化・爆音＆聴覚疲労防止）](#第6章-共通web-audio-api-動的音響エンジンデフォルトoff画面復帰ハード初期化爆音聴覚疲労防止)**
    *   6.1 音はデフォルトOFF（必須）・同期ハード初期化・停止中（`suspended`/`interrupted`）の発音完全遮断
    *   6.2 音が鳴っている時の画面切替→復帰における「音のハード初期化」＆ 5経路自動復旧
    *   6.3 聴覚疲労・音割れ・リーク防止（ペア別クールダウン・密度/主役ダッキング・iPhoneスピーカー帯域最適化・BGM復帰バースト遮断・クロック遅延分離・IRキャッシュ・15msフェードミュート）
*   **[第7章 `[共通]`：iPhone専用WebView制御・画面自動調節・ボタン自前描画・タッチ操作工学・UX＆セキュリティ](#第7章-共通iphone専用webview制御画面自動調節ボタン自前描画タッチ操作工学uxセキュリティ)**
    *   7.1 iPhone不要機能の完全マスク（`viewport`・WebKit CSS・`<input>`入力例外・誤拡大抑止）
    *   7.2 画面サイズの自動取得・自動調節（2大レイアウト型・DOM実測占有帯連動＆上端固定拡張・`--safe-top` 環境分岐・キーボード保護）
    *   7.3 UIボタン・アイコンの完全自前描画原則（音量ボタン含め絵文字使用禁止・インラインSVG/CSS/Canvas描画）
    *   7.4 オプティカルセンター動的カード配置・DOMフローティング3パスバッチ・iOS WebKit モーダル罠の回避
    *   7.5 高精度タッチ入力工学（単一指追跡・幽霊タッチ自己修復・ゴーストマウス遮断・中断時安全キャンセル・固定中心ソフト追従ジョグ・先行入力・Rectキャッシュ・8イベント安全タップ・`resetInputState`）
    *   7.6 高回転リトライUX・余韻の間（メインループ `dt` 駆動）・公式「いいね」誘導・スコア短縮・XSS＆絵文字安全処理

### PART 2：マルチプレイ専用アーキテクチャ（マルチプレイ開発時のみ適用） `[マルチ専用]`
*   **[第8章 `[マルチ専用]`：GRAVITY AgentSDK 完全仕様（認証・ルームAPI・送受信規約）](#第8章-マルチ専用gravity-agentsdk-完全仕様認証ルームapi送受信規約)**
    *   8.1 SDKロード・ユーザー情報取得（2つのID体系 ＆ アバターCORS対応）
    *   8.2 ルームAPI群と型揺らぎ吸収・6大致命的落とし穴（2,000ms偽退室ガード・同一アカウント検証厳禁含む）
    *   8.3 メッセージ送受信（`sendMessage` 単一キー・UTF-8 1024B上限・`receiveMessage` 単一登録）
*   **[第9章 `[マルチ専用]`：リアルタイム同期・1KBパケットバジェット・切断復旧](#第9章-マルチ専用リアルタイム同期1kbパケットバジェット切断復旧)**
    *   9.1 ホスト権威モデル・スロット制・シングル／マルチ共存マトリクス
    *   9.2 DM招待Auto-Join・開始3連バースト・待機室自律脱出・カウントダウン同期ロック
    *   9.3 1KB物理上限を守る「パケット・バジェット制」・タプル圧縮・試合タイマー平滑同期（`tl`）
    *   9.4 途中参加（Late Join）時分割スナップショット・保留キュー・トランジット先読み＆カメラ即時スナップ
    *   9.5 自律ホスト昇格（スロット不変原則＋2段階スプリットブレイン調停＋サレンダーロック）
    *   9.6 対人戦・NPC撃破の同期原則・自己エコー排除・外挿クランプ・虚空オートレスキュー
*   **[第10章 `[マルチ専用]`：マルチプレイ特有のワールド生成・AI・参加者管理・UI干渉対策](#第10章-マルチ専用マルチプレイ特有のワールド生成ai参加者管理ui干渉対策)**
    *   10.1 決定論的ワールド生成（1D独立ハッシュ / 2Dチャンク `Math.imul` LCG ＋ 消費ビットマスクFIFO）
    *   10.2 大規模NPC/AIの軽量制御（タイムスライス思考分散・全人間視界外リサイクル）
    *   10.3 参加者履歴の仮キー・実ID自動マージ・リザルト保護・死亡前即時フラッシュ・カスタム維持
    *   10.4 右辺「ルーム招待 ⇧」デッドゾーン回避・チャットキーボード復帰・弾幕通知一元化

### PART 3：実機防御リファレンス ＆ 運用テンプレート
*   **[第11章：実機障害パターン ＆ 防御アーキテクチャ早見表（共通 / マルチ識別付き）](#第11章実機障害パターン--防御アーキテクチャ早見表共通--マルチ識別付き)**
*   **[第12章：着工前・リリース前 絶対厳守チェックリスト ＆ AI向けスタートプロンプト](#第12章着工前リリース前-絶対厳守チェックリスト--ai向けスタートプロンプト)**
*   **[改訂履歴 ＆ 技術知見の蓄積ルール](#改訂履歴--技術知見の蓄積ルール)**

---

## 第0章：【最優先・共通】開発AI 絶対厳守ワークフロー ＆ コード生成規約

本章は、本書を読み込んで開発・改修を担当する **すべての開発AIが第1章以降の技術仕様より先に必ず厳守すべき開発進行ルール** です。ユーザーから明示的な変更指示がない限り、いかなる場合も本章を最優先してください。

### 0.1 絶対厳守の基本方針（無断コード生成禁止・許可制進行・提案外修正の厳禁・決定論的検証の誠実性）
1. **勝手にコードを生成しない（許可制の徹底）**:
   *   ユーザーから「コード生成を許可する」「フェーズ X を生成して」などの明確な許可が出るまで、実装コード（HTML / JS ファイル）は一切生成しない。
   *   新規開発時はまず「全体設計書・ファイル分割表・フェーズ計画書」、改修時はまず「原因分析・シミュレーション検証・修正提案（対象ファイルとフェーズ順序）」のみを提示して承認を得る。
2. **提案内容以外の修正は絶対にしない（スコープ厳守）**:
   *   生成許可が出た場合でも、**事前に提案・合意した修正内容のみ**を正確に反映する。合意外のリファクタリング、コメントの勝手な改変・削除、無関係な定数変更、良かれと思った勝手な追加・削除は**絶対禁止**。
3. **「ユーザーが添付した最新のマスターコード」を唯一の正（ベース）とする**:
   *   既存ファイルの修正時は、過去の記憶や推測で書かず、直前に添付された最新マスターコードに対してのみ修正を適用する。未添付でズレの恐れがある場合は生成前に確認する。
4. **事前シミュレーション ＆ 決定論的検証の誠実性（架空統計の創作禁止）**:
   *   提案前に他モジュールとの整合性（インポート・定数・フォールバック・物理・描画・音響・UI・ゲームバランス・GC/負荷・メモリリーク・先祖返り）を必ず検証し、矛盾や無理を解消した状態で提案する。
   *   外部コード実行環境（Node.js / Python 等）を持たない対話環境では、**「1,000 回モンテカルロ実行してクリア率 78%」等の架空の統計数値・創作勝率を絶対に捏造しない**。実コードの定数・物理方程式・座標・判定半径・タイムライン・RGB 値・周波数を用いた **決定論的検証（厳密検算・状態遷移トレース）** を行い、検証手法を誠実に明記する。

### 0.2 コード生成時の 6 大出力ルール（許可が出た後に厳守）

| # | 必須ルール | 具体的な遵守内容 |
| :---: | :--- | :--- |
| **1** | **ヘッダーへバージョン＆修正内容を必ず記載** | すべての生成・修正ファイルの先頭ヘッダーに `@version`（バージョン・タイトル・フェーズ番号）と `@changes`（今回の修正内容）を必ず追記・更新する（JS は `/** ... */`、HTML は `<!-- ... -->`）。 |
| **2** | **必ず HTML / JavaScript フォーマットで生成** | ソースコードは必ず適切な `.html` / `.js` ファイルフォーマットで生成する。 |
| **3** | **オープンして保存できる形で生成** | ユーザーがそのまま開いて保存・ダウンロードできる独立した単一ファイル形式で生成する。 |
| **4** | **省略せず「全てのコード（完全版）」を生成** | `// ...以下省略...` や差分パッチ等の部分出力は**絶対禁止**。先頭から最終行までそのまま上書き保存して動作する全コードを生成する。 |
| **5** | **1 フェーズ＝1 ファイル単位の段階的進行** | 依存関係の下位モジュールから順に 1 ファイルずつ進める。許可されたフェーズ以外のファイルを勝手に同時生成しない。 |
| **6** | **フェーズ完了状況 ＆ 次フェーズ（ファイル名）の必須報告** | 生成直後に必ず ①**今回のフェーズが完了したか（番号・ファイル名・進捗）**、②**次のフェーズがあるか（次の対象ファイル名と修正概要／最終なら完了明言）** を報告し、次フェーズの生成許可を求める。 |

```javascript
/**
 * example.js
 * @version v1.2 (Brief Title of This Update - Phase 2)
 * @changes
 *   - 今回の修正内容1を簡潔かつ具体的に記載
 *   - 今回の修正内容2を簡潔かつ具体的に記載
 *
 * モジュールの責務概要
 */
```

```html
<!--
 * index.html
 * @version v1.0 (Initial Setup - Phase 1)
 * @changes
 *   - 今回の変更内容を記載
 -->
```

### 0.3 AI 開発標準サイクル ＆ ユーザー指示別アクション早見表

```text
[Step 1] 要件確認 / 現状コードの分析・決定論的シミュレーション・課題洗い出し（コード生成禁止）
   ▼
[Step 2] 設計書・修正提案書 ＆ フェーズ計画（1フェーズ＝1ファイル、依存下位→上位順）提示
   ▼
[Step 3] ユーザー承認 ＋ 「最新マスターコード添付 ＆ コード生成許可」の受領
   ▼
[Step 4] 許可された 1 フェーズ（1 ファイル）のみ、提案内容どおりに全コード完全版を生成
   ▼
[Step 5] 完了報告（フェーズ番号・ファイル名）＆ 次フェーズ（ファイル名）の有無を報告 → [Step 3] へ
```

| ユーザーからの指示パターン | AI の正解アクション | 禁止行動 |
| :--- | :--- | :--- |
| **「〜を作りたい」「改善案を分析・提案して」** | 設計書・分析・決定論的シミュレーション・提案・フェーズ計画のみ提示し、許可を求める | いきなり実装コードを書き出す／架空勝率を創作する |
| **「提案に問題・矛盾・無理がないか検証して」** | 全関連ファイル・数式・実機制約で再検証し、穴があれば正直に訂正・改訂案を出す | 検証せずコードを生成する |
| **「最新マスターコードを添付した。コード生成を許可する」** | 添付コードをベースに**提案内容のみ**反映し、6大ルール厳守で対象1ファイルの全コードを生成・完了＆次ファイル報告 | 提案外の修正／一部省略／次ファイルの勝手な同時生成／報告漏れ |
| **「全コードを分析・シミュレーションして問題点を洗い出して」** | バランス・完成度・面白さ・操作性・見た目・不具合・先祖返り・負荷・音・リークを網羅分析しレポートのみ出力 | 勝手に修正版コードを添付する |

---

# PART 1：全ゲーム共通基盤（シングルプレイ・マルチプレイ両用） `[共通]`

> **適用範囲**：シングルプレイ専用ゲーム・マルチプレイ対応ゲームの**すべて**に適用されます。

---

## 第1章 `[共通]`：配信アーキテクチャ（Minimal Loader・完全絶対URL・ESModuleキャッシュ統一）

GRAVITY iPhoneアプリ内でWebゲームを運用する場合、管理画面に直接本体を書かず、**「Layer 1：最小ローダーHTML」＋「Layer 2：外部ホスティング本体」**の 2 層構造を標準規格とします。これにより、修正やバランス調整を審査待ちゼロで即時反映できます。

### 1.1 システム全体レイヤー図（iPhone専用構成）

```text
+---------------------------------------------------------------------------------+
|                         GRAVITY Native Client (iPhone / iOS)                    |
|  +---------------------------------------------------------------------------+  |
|  | Native Layer (iOS)                                                        |  |
|  |  - JSBridge (window.parent.postMessage / [マルチ時] window.AgentSDK)       |  |
|  |  - ネイティブ上部バー（戻る / シェア / 「…」公式メニュー）＆ ノッチ/Dynamic Island |  |
|  |  - slme://internal URIスキームのインターセプト・ネイティブ画面遷移           |  |
|  |  - [マルチ時] Native WebSocket / DM招待部屋ID注入 / 右辺「ルーム招待 ⇧」重畳 |  |
|  +-------------------------------------+-------------------------------------+  |
|                                        | (同一Window JSBridgeバインド)          |
|  +-------------------------------------v-------------------------------------+  |
|  | iOS WebKit In-App WebView (単一Windowコンテキスト)                         |  |
|  |  +---------------------------------------------------------------------+  |  |
|  |  | [Layer 1] Minimal Loader HTML (GRAVITY管理画面へ登録する静的HTML)     |  |  |
|  |  |   - iPhone専用 viewport (user-scalable=no, viewport-fit=cover)       |  |  |
|  |  |   - <base href="https://.../project/"> (完全絶対URL・末尾/必須)       |  |  |
|  |  |   - 共通ライブラリ / [マルチ時] AgentSDK を完全絶対URLでロード        |  |  |
|  |  |   - 5分キャッシュバスター付き完全絶対URL import() で本体を起動        |  |  |
|  |  +----------------------------------+----------------------------------+  |  |
|  |                                     | (ESModule Dynamic Import)           |
|  |  +----------------------------------v----------------------------------+  |  |
|  |  | [Layer 2] Application Core (GitHub Pages / Cloudflare Pages / CDN)  |  |  |
|  |  |   ※物理配置はすべてルート直下の同一階層（フラット配置・サブフォルダなし）|  |  |
|  |  |   - main.js ＋ 各責務モジュール群（論理4層・循環参照ゼロ）           |  |  |
|  |  +---------------------------------------------------------------------+  |  |
|  +---------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------+
```

### 1.2 開発者側 `<iframe>` 読み込み厳禁の理由（合法例外との明確な区別）
*   **絶対禁止**：Layer 1 の HTML 内に開発者側で `<iframe src="https://...">` を置いてゲーム本体を読み込まないこと。ゲーム本体はローダーとクロスオリジン（別ドメイン配信）になるため、同一オリジンポリシーにより `iframe` 内から親ウィンドウの `window.AgentSDK` 等の JSBridge へアクセスできず、SDK のバインドもトップウィンドウ前提のため機能しません。本体読み込みは必ず **ESModule の `import(url)`** を使用します。
*   **混同してはならない 2 つの合法仕様**：
    1. **プラットフォーム親枠へのスコア送信**（第2章 2.2）：`window.parent.postMessage` は GRAVITY プラットフォーム側がゲーム HTML 全体をホストする親枠への公式通知であり、開発者側の `<iframe>` ネストとは別物です。
    2. **ネイティブ遷移用の 0×0 非表示 `<iframe>` キック**（第2章 2.3）：`slme://internal` 起動時の 404 クラッシュを防ぐための一時的な非表示 `<iframe>` 生成は合法かつ必須です。

### 1.3 URL解決メカニズム・完全絶対URL規約・ルート相対パス厳禁・ESModuleキャッシュ統一原則
HTML 要素と ESModule では基準 URL の解決仕様が異なるため、以下を厳守します。

1. **Layer 1（Loader HTML）と動的アセットは「`https://...` 完全絶対URL」で統一**:
   *   `<base href="https://your-host.github.io/your-game/">` を `<head>` 最上部へ記述（末尾 `/` 必須）。
   *   Layer 1 の `<script>`, `<link>`, 初回 `import()` および JS 内の外部画像・JSON 参照（`export const ASSET_BASE_URL = 'https://your-host.github.io/your-game/';`）は完全絶対URLを使用する。
   *   Layer 1 の初回エントリには 5 分（300 秒）単位のキャッシュバスターを付与する。
   ```javascript
   const cacheBuster = Math.floor(Date.now() / 300000);
   const entryUrl = `https://your-host.github.io/your-game/main.js?v=${cacheBuster}`;
   import(entryUrl).catch((err) => {
     console.error('[Loader] Failed to load main.js:', err);
   });
   ```
2. **Layer 2（JS モジュール間の `import`）の解決仕様とキャッシュバスター統一原則**:
   *   ESModule 内の `import` は `<base href>` ではなく **その JS ファイル自身の URL 基準** で解決される。物理フラット配置（第3章）のうえ、`./xxx.js?v=N` または完全絶対URL `https://.../xxx.js?v=N` で統一する。
   *   **先頭 `/` のルート相対パス（例：`'/main.js'`）は GRAVITY ローダー上で親オリジンのルートを向き 404 になるため絶対厳禁**。
   *   **【重要】ESModule `?v=` キャッシュバスター完全統一原則**：ESModule 仕様では URL クエリが 1 文字でも異なると（例：`./audio.js?v=7` と `./audio.js?v=8`）**別々のモジュールインスタンスとして 2 重読み込み**され、`audioCtx`・`engine/world`・`idCounter` 等のシングルトン状態が分裂して崩壊する。依存ファイル間で `?v=` を使う場合は**全ファイルで常に同一番号に統一**し、新しい名前付き `export` を追加して本番更新する際も**全ファイル一括で番号を更新**すること。
3. **CORS ヘッダー**: GitHub Pages / Cloudflare Pages は標準対応。独自サーバーは `Access-Control-Allow-Origin: *` 必須。

### 1.4 Minimal Loader（Layer 1）標準構成・自律DOMマウント順序・CDNバージョン固定・白フラッシュ防止
*   **白フラッシュ防止**：Layer 1 のインライン CSS で `html, body` にゲーム背景色・`overflow: hidden`・`position: fixed`・WebKit マスク（第7章 7.1）を即時適用する。
*   **外部 CDN ライブラリのバージョン固定**：物理エンジン等（Matter.js / Three.js 等）を ESM CDN から読み込む場合、破壊的変更による突然の起動不能を防ぐため、バージョン指定 URL（例：`https://esm.sh/matter-js@0.20.0`）を推奨する。
*   **自律 DOM マウント順序 ＆ 即時起動**：`main.js` 冒頭で他モジュールの DOM 参照より前に必ず **`injectStyles()` $\to$ `mountDOM()`** を同期実行する。動的 `import()` 経由では `DOMContentLoaded` が発火済みの場合があるため、`document.readyState === 'complete' || document.readyState === 'interactive'` で即起動する。完了後に初期スピナーを 250ms でフェードアウト除去し、`import()` 失敗時は再読み込みボタンを表示する。

---

## 第2章 `[共通]`：GRAVITY プラットフォーム共通連携（環境判定・公式スコア送信・ネイティブ遷移）

### 2.1 環境判定の厳格分離（`isInAppWebView` vs `hasAgentSDK`）
「上部ネイティブバー余白が必要か（WebView 判定）」と「マルチプレイ SDK が使えるか（AgentSDK 判定）」を混同すると、シングルプレイ専用ゲームや通常ブラウザ・プレビュー環境で誤動作します。以下の 2 軸へ明確に分離します。

```javascript
export const PlatformDetector = (() => {
  const hasWindow = typeof window !== 'undefined';
  const ua = (typeof navigator !== 'undefined' && navigator.userAgent) ? navigator.userAgent : '';
  const hasAgentSDK = hasWindow && typeof window.AgentSDK !== 'undefined';
  const isGravityUA = /gravity/i.test(ua);
  const isIPhone = /iPhone/i.test(ua);
  const isIOSWebView = isIPhone && !/Safari\//i.test(ua);
  // GRAVITY内判定は SDK / GRAVITY UA を正とし、汎用 iOS WebView 判定は
  // SDK 初期化完了までの暫定値としてのみ使う（初期化後に再判定する）
  const isInAppWebView = hasAgentSDK || isGravityUA || isIOSWebView;
  return { hasAgentSDK, isInAppWebView, isIOSWebView };
})();
```
*   `PlatformDetector.isInAppWebView`：上部ネイティブヘッダー回避余白（`52px` vs 通常ブラウザ `8px`）の切替に使用。`isIOSWebView` は他アプリ内ブラウザでも真になり得るため、SDK 初期化が完了したら `hasAgentSDK || isGravityUA` で再判定し、GRAVITY 外では `8px` 側へ倒すこと（本書の対象は GRAVITY iPhone アプリのみ）。
*   `PlatformDetector.hasAgentSDK`：マルチプレイ機能・ユーザー情報取得の可否判定に使用（未接続時はソロモードへグレースフルフォールバック）。

### 2.2 GRAVITY公式スコア送信仕様（`window.parent.postMessage` ＆ 確定瞬間1回限定・デバッグ時遮断・競技保護）
シングル・マルチを問わず、GRAVITY ランキング対応ゲームでは `window.parent.postMessage` を使用して最終スコアを送信します。

```javascript
export function submitGravityScore(score) {
  const numeric = Number(score);
  const safeScore = Number.isFinite(numeric) ? Math.max(0, Math.floor(numeric)) : 0;
  try {
    if (typeof window !== 'undefined' && window.parent && window.parent !== window) {
      window.parent.postMessage({ type: 'gameOver', score: safeScore }, '*');
    }
  } catch (err) {
    console.warn('[GravityScore] Failed to submit score:', err);
  }
}
```
*   **送信先オリジン**：上記サンプルの `'*'` は GRAVITY 親枠のオリジンが固定できない場合の指定です。固定できる環境では明示オリジンを指定し、不要な宛先への送信を避けること。
*   **確定瞬間・1 プレイ 1 回限定送信**：`hasReportedScore` フラグで二重送信を厳格遮断する。ゲームオーバー後に余韻演出（第7章 7.6）を挟む場合も、待ち時間中に画面を閉じられてスコアが欠落しないよう**ゲームオーバー確定瞬間にスナップショットスコアを即時送信**する。
*   **デバッグ有効時の公式スコア送信自動遮断**：`reportFinalScoreOnce()` の冒頭へ **`if (ENABLE_DEBUG_TOOLS) return false;`** を常設し、ステージワープ等の開発テスト結果による本番ランキング汚染を構造的に防止する（※公開前に必ず `ENABLE_DEBUG_TOOLS = false` へ切り替えて送信を有効化すること）。
*   **モード別保護 ＆ 遅延稼ぎ封鎖**：評価軸が異なる複数モードがある場合は公式対象モードのみ送信し非対象モードではバイパス（UI にも明記）する。また無限スポーンする敵・障害物から得点できるゲームでは、**個体ごとの獲得済みスコア追跡（二重取り防止）＋ステージ内得点上限キャップ**を設け、意図的な遅延稼ぎによるランキング崩壊を封鎖する。

### 2.3 内部ネイティブルーティング（`slme://internal` 5大コマンド ＆ 404黒画面クラッシュ3大対策）
製作者プロフィール誘導や投稿シェア等のネイティブ画面起動を行う場合の共通規格です。

```text
slme://internal?type=5&ani=1&url={encodeURIComponent(innerUrl)}
  └─ innerUrl = {command}?0={encodeURIComponent(JSON.stringify(paramObj))}
```
（`type=5`: ネイティブ画面起動 / `ani=1`: スライドインアニメーション有効化）

| 機能 | `command` | 主要パラメータ (`paramObj`) |
| :--- | :--- | :--- |
| **プロフィール** | `usercenter` | `{ uid: Number(internalUid), selectedIndex: 0, web_url: "https://www.gravity.place/user/" + internalUid, s: "web", b: "user" }` |
| **新規投稿 (シェア)** | `makefeed` | `{ s: "web", b: "makefeed", text: "...", url: gameUrl, link: gameUrl, shareUrl: gameUrl, ugcGameId: "..." }` |
| **惑星 (コミュニティ)** | `stardetail` | `{ starId: Number(starId), s: "web", b: "star", web_url: "https://www.gravity.place/star/" + starId }` |
| **投稿詳細** | `feeddetail` | `{ id: String(feedId), s: "web", b: "feed", web_url: "https://www.gravity.place/detail/" + feedId }` |
| **質問ひろば** | `hotquestiondetail` | `{ qid: String(qid), s: "web", b: "ask_feed", selectedIndex: 0, web_url: "https://www.gravity.place/ask-feed/" + qid }` |

#### 404黒画面クラッシュを防ぐ 3 大厳守ルール
1. **`window.open` / `location.href` 禁止** $\to$ **シングルトン非表示 `<iframe>` キック方式**のみを使用する。
2. **`<button>` ＋ `e.preventDefault()` 禁止** $\to$ トリガーは **`<div role="button">`** にし、**`e.stopPropagation()` のみ**（＋800ms デバウンス）を使う。
3. **表示用 Gravity ID 禁止** $\to$ 必ず **真の内部 `user_id`（数字のみ抽出）** を渡す（詳細は第8章 8.1）。

```javascript
export const GravityRouter = {
  _lastKickTime: 0,
  openProfile(internalUid) {
    const now = Date.now();
    if (now - this._lastKickTime < 800) return;
    if (!internalUid || internalUid === 'local_user' || internalUid === 'null') return;
    const cleanId = String(internalUid).replace(/[^0-9]/g, '');
    if (!cleanId) return;
    this._lastKickTime = now;

    const paramObj = {
      uid: Number(cleanId),
      selectedIndex: 0,
      web_url: 'https://www.gravity.place/user/' + cleanId,
      s: 'web',
      b: 'user'
    };
    const innerUrl = 'usercenter?0=' + encodeURIComponent(JSON.stringify(paramObj));
    const deepLink = 'slme://internal?type=5&ani=1&url=' + encodeURIComponent(innerUrl);

    const existing = document.getElementById('gravity-deeplink-frame');
    if (existing) existing.remove();

    const iframe = document.createElement('iframe');
    iframe.id = 'gravity-deeplink-frame';
    iframe.style.cssText = 'position:absolute;width:0;height:0;opacity:0;pointer-events:none;border:none;display:none;';
    iframe.src = deepLink;
    document.body.appendChild(iframe);
    setTimeout(() => { if (iframe.parentNode) iframe.parentNode.removeChild(iframe); }, 1000);
  }
};
```

---

## 第3章 `[共通]`：物理フラット配置・論理4層アーキテクチャ・状態管理・本番衛生規約

### 3.1 物理フラット配置（サブフォルダ禁止）と論理4層レイヤー構成テンプレート
*   **物理フラット配置の絶対原則**：サブフォルダ（`src/`, `js/`, `ui/` 等）を作らず、**全 HTML・JS・アセットをルート直下の同一階層に配置**する（階層ズレによる 404・旧ファイル残留を物理根絶）。
*   **論理 4 層の一方通行依存（循環参照ゼロ）**：`import` は常に「上位 Tier $\to$ 下位 Tier」の一方通行のみとする。唯一の例外として、Tier 4 内では統合役の `main.js` から同 Tier の部品（`style.js` / `dom_ui.js` / `input.js` 等）への参照を許可する（部品から `main.js` への逆参照は禁止）。

| 論理層 | `[共通]` 全ゲーム基本ファイル（シングル・マルチ両用） | `[マルチ専用]` マルチプレイ時のみ追加するファイル |
| :--- | :--- | :--- |
| **Layer 1** | `gravity_loader.html`（本番ローダー）, `index.html`（単体確認用） | — |
| **Tier 1（基盤）** | `constants.js`（定数・`ENABLE_DEBUG_TOOLS`）, `world_state.js`（共有状態・一元パージ）, `audio.js`（Web Audio） | `net_protocol.js`（丸め・UTF-8長・タプル圧縮） |
| **Tier 2（機構）** | `physics.js`（固定刻み物理・空間クランプ）, `world.js`（地形・プール）, `camera.js`（カメラ）, `materials.js`（3D時）, `gravity_router.js`（遷移利用時） | — |
| **Tier 3（業務）** | `entity.js`（キャラ・物体）, `combat.js` / `solver.js`（衝突・排斥）, `ai.js`（NPC時）, `game_mode.js`（ルール・勝敗） | `network.js`, `net_broadcaster.js`, `net_handlers.js`, `host_migration.js`, `net_lobby_hooks.js` |
| **Tier 4（統合・UI）** | `style.js`, `dom_ui.js`, `render.js` / `hud.js`, `input.js`, `main.js` | `menu.js`, `danmaku.js`, `boot.js`（DM招待 Auto-Join） |

### 3.2 配列インプレース更新原則・種別明示フラグ・`NaN`/`Infinity` 防護
1. **配列インプレース更新原則**：複数モジュールが参照する共有配列（`allEntities` 等）はリセット時に再代入せず、必ず `allEntities.length = 0; allEntities.push(...);` でメモリ番地を維持する（参照乖離による描画・判定断絶を根絶）。
2. **種別の明示ラベル・フラグ刻印**：数値 ID や座標推測でエンティティ種別を判定しない。生成時に必ず `body.label = 'floor' / 'wall_left'` や `entity.isHumanPlayer = true / false` 等の明示メタデータを刻印する（例：左右壁バンクショットを着地と誤認するバグを防止）。
3. **`NaN` / `Infinity` 伝播防止**：座標・速度・スコア・タイマーの境界では `Number.isFinite()` ガードを徹底し、1 フレームの異常値による全画面・物理崩壊を防ぐ。

### 3.3 状態パージの一元化・非同期タイマー完全解放・`localStorage` 安全ラッパー
1. **状態パージの一元化**：リトライ・再起動・退室時のリセット処理（全プール隔離・ID抹消、保留キュー・クールダウンマップ・演出プール・入力状態 `resetInputState()` の全クリア、物理エンジンの `Events.off` $\to$ `Engine.clear`）は**単一の初期化／パージ関数へ集約**する。
2. **非同期タイマーの完全解放 ＆ 世代管理**：クールダウン（`dropCooldownTimer`）・演出遅延等の `setTimeout` / `setInterval` は必ず ID を保持し、リトライ・状態遷移時に `clearTimeout` する（必要に応じ `sessionId++` で古いセッションのコールバック誤発火を遮断）。
3. **`localStorage` 安全ラッパー（WebView 例外防護）**：自己ベストや設定保存で `localStorage` を使う場合、iOS WebView のストレージ制限やプライベートモードで例外を投げゲームが落ちる恐れがあるため、必ず `try-catch` ＋メモリフォールバックで包む。
   ```javascript
   export const SafeStorage = {
     _mem: new Map(),
     get(key, fallback = null) {
       try { const v = window.localStorage.getItem(key); return v !== null ? v : fallback; }
       catch { return this._mem.has(key) ? this._mem.get(key) : fallback; }
     },
     set(key, val) {
       this._mem.set(key, String(val));
       try { window.localStorage.setItem(key, String(val)); } catch {}
     }
   };
   ```

### 3.4 開始待機状態の進行停止原則 ＆ デバッグ機能の 3 層遮断ルール
*   **開始待機状態の進行停止（`isWaitingStart` 2 重ガード）**：初回起動時に開始説明カードを表示している間は、背景のアイドル動作・描画のみ維持し、**入力受付・スポーン補充・ゲームタイマー・敵出現・勝敗判定は完全停止**させる（タップ開始前に勝手に盤面崩壊・0点終了する事故を防止）。
*   **デバッグ機能の 3 層遮断**：`constants.js` の単一フラグ（`export const ENABLE_DEBUG_TOOLS = false;`）で制御し、リリース時は **①ロジック層（デフォルト OFF・公式スコア自動遮断連動） $\to$ ②DOM 層（物理削除・占有帯計測からも除外） $\to$ ③イベント層（バインド削除）** の 3 層すべてを遮断する。

---

## 第4章 `[共通]`：ゲームループ・時間保護・物理演算・空間衝突最適化

### 4.1 `rAF` 単一保証・復帰時 `dt` クランプ・WebGLコンテキストロスト防護（非破壊再構築）
1. **`requestAnimationFrame` 単一保証**：二重起動による 2 倍速暴走を防ぐため、起動前に必ず単一 ID を `if (animFrameId) { cancelAnimationFrame(animFrameId); animFrameId = null; }` で解除する。
2. **復帰時 `dt` クランプ**：可変更新の経過時間は最大 `100ms`（物理アキュムレータは最大 `33.33ms`）へクランプする。なお描画側 `dt`（最大 100ms）と物理の実進捗（最大 33.33ms）は長時間フレームで乖離するため、演出・判定タイマーは生の描画 `dt` ではなく物理の実実行時間（4.2 の `executed * fixedSubDelta`、または仮想時計 `simTimeMs`）へ同期させること。
3. **WebGL コンテキストロスト防護 ＆ 論理状態非破壊再構築（3D ゲーム必須）**：iPhone バックグラウンド長期放置後の GPU リソース強制解放（黒画面）に備え、`webglcontextlost`（`e.preventDefault()` ＋ループ停止＋入力/音停止）および `webglcontextrestored` を監視する。復帰時は**旧 `PMREMGenerator` / `WebGLRenderTarget` を `.dispose()` してから環境マップを再生成**し、進行中の論理エンティティ配列（位置・ダメージ状態・乗車中ギミック等）を破棄せず 3D メッシュのみを再構築してシームレス復帰する。

### 4.2 60Hz基準 固定タイムステップ＆サブステップ駆動（30Hz / 60Hz / 120Hz ProMotion でシミュレーション刻み一致）
iPhone は機種・低電力設定により **30Hz / 60Hz / 120Hz** で描画レートが変動します。可変 `dt` のまま物理エンジンやバネ・減衰を回すと 120Hz 端末で弾道や難易度が激変し競技公平性が崩壊するため、**60Hz 基準の固定タイムステップ・アキュムレータ**を標準とします。

```javascript
const FIXED_FRAME_MS = 1000 / 60;
let physicsAccumulatorMs = 0;

export function stepPhysics(deltaMs, substeps = 4, onSubStep) {
  const fixedSubDelta = FIXED_FRAME_MS / substeps;
  const maxFrameDelta = FIXED_FRAME_MS * 2; // 33.33ms 上限
  const clamped = Math.max(0, Math.min(Number.isFinite(deltaMs) ? deltaMs : FIXED_FRAME_MS, maxFrameDelta));
  physicsAccumulatorMs = Math.min(physicsAccumulatorMs + clamped, maxFrameDelta);

  const maxSteps = substeps * 2; // スパイラル・オブ・デス防止
  let executed = 0;
  while (executed < maxSteps && physicsAccumulatorMs >= fixedSubDelta) {
    onSubStep(fixedSubDelta, executed);
    physicsAccumulatorMs -= fixedSubDelta;
    executed++;
  }
  return executed * fixedSubDelta;
}
```
*   1 フレーム基準の減衰係数 $d_{\text{frame}}$ をサブステップ $S$ へ適用する場合は必ず $d_{\text{step}} = d_{\text{frame}}^{1/S}$ へ等価変換する（可変 `dt` 移動ゲームでも $v \leftarrow v \cdot d^{60 \Delta t}$ の指数減衰を使用）。
*   物理連動の判定タイマー（押込継続時間等）は `rAF` 生時間ではなく **実実行物理時間 `executed * fixedSubDelta`** へ同期させる。

### 4.3 iPhoneバックグラウンド復帰時の壁時計タイマー破壊防止（仮想時計 / アクティブ選別シフト）
GRAVITY プレイ中の通知確認・DM 返信で数秒〜数分バックグラウンドへ離脱すると、物理は止まっていても **`Date.now()` 参照タイマーだけが進み**、復帰瞬間に「空中フェイルセーフ強制着地」「無敵・フラッシュ即消滅」「合体ディレイ途中打ち切り」が一斉暴発します。
*   **標準対策（いずれかを必ず採用）**：
    1. **ゲーム内仮想時計 `simTimeMs`（新規開発最推奨）**：全ゲーム内タイマーを `stepPhysics()` の実進捗分のみ加算される仮想時刻へ統一する。
    2. **壁時計ギャップのアクティブ選別シフト**：`Date.now()` ベースの場合は **`stepPhysics()` の直前**に `wallGapMs = nowWallMs - lastWallTimeMs` を計測し、`wallGapMs > 200ms` なら「離脱直前（`prevWallMs`）時点でアクティブ進行中だったタイマーのみ（`until > prevWallMs` で厳密選別）」へ `wallGapMs` を加算する（開始・リトライ時は `lastWallTimeMs` を**現在時刻 `nowWallMs` へリセット**する。`0` へ戻すと初回フレームで `wallGapMs` が巨大化し全タイマーが誤シフトするため厳禁）。

### 4.4 物理ステップと破棄・生成のイベントキュー分離（排他ロック）・バッチ位置適用・共有判定バッファ即時無効化＆1攻撃1ヒット保証
1. **イベントキュー分離 ＆ 排他ロック**：`collisionStart` / `collisionActive` 内で物理世界から剛体を直接削除・追加すると内部イテレータが破壊される。成立瞬間に排他ロック（`entity.isMerging = true` 等）を刻印して事前確保キューへ予約し、ステップ完了後の **`afterUpdate` で一括削除 $\to$ 生成 $\to$ `.length = 0`** を行う。
2. **バッチ変位蓄積 ＆ AABB 即同期**：多体排斥ソルバー等で同一剛体へ複数方向から位置補正が掛かる場合、事前確保 `Float64Array` へ変位を蓄積して **1 剛体あたり最大 1 回の位置適用**へ集約し、適用直後に `centroid` と `aabb` をインプレース即同期して後続ペア判定の 1 ステップ遅延を防ぐ。
3. **共有判定バッファの即時無効化（同一ステップ内貫通・二重反動防止）**：GC 削減のため事前確保した共有攻撃判定ボックス（`workBuffers.hitBox` 等）を同一サブステップ内で複数種エンティティへ順次渡す場合、硬い敵に弾かれて攻撃が中断された際は攻撃タイマーを `0` にするだけでなく、**その場で `workBuffers.hitBox.active = false` を即時適用**し、同一サブステップ内の後続エンティティへの貫通ヒットや二重反動を遮断する。
4. **持続判定の連番 ID による 1 攻撃 1 ヒット保証**：複数フレーム持続する攻撃判定で多段 HP 敵を殴る場合、攻撃発火ごとに連番（`attackSeq++`）をインクリメントし、被弾対象側へ `lastHitAttackSeq` を記録して **`target.lastHitAttackSeq === attackSeq` を弾く** ことで、1 振りで多段ヒット即死する不具合を防止する。

### 4.5 完全ゼロアロケーション空間ハッシュ（32bit負座標対応キー）・CCD 3大ワープ誤爆防止
1. **負座標完全対応 32bit 整数ハッシュキー（文字列キー禁止）**：
   $gx, gy \in [-32768, 32767]$ をオフセット `32768`（`0x8000`）＋16bit マスクで衝突ゼロエンコードする。
   ```javascript
   const gx = Math.floor(x / GRID_SIZE);
   const gy = Math.floor(y / GRID_SIZE);
   const key = (((gx + 32768) & 0xFFFF) << 16) | ((gy + 32768) & 0xFFFF);
   const decodedGx = ((key >>> 16) & 0xFFFF) - 32768;
   const decodedGy = (key & 0xFFFF) - 32768;
   ```
   `Map.values()` を使わず `activeCells` 配列で追跡してフレーム先頭で `cell.length = 0` 返却し、巨大化対応として `searchRange = Math.max(1, Math.min(3, Math.ceil(radius / GRID_SIZE)))` を動的適用する。
2. **連続衝突判定（CCD）の 3 大ワープ誤爆防止**：
   *   **変位上限クランプ**：変位二乗上限（例：`MAX_CCD_DISPLACEMENT_SQ = 10000`）超過時は点判定へフォールバック。
   *   **ワープ時履歴一括シフト（`shiftHistory(dx, dy)`）**：テレポート時は `prevX/Y` と全軌跡を同時シフト。
   *   **リスポーン直後スキップ ＆ 同フレーム撃破ガード**：履歴長 $< 2$ はスキップ、`target.isDead || target._hasBeenKilled` は即時除外。

### 4.6 壁際スライディング・同座標NaN防護・判定タイマー高速減衰（ヒステリシス）
*   **同座標 NaN ガード**：距離 `< 0.001` の完全重複時は $0 / 0 = \text{NaN}$ を防ぐフォールバック単位ベクトル＋`dist = 1.0` を適用。
*   **壁際スライディング**：外壁押し込み時は法線成分を直交接線方向へ逃がしスタック・高速振動を防止。
*   **判定タイマーの高速減衰（1 フレーム即 0 リセット禁止）**：ゲームオーバー継続判定（バンパー押込・デッドライン超過等）で条件を 1 フレームでも割った瞬間に `0` へ戻すと物理微振動で判定がブレる。未達時は **`timer = Math.max(0, timer - dt * 2.5)`** の高速減衰（または ON/OFF ヒステリシス）を適用する。

---

## 第5章 `[共通]`：メモリ管理（GC根絶）＆ レンダリング最適化（2D Canvas / 3D WebGL）

### 5.1 CPU負荷・GCスパイク根絶（純粋算術丸め・事前確保バッファ・O(1)プール管理＆全確保配列基準クリア）
1. **純粋算術丸め（`toFixed()` 禁止）**：`round1 = (v) => Math.round(v * 10) / 10;` 等で毎フレーム文字列生成をゼロ化。
2. **事前確保バッファ ＆ スナップショット再利用**：ループ内で `new Vector3()` や `{ x, y }` リテラルを作らず、`tempVec`, `tempForce`, `pointerStateSnapshot` をインプレース再利用する。プール要素の未使用スロットは破棄済みエンティティへの強参照残留を防ぐため `entry.ref = null` で切る。距離比較は二乗比較（`dx*dx + dy*dy < rSq`）を徹底する。
3. **O(1) プール管理 ＆ 全確保済み配列基準の冪等クリア**：
   *   空き探索は空きスタックによる **$O(1)$ Free List**、エフェクトは固定長リングバッファ（例：8 要素）、軌跡は固定長リングバッファ、順序不要配列削除は末尾入替＋`pop()` の $O(1)$ スワップ POP を使う。
   *   **【重要】全クリア時の残留ゴミ・プール目減り防止**：ステージ遷移やリトライ時に状態側（`purgeWorldState`）が論理配列（`entities.particles` 等）を先に空にすると、後続の描画側（`clearParticles`）が論理配列を回しても 0 回となり、メッシュが `visible = true` のまま画面に静止残留（シミ化）しつつ Free List へ返却されず上限が目減りする。必ず **起動時に確保した全オブジェクト配列（`allPoolMeshes`）** を併設し、全クリア時は **`allPoolMeshes` 全件を走査して強制非表示＋Free List 全件再構築**を行うこと（呼び出し順に依存しない冪等クリア）。

### 5.2 GPU・Retina DPR上限制御・120Hz描画上限アキュムレータ・時間ベース演出・リザルト静止省電力
1. **Retina DPR 上限制御**：iPhone Pro 系の 3x（ピクセル数 9 倍）は GPU・電池を激しく消耗するため、`maxDpr` を固定する（WebGL・高精細 2D パズルは最大 **`2`**、大量描画 2D アクションは **`1`**＋`getContext('2d', { alpha: false })`）。
2. **120Hz ProMotion 端末向け 60fps 描画上限アキュムレータ（3D WebGL・高負荷 2D 推奨）**：固定物理ステップを 60Hz にしても `rAF` 毎に `render()` を走らせると 120Hz 端末で GPU 負荷・発熱が倍増する。物理・入力・音響同期は毎 `rAF` で回し、描画更新のみ **`renderAccumMs >= 12.0` ms** のアキュムレータで 60fps 上限へ制御する（※`16.6ms` 閾値だと 60Hz 機のジッタ `$15.8\text{ ms}$` で誤スキップし 30fps 落ちするため、`12.0ms` 閾値とする）。
3. **時間ベース演出の徹底（`frameCount` 依存禁止）**：点滅・脈動・ハイライトは `frameCount * 0.1` にすると 120Hz 機で 2 倍速になる。必ず `performance.now() * 0.001` の定数角周波数（秒ベース）とし、経過時間算出には NTP 逆行対策の `Math.max(0, now - startTime)` を入れる。
4. **リザルト静止中の省電力**：ゲームオーバー後の完全静止状態（全フラッシュ・余韻アニメーション終了後）では、高負荷探索（内接円探索等）およびリサイズ以外の不要な毎フレーム再描画をスキップして電池消費を抑える。

### 5.3 Canvas 2D 最適化 ＆ 3D WebGL 最適化
#### Canvas 2D 5 大実機最適化（iOS WebKit で劇的に効く項目）
1. **`ctx.shadowBlur` 絶対禁止**：CPU/GPU 負荷が跳ね上がるため、発光や影は「半透明シルエットのオフセット描画」や「太め半透明 `stroke` 先行描画」で代替する。
2. **フォント文字列の量子化キャッシュ（`Map`）**：`0.5px` または `1px` 刻みで量子化したフォント文字列を `Map` にキャッシュし、毎フレームの結合とグリフ再生成を防ぐ。
3. **通常変換（`scale === 1.0` 等）の `save/translate/scale/restore` 省略**。
4. **色別バッチ描画バケット**：大量の円・パーティクルは色ごとに 1 回の `beginPath() 〜 fill()` へ集約。
5. **`arcTo` ベースの角丸ヘルパー**：旧 iOS WebView 互換のため `ctx.roundRect()` に依存しない。

#### 3D WebGL（Three.js）4 大実機最適化
1. **`THREE.InstancedMesh` の集約・消失防止・破棄**：大量の静的同一メッシュは `InstancedMesh` へ集約し、カメラ端での誤カリング消失を防ぐため必ず **`frustumCulled = false`** を設定する。後から個別崩落・消滅する動的パーツは混ぜず、ステージ破棄時の `disposeHierarchy()` では `obj.isInstancedMesh` の `.dispose()` も忘れず実行する。
2. **ジオメトリ／マテリアル共有キャッシュ**：繰り返し生成リソースはパラメータキーで **`Map` キャッシュ＋`sharedGeometriesSet` / `sharedMaterialsSet` 登録**し、不要ステージ破棄時は共有セット以外を `disposeHierarchy` で確実に `.dispose()` する。キャッシュには上限件数を設け、ステージ破棄時に未使用分を解放して際限ない増殖を防ぐこと。
3. **プレイヤー追従シャドウのテクセルスナップ**：`DirectionalLight` のシャドウカメラ範囲はワールド全体ではなく**プレイヤー周辺のみ（例：$\pm 22\text{m}$）へ毎フレーム追従**させ、移動時の影輪郭の震え（シャドウ泳ぎ）を防ぐため **1 テクセル幅（`shadowRange / shadowMapSize`）刻みで位置を丸めて追従**させる。
4. **遠景・背景シルエットのフラット材質化（IBL 色ムラ防止）**：`RoomEnvironment` やリムライトを使用する 3D シーンで背景の箱や遠景に PBR 材質（`MeshStandardMaterial`）を使うと、環境マップの反射やリム光が乗って「ぼやけたシミ状の色ムラ」や「別ステージの色浮き」を起こす。背景シルエットは **`MeshBasicMaterial({ fog: false })` ＋ 背景色からの均一明度シフト（例：RGB `$+10 \sim +12$`）** を用い、シェーダ負荷削減と均一な視認性を両立する。

### 5.4 カメラ・追従ラベル描画工学 ＆ `try-finally` 保護
*   **3 段階マルチスケールグリッド**：ズーム倍率に応じて近・中・遠景グリッドの透過率をフェードしモアレ防止。
*   **画面実寸逆算スケーリング**：$\text{badgeScale} = \text{targetApparent} / \text{camScale}^{0.85}$ でズームアウト時の豆粒化を防止し、`measureText` 幅は基準サイズで 1 回だけキャッシュ。
*   **重い文字位置探索のフレーム分散キャッシュ**：最大内接円探索等はワールド座標ではなく**重心相対オフセットをキャッシュ**し、`(frameCount + idx) % 3 === 0`（または `50ms` 間隔）で均等分散間引きすることで追従ズレ 0px を保ちつつ探索コストを大幅に削減する（削減率は対象数と探索方式で変動するため、実測で確認すること）。
*   **連続値直結追従 ＆ 楕円クリアランス**：離散履歴ではなく連続更新角度等を参照し、横長ラベルは $|\cos(\theta)|$ に応じた楕円クリアランスを設ける。
*   **階層的 LoD ＆ Offscreen ミニマップ**：遠方装飾は `visible = false`、ミニマップは Offscreen Canvas へ 30FPS（2 フレームに 1 回）描画。
*   **3D ネームプレート `depthTest` 指針**：可読性最優先の見下ろし対戦は「足元投影＋`depthTest: false, renderOrder = 999`」、空間遮蔽重視なら「頭上配置＋`depthTest: true`」。
*   **Canvas 例外保護**：描画単位ごとに必ず `try { ctx.save(); ... } finally { ctx.restore(); }` と `Number.isFinite()` ガードを置く。

---

## 第6章 `[共通]`：Web Audio API 動的音響エンジン（デフォルトOFF・画面復帰ハード初期化・爆音＆聴覚疲労防止）

外部 MP3/WAV のロード遅延・キャッシュ不整合を排除するため、**Web Audio API による 100% プログラム動的波形合成**を標準とします。

### 6.1 音はデフォルトOFF（必須）・同期ハード初期化・停止中発音の完全遮断
1. **【必須規約】音はデフォルト OFF（ミュート開始）**：
   *   アプリ起動時の初期状態は**必ず `soundEnabled = false`（ミュート／音 OFF）** とする。
   *   理由：公共の場や通話・音声ルーム利用中に不意にゲーム音が鳴る事故を防ぎつつ、ユーザーが明示的に音量ボタンをタップした瞬間に iOS WebKit の厳格な User Activation 制約を 100% 突破して安全に `AudioContext` を開通させるため。
   *   `soundEnabled === false` の間は `AudioContext` を一切生成せず、不要なバッテリー・オーディオセッション消費をゼロに保つ。
   *   ※無音のまま離脱されるのを防ぐ任意 UX として、初回プレイ開始直後の 1 回限定（約 4 秒間・3 回程度）のみ音量ボタン枠を淡く脈動させ、ON 切替で即解除する非侵入案内は有効。
2. **同期ハード初期化（`hardInitAudio()`）**：
   音量 ON ボタン押下時または画面復帰リカバリ時、ユーザー操作の**同期コールバック内**で以下を一気通貫実行する。
   *   既存の古い `AudioContext` があれば `await` せず非同期で `close()`（全持続音ループは即 `stopAllLoops()` で破棄）。ただし `close()` の完了前に新規生成を繰り返すと iOS の Context 数上限に触れる場合があるため、`close()` の Promise は保持し、新規生成に失敗した場合はその完了を待って 1 回だけ再試行すること。
   *   完全に新規の `AudioContext` を生成し、`masterGain` $\to$ `DynamicsCompressorNode`（音割れ防止ソフトリミッター）$\to$ `destination` を再配線。
   *   `audioCtx.resume()` 呼び出しと同時に、**1 サンプルの無音 `AudioBufferSourceNode` を同期再生**して iOS のオーディオセッションを強制アンロックする。
3. **`suspended` / `interrupted` 中の通常発音は完全遮断（復帰時爆音・リーク根絶）**：
   停止中コンテキストへ通常効果音（衝突・合体等）を発音予約するとノードが滞留し復帰瞬間に爆音化する。通常効果音の `getPlayableAudio()` は **`audioCtx.state !== 'running'` なら `resume()` 試行のうえ必ず `null` を返して予約を遮断**する。ON ボタン直後の確認音のみ同期ハード初期化関数内から専用再生する。

### 6.2 音が鳴っている時の画面切替→復帰における「音のハード初期化」＆ 5経路自動復旧
iOS WKWebView では、**音が ON で鳴っている（`soundEnabled === true`）状態のまま**「他アプリへ切替・通知センター／コントロールセンター表示・GRAVITY内別画面（DM／プロフィール等）へ遷移して戻った」際、`AudioContext` が `interrupted` または「`state === 'running'` なのに `currentTime` が進まない無音ゾンビ状態」に陥り、`resume()` だけでは音が戻らない致命的挙動が発生します。これを以下の **画面切替 $\to$ 復帰時ハード初期化シーケンス ＋ 5 経路監視** で自動復旧します（復帰イベント単体では復旧を保証できないため、復帰後の初回操作で再構築を確定させる設計です）。

#### 音が ON の状態での画面切替 $\to$ 復帰時ハード初期化シーケンス（必須実装）
1. **ステップ 1：離脱検知（音が鳴っていた状態の安全な中断）**
   *   `visibilitychange(document.hidden === true)` / `pagehide` / `blur` のいずれかを検知した瞬間に、鳴っている持続音・ループ音を `stopAllLoops()` で即時停止・ノード参照 `null` 解放する。
   *   **`soundEnabled === true` の場合のみ**、`needsAudioRecovery = true` を刻印する（デフォルト OFF のまま離脱・復帰した際に不要な初期化を走らせない）。
2. **ステップ 2：画面復帰検知（`resume()` 過信の禁止）**
   *   `visibilitychange(!document.hidden)` / `pageshow` / `focus` で `audioCtx.resume()` を補助試行するが、iOS WKWebView では復帰イベント自体に User Activation がなく `resume()` が無音のまま成功扱いになるケースが多いため、**この時点では `needsAudioRecovery` を絶対に `false` へ戻さない**。
3. **ステップ 3：復帰後の最初の操作で「音のハード初期化」を強制実行（2 段構えキャプチャ先行）**
   *   復帰後、ユーザーが画面のどこかを操作した最初の瞬間を **`{ capture: true }` リスナー**でゲーム入力処理より先に捕捉し、`soundEnabled === true && needsAudioRecovery` であれば**無条件に `hardInitAudio()`（旧 Context 非同期 `close()` $\to$ 新規 Context 生成・再配線 $\to$ `resume()` ＋無音バッファ同期再生）を実行**する。
   *   **1 段目（`touchstart` / `mousedown` キャプチャ）**：`hardInitAudio()` を実行し、`needsAudioRecovery = false` ＆ `pendingTouchendUnlock = true` を設定（※音量ボタン自身のタップはボタン側トグル処理と二重発火しないよう除外）。
   *   **2 段目（`touchend` / `click` キャプチャ）**：iOS で最も確実に User Activation が通る指離し瞬間に、`pendingTouchendUnlock === true` なら既存 Context を壊さず `resume()` ＋無音バッファでダメ押しアンロックを完了する。

#### 補完監視（経路 4・5 ＆ 300ms グレース期間）
*   **経路 4（`onstatechange` 監視）**：`soundEnabled === true` 稼働中に `interrupted` / `suspended` へ落ちたら即 `needsAudioRecovery = true`。
*   **経路 5（ゾンビ `currentTime` 監視）**：`state === 'running'` でも壁時計 $180\text{ ms}$ 経過で `currentTime` が $0.001\text{ s}$ 未満しか進まなければゾンビ化と判定し `needsAudioRecovery = true`（非ジェスチャー内では再構築せず、次回操作でハード初期化）。
*   **生成直後 `300ms` グレース期間**：`hardInitAudio()` 直後の非同期 `resume()` 待ち中に `needsAudioRecovery = true` を誤再点灯しないよう `300ms` ガードを置き、毎タップ再構築ループ・発射音ブツ切りを根絶する。

### 6.3 聴覚疲労・音割れ・リーク防止 ＆ 動的BGM・重低音・同時音分離の高度設計
*   **多層スロットリング ＆ ペア別クールダウン**：種別最小間隔（$35\text{--}120\text{ ms}$）に加え、物理衝突音は **同一ペア別クールダウン（例：$650\text{ ms}$、`Map` サイズ 200 超で期限切れ自動パージ）** で微振動連打を根絶。
*   **連続密度指数減衰 ＆ 主役優先ダッキング**：連続衝突は `density = density * Math.exp(-dtMs / 450) + 1` で滑らかに減衰し、主役音（合体・撃破等）直後 $160\text{--}320\text{ ms}$ は脇役音および BGM を下げて濁りを消す。
*   **iPhone 内蔵スピーカー帯域最適化（重低音の高音折り返しバグ回避）＆ 指数ランプ安全ガード**：
    *   $2.5\text{--}4\text{ kHz}$ の耳障り域はマスターのピーキングEQ（例：中心 $3\text{ kHz}$ 付近、$-2\sim-4\text{ dB}$、$Q\approx0.7\sim1.0$）で局所的に和らげ、高域全体を落とすマスターローパスは使わず、`exponentialRampToValueAtTime()` の目標値は必ず **`>= 0.0001`** を保証する。
    *   **【注意】重撃音・着地低音への機械的な帯域折り返し禁止**：$150\text{ Hz}$ 未満の音圧低下を補おうとして低音（例：$170\text{ Hz}$）へ一律の折り返し係数（$1.5\times$ 等）を掛けると $255\text{ Hz}$ へ高音化して迫力が失われる。重撃音は折り返さず、**実効低音ボディ（三角波 $132 \to 64\text{ Hz}$ 等）＋倍音アタック（矩形波 $196 \to 84\text{ Hz}$ 等）＋ローパスノイズ**のレイヤー構成で直接設計する。
*   **動的 BGM Lookahead スケジューラの復帰バースト遮断**：`setInterval(40ms)` ＋ 先読み `0.12s` で BGM を予約する場合、BG 復帰やフレーム遅延で `nextNoteTime < ctx.currentTime - 0.15` になった瞬間に過去音符を一斉消化すると爆音バーストになる。必ず **`nextNoteTime = ctx.currentTime + 0.04` へ即時スナップ**して溜め込みを破棄し、1 回のティック上限ステップ数もキャップする。
*   **同一フレーム（`0ms`）主役音衝突の Web Audio クロック遅延分離**：被弾→ゲームオーバー、最終目標達成→ファンファーレ、タイム切れ→再充填など 2 つの主役音が同一フレームで鳴る場合は、`setTimeout` ではなく **`audioCtx.currentTime + delaySec`（例：$0.16\text{--}0.28\text{ s}$）** でハードウェアクロック遅延分離し、`pauseBgm()` のみ即時実行する（タイマー残留ゼロ・不協和濁りゼロ）。
*   **IR 生データキャッシュ ＆ 確実なノード解放 ＆ 15ms フェードミュート**：Convolver リバーブの IR 生データ（`Float32Array`）とホワイトノイズ `AudioBuffer` は再利用キャッシュ。単発音は `osc.onended` で全ノード `disconnect()`、持続音は実ステート同期＋セッション終了時 `stopAllLoops()` 義務化。OFF 切替時は `masterGain` を **15ms で `0.0001` へ線形フェード** してから $25\text{ ms}$ 後に `suspend()` してプチッ音を防ぐ。

---

## 第7章 `[共通]`：iPhone専用WebView制御・画面自動調節・ボタン自前描画・タッチ操作工学・UX＆セキュリティ

### 7.1 iPhone不要機能の完全マスク（`viewport`・WebKit CSS・`<input>`入力例外・誤拡大抑止）

1. **`<head>` 必須 `viewport`**：
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
   ```
2. **iOS WebKit 完全マスク CSS（`<input>` 入力許可例外 ＆ 16px 自動ズーム防止必須）**：
   ```css
   *, *::before, *::after {
     box-sizing: border-box;
     user-select: none;
     -webkit-user-select: none;
     -webkit-touch-callout: none;
     -webkit-tap-highlight-color: transparent;
   }
   input, textarea {
     user-select: text;
     -webkit-user-select: text;
     touch-action: manipulation;
     font-size: 16px; /* 16px未満だとiOS WebKitがフォーカス時に画面全体を自動ズーム */
   }
   html, body {
     margin: 0; padding: 0; width: 100%; height: 100%;
     overflow: hidden; position: fixed;
     overscroll-behavior: none; -webkit-overscroll-behavior: none;
     background-color: #080808;
   }
   #game-canvas {
     display: block; width: 100%; height: 100%; touch-action: none;
   }
   ```
3. **ピンチ拡大・長押しメニュー・300ms ダブルタップ拡大の JS 遮断**：
   `<div role="button">` および `canvas`（`touch-action: none` 管理済み）を除外し、UI ボタン・高速連打との競合を防ぐ。
   ```javascript
   const prevent = (e) => { if (e.cancelable) e.preventDefault(); };
   document.addEventListener('gesturestart', prevent, { passive: false });
   document.addEventListener('gesturechange', prevent, { passive: false });
   document.addEventListener('gestureend', prevent, { passive: false });
   window.addEventListener('contextmenu', prevent, { passive: false });

   let lastTouchEnd = 0;
   document.addEventListener('touchend', (e) => {
     const now = Date.now();
     if (now - lastTouchEnd <= 300 && !(e.target.closest && e.target.closest('button, [role="button"], input, textarea, canvas'))) {
       if (e.cancelable) e.preventDefault();
     }
     lastTouchEnd = now;
   }, { passive: false });
   ```

### 7.2 画面サイズの自動取得・自動調節（2大レイアウト型・DOM実測占有帯連動＆上端固定拡張・`--safe-top` 環境分岐・キーボード保護）
*   **キーボード展開時の Canvas 潰れ防止**：`<input>` / `<textarea>` フォーカス中はソフトウェアキーボードにより `visualViewport.height` が半減するため、Canvas リサイズを即スキップする。非入力時は `visualViewport`（`width, height, offsetTop, offsetLeft`）へコンテナを同期し、キーボード `blur` 時には `window.scrollTo(0, 0)` と `updateLayout()` を実行する。
*   **`--safe-top` の正確な環境分岐**：
    *   GRAVITY アプリ内 WebView（`PlatformDetector.isInAppWebView === true`）：`calc(env(safe-area-inset-top, 0px) + 52px)`
    *   通常ブラウザ：`calc(env(safe-area-inset-top, 0px) + 8px)`
*   **DOM 実測占有帯（`topOccPx` / `botOccPx`）連動 ＆ 操作領域拡張時の上端固定原則**：
    *   上段 HUD と下段操作デッキの間に 3D/2D 盤面を自動フレーミングするゲームでは、`updateLayout()` 内で HUD 下端（`topOccPx`）と下部操作部最上端（`botOccPx`）を `getBoundingClientRect()` 実測し（直前有効値フォールバック付き・デバッグボタン等の仮 UI は計測対象から除外）、カメラや盤面へ連動させることで SE〜Pro Max 全機種で完全非依存の見切れゼロ収容を実現する。
    *   **後から下部操作領域（ジョグ・ボタン等）を拡大調整する際は、上端位置（`botOccPx`）を 1px も動かさず下側・外側の余白へ拡張する**ことで、カメラ視野やゲームバランスへの意図せぬ副作用を 0px に封じ込める。
*   **2 大 Canvas レイアウト型の標準実装**：
    1. **パターンA：フルスクリーン可変ビューポート型**（3D アクション・無限 2D マップ等）
    2. **パターンB：固定アスペクト論理座標型**（物理パズル・縦シューティング等）：iPhone SE〜Pro Max で競技条件を 100% 同一にするため、内部論理サイズ（例：`420×700`）を固定し、CSS は Flexbox ステージへ縦横比維持フィット、内部解像度は `logicalSize * dpr`（`maxDpr = 2`）、描画先頭で `ctx.setTransform(canvas.width / w, 0, 0, canvas.height / h, 0, 0)`、入力は X/Y 独立スケール逆変換を行う。

```javascript
export function updateLayout({
  containerEl = null, canvas, ctx = null, renderer = null, camera = null,
  maxDpr = 2, logicalSize = null, stageEl = null, onAfterResize = null
}) {
  // テキスト入力中（キーボード展開中）はCanvasを潰さない
  const activeTag = document.activeElement ? document.activeElement.tagName : '';
  if (activeTag === 'INPUT' || activeTag === 'TEXTAREA') return;

  const vv = window.visualViewport;
  const vw = Math.floor(vv ? vv.width : window.innerWidth);
  const vh = Math.floor(vv ? vv.height : window.innerHeight);
  const offsetTop = Math.round(vv ? vv.offsetTop : 0);
  const offsetLeft = Math.round(vv ? vv.offsetLeft : 0);
  const dpr = Math.min(window.devicePixelRatio || 1, maxDpr);

  if (containerEl) {
    containerEl.style.width = `${vw}px`;
    containerEl.style.height = `${vh}px`;
    containerEl.style.top = `${offsetTop}px`;
    containerEl.style.left = `${offsetLeft}px`;
  }

  const root = document.documentElement;
  const topAddPx = PlatformDetector.isInAppWebView ? 52 : 8;
  const safeBottom = vh >= 812 ? 28 : 20;
  root.style.setProperty('--safe-top', `calc(env(safe-area-inset-top, 0px) + ${topAddPx}px)`);
  root.style.setProperty('--safe-bottom', `max(${safeBottom}px, env(safe-area-inset-bottom, 0px))`);

  if (renderer && camera) {
    camera.aspect = vw / Math.max(1, vh);
    camera.updateProjectionMatrix();
    renderer.setPixelRatio(dpr);
    renderer.setSize(vw, vh, false);
  } else if (canvas && logicalSize) {
    // パターンB：固定アスペクト論理座標型（描画ループ先頭で setTransform を毎フレーム適用）
    const availW = stageEl ? stageEl.clientWidth : vw;
    const availH = stageEl ? stageEl.clientHeight : vh;
    const scale = Math.max(0.1, Math.min(availW / logicalSize.w, availH / logicalSize.h));
    canvas.style.width = `${Math.floor(logicalSize.w * scale)}px`;
    canvas.style.height = `${Math.floor(logicalSize.h * scale)}px`;
    const pw = Math.round(logicalSize.w * dpr);
    const ph = Math.round(logicalSize.h * dpr);
    if (canvas.width !== pw || canvas.height !== ph) {
      canvas.width = pw;
      canvas.height = ph;
    }
  } else if (canvas) {
    // パターンA：フルスクリーン可変2D型（ctxは初期化済みコンテキストを渡す）
    canvas.style.width = `${vw}px`;
    canvas.style.height = `${vh}px`;
    canvas.width = Math.floor(vw * dpr);
    canvas.height = Math.floor(vh * dpr);
    if (ctx) ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }

  if (typeof onAfterResize === 'function') onAfterResize();
}
```
※ `resize` / `orientationchange` / `visualViewport` を監視し、起動直後の WebView レイアウト確定ズレに備えて次フレームでも `requestAnimationFrame(handleResize)` を 1 回実行する。

### 7.3 UIボタン・アイコンの完全自前描画原則（音量ボタン含め絵文字使用禁止）
1. **【必須規約】音量ボタンをはじめ、UIボタン系に絵文字（🔊, 🔇, 🔄, ⚙️, 💬, ✖️, ▶ 等）を一切使わない**：
   *   OS・フォント世代による絵文字の見た目差異・ベースライン上下ズレ・カラー絵文字による世界観破壊（チープ化）を根絶するため、ボタンアイコンへの Unicode 絵文字使用を全面禁止する。
2. **【必須規約】すべてのUIボタン・アイコン系は自前描画（インラインSVG／CSSシェイプ／Canvas 2D描画）で構築する**：
   *   音量ボタン（ON/OFF）、リスタートボタン、閉じるボタン、メニューボタン、操作アクションボタン（BOOST 等）は、外部画像ファイル（PNG/SVG URL）にも頼らず、**コード内で完結するインライン `<svg viewBox="0 0 24 24">`・純粋 CSS シェイプ・または Canvas 2D パスで自前描画**する。
   *   利点：①外部画像ロードの 404／遅延／キャッシュ不整合がゼロ、②iPhone Retina 2x/3x 画面でも 1px のボケなく極限にシャープ、③`stroke="currentColor"` 等により ON/OFF・押下・無効状態の色・透明度を CSS/JS で 0ms 制御可能。
   ```html
   <!-- 音量ボタン 自前インラインSVG描画テンプレート（絵文字不使用・状態切替） -->
   <div id="btn-sound" role="button" aria-label="Toggle Sound">
     <!-- OFF時（初期表示）：スピーカー＋×印 -->
     <svg id="icon-sound-off" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
       <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
       <line x1="22" y1="9" x2="16" y2="15"></line>
       <line x1="16" y1="9" x2="22" y2="15"></line>
     </svg>
     <!-- ON時：スピーカー＋音波アーク -->
     <svg id="icon-sound-on" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" style="display:none;">
       <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
       <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
       <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
     </svg>
   </div>
   ```
   ※装飾・ボタン形状（円形フレーム、境界線、押下時 `transform: scale(0.92)` フィードバック等）も自前 CSS／Canvas で統一設計する。

### 7.4 オプティカルセンター動的カード配置・DOMフローティング3パスバッチ・iOS WebKit モーダル罠の回避
1. **オプティカルセンター動的縦配置**：開始カード・リザルトカードは固定 `margin-top` を避け、ヘッダー下端・Canvas 実領域中央（75%）＋画面全体中央（25%）・カード実高さから `paddingTop` をセーフクランプ算出（rAF 多重予約デバウンス付き）する。上部 HUD ヘッダー（スコア・音量ボタン）はオーバーレイより手前（例：`z-index: 60`）へ置くと開始・終了画面でも音量操作できて快適。
2. **`backdrop-filter` 禁止**：Canvas 上に `backdrop-filter: blur(...)` を重ねると iOS WebKit の GPU 合成がフリーズするため、純粋な半透明 `rgba(...)` のみを使用する。
3. **ラバーバンド遮断 ＆ モーダル開閉競合防止**：オーバーレイは `touch-action: none; overscroll-behavior: none;` ＋背景 `touchmove` の `preventDefault()`、内部スクロールのみ `touch-action: pan-y; overscroll-behavior: contain;`。閉じアニメーション後の `display: none` には `if (!this.isOpen)` ガードを入れ、カウントダウン・リスタート・リザルト遷移時はメニューを強制クローズする。
4. **DOM フローティング演出（スコア・台詞等）の 3 パスバッチ化 ＆ 確実回収**：
   *   1 フレームに複数の DOM ノードを生成・配置する際、`appendChild` と `offsetWidth` 計測と `style.top/left` 設定を 1 件ずつ混ぜると強制同期リフローが連発する。必ず **Pass 1（一括生成＆`appendChild`）$\to$ Pass 2（一括 `offsetWidth` 計測：リフロー 1 回へ集約）$\to$ Pass 3（実測幅考慮の画面端クランプ・近接スタッキング・一括座標適用）** の 3 パスバッチで処理する。
   *   同時表示上限を超えた古い要素を間引く際は、直接 `removeChild` せず **必ず個別の `cleanup()` 関数経由でフォールバックタイマーも同時解除**する。

### 7.5 高精度タッチ入力工学（幽霊タッチ自己修復・ゴーストマウス遮断・中断安全キャンセル・固定中心ジョグ・先行入力・Rectキャッシュ・安全タップ規格）
1. **単一操作指追跡（`activeTouchId`）＆ 幽霊タッチ ID 自己修復**：
   *   最初の指の `identifier` のみを追跡し、2 本目の指による暴発を遮断する。
   *   iOS WebView では通知・画面端スワイプ等で `touchend` / `touchcancel` が取りこぼされ `activeTouchId` が永久固着する事故が起き得るため、**`touchstart` 先頭で `activeTouchId !== null` でも `e.touches` 内にその ID が存在しなければ即キャンセル解放して新規タッチを受理**する自己修復ガードを全操作系統へ組み込む。
2. **タッチ直後のゴーストマウス遮断**：タッチ＋PC マウス両対応ゲームでは、最終タッチ時刻から **`550ms`** 以内のマウスイベントをゴーストイベントとして遮断する。
3. **操作中断イベントでの「誤発射防止・安全キャンセル」**：ドラッグ・エイム・チャージ中に `touchcancel` / `window.blur` / `visibilitychange(hidden)` が起きた場合、終了処理（`onDragEnd`）ではなく**専用キャンセル処理（`onDragCancel`）**を呼び、絶対に暴発させない。
4. **クールダウン中の先行入力キャッチ（Input Buffering）**：連射クールダウン中の有効領域タッチを予約保持（`hasPendingTouch`）し、明けフレームで押されたままなら自動キャッチ。離脱・キャンセル・ゲームオーバー時は即クリアして遅れ暴発を防ぐ。
5. **`getBoundingClientRect()` キャッシュ**：リサイズ時（またはキャッシュ未初期化時）のみ計測して座標・スケールをキャッシュし、ドラッグ中および通常再タッチ開始時の強制リフローを撲滅する。
6. **`resetInputState()` による状態リセット**：ゲームオーバー・リトライ時に `isDragging` / `activeTouchId` を完全初期化する。
7. **仮想ジョイスティック・アクション向け工夫**：
   *   **独立ゾーン型仮想ジョグの「固定中心＋ステートレス GPU ソフト追従」**：触れた位置を毎回原点にする完全フローティング方式は、指を離して再タッチした瞬間が必ず出力 `0`（初動引っかかり）になり画面端でストロークが詰まる。独立ジョグ領域では **固定中心基準（触れた瞬間 `0ms` で方向反映）＋最大半径超過分のみ GPU `transform` で軽く追従（原点ドリフト 0・`refreshInputRects()` 時は現在の追従シフト量を逆補正）** とすることで、再タッチ応答と急切り返しを両立できる。
   *   画面全域起動型の場合は `document.elementFromPoint` でのボタン実体除外、ボタン脱出スライド移譲（ボタンリスナー内でも移譲後 `touchmove`/`touchend` を処理）、デッドゾーン（約 4〜5px）＋カーブ調整、最低 44px 角（または非重複の透明 Hit Slop）を設ける。
8. **UI ボタンの「8 イベント安全タップバインド規格（`bindSafeTap`）」＆ 状態キャッシュ DOM 更新**：
   *   `<div role="button">` 等には **マウス系 4 イベント＋タッチ系 4 イベント計 8 イベントすべてに `e.stopPropagation()`**、**24px 指ズレ許容**、**350ms 二重発火防止**、**`touchcancel` リセット** を統一実装する。
   *   毎フレームの HUD 書き換えは前回値キャッシュと比較し、変化フレームのみ DOM 更新する。

### 7.6 高回転リトライUX・余韻の間（メインループ `dt` 駆動）・公式「いいね」誘導・スコア短縮・XSS＆絵文字安全処理
*   **ゲームオーバー・クリア時の「余韻の間（Afterglow）」のメインループ `dt` 駆動**：確定瞬間に暗幕で隠さず余韻演出を挟んでリザルト・次面へ遷移する（スコア送信だけは確定瞬間に即実行）。余韻タイマーは `setTimeout` ではなく **メインループの描画 `dt` 減算** で駆動し、ポーズ・デバッグパネル展開・WebGL コンテキストロスト中に勝手に遷移する事故を防ぐ。
*   **直接リトライ**：リザルトから 1 タップで即リスタートできる高回転導線にする（放置救済の自動リスタートは 60 秒セーフティ程度に留め、スクショや休憩を妨げない）。
*   **公式「いいね」誘導アンカー**：製作者タブ等を開いた際、右上公式 `[...]` ボタン直下へ `pointer-events: none` の案内フキダシを表示。
*   **スコア桁溢れ短縮（`formatScore`）**：高桁スコアは `10k` / `1.25M` へ短縮。
*   **XSS 完全防止（`escapeHTML` 義務化）**：外部文字列を `innerHTML` へ展開する全箇所で必ずエスケープするか `textContent` を使う。
    ```javascript
    export function escapeHTML(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
    }
    ```
*   **ユーザー名・チャット内の絵文字安全カット**：ユーザーが入力・設定した文字列を文字数カットする際、`str.slice()` ではなく **`Array.from(String(str)).slice(0, maxLen).join('')`** を使用してサロゲートペア文字化けを防ぐ。
*   **オプティカル・アライメント**：数値は `font-variant-numeric: tabular-nums; font-feature-settings: 'tnum';`、名前は `min-width: 0; flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`、バッジは `flex-shrink: 0;`。

---

# PART 2：マルチプレイ専用アーキテクチャ `[マルチ専用]`

> **適用範囲**：リアルタイムマルチプレイ対戦・協力・ルーム機能を持つゲームにのみ適用されます。**シングルプレイ専用ゲームでは本章パート（第8章〜第10章）は実装不要**です（※シングルでもユーザー情報取得だけ行う場合は 8.1 のみ参照）。

---

## 第8章 `[マルチ専用]`：GRAVITY AgentSDK 完全仕様（認証・ルームAPI・送受信規約）

### 8.1 SDKロード・ユーザー情報取得（2つのID体系 ＆ アバターCORS対応）
Layer 1 の `<head>` 内で公式 SDK を完全絶対URLで同期ロードします。
```html
<script src="https://cdn.gravity.place/fe/sdk/index-1.0.2.min.js"></script>
```
起動直後は JSBridge 初期化前の場合があるため、400ms 間隔で最大 3 回リトライしてユーザー情報を取得します。各試行は必ず `Promise.race` で **1,500ms のタイムアウト**を付け、応答が返らない場合はその試行を失敗として次へ進み、全試行失敗時はゲスト（`local_user`）として起動を継続します（タイムアウトなしで待つと、Bridge が応答しない環境で起動が永久に止まります）。
```javascript
const res = await window.AgentSDK.user.getMyUserInfo();
const uData = res && res.data ? res.data : res;
const resolvedName = uData.name || uData.user_name || uData.nickname || 'あなた';
const portraitUrl = uData.portrait || uData.portait || uData.avatar || ''; // タイポ揺らぎ吸収
const internalUid = String(uData.user_id || uData.uid || 'local_user');
```
*   **2 つの ID 体系の厳格峻別**：プロフィール検索用の「表示用 Gravity ID」は API・遷移に使用不可。通信・`slme://internal` 遷移には**必ず内部 `user_id` のみ**を使用する。
*   **アバター画像描画**：`img.crossOrigin = 'anonymous'` を設定し、`img.complete && img.naturalWidth > 0` 確認＋キャッシュ＋`onerror` フォールバックを実装する。

### 8.2 ルームAPI群と型揺らぎ吸収・6大致命的落とし穴

| API / 項目 | 用途 | 致命的な落とし穴と必須対策 |
| :--- | :--- | :--- |
| `room.create({ max_players, room_permission })` | ルーム作成（`0`:公開 / `1`:プライベート） | 成功判定は `errno === 0` / `'0'` / `code === 0` を優先し、`data.room_id` 存在は補助条件とする（失敗応答に古い `room_id` が混ざっても誤成功にしない）。二重作成ロック（`_isCreatingRoom` ＋ 600ms 解除猶予）必須。 |
| `room.join({ room_id })` | ルーム参加 | `room_id` は `String(roomId)` へ正規化。満員・解散失敗時はエラー通知を出して確実にロビーへ戻す。 |
| `room.exit()` | ルーム退出 | **【罠1：Promiseハング】** 未入室呼び出しで永久フリーズ $\to$ 事前確認＋`Promise.race` で 700ms タイムアウト。<br>**【罠2：DM招待自爆退室】** 既に入室済みのため「現在部屋ID === 目的部屋ID」なら `exit()` スキップ。<br>**【罠3：解散ラグ】** `exit()` 後に約 250ms 待機。 |
| `room.getPublicRoomList()` | 公開ルーム一覧取得 | 配列位置（`res` / `res.data.list` / `res.data` / `res.list`）の揺らぎを吸収。0人・満員・参加中・直前退出キャッシュ（最大 20 件 FIFO Set）を除外し、更新ボタンに 1〜1.5 秒デバウンスを設ける。 |
| `room.getRoomId()` | 現在の入室ルームID取得 | `string` / `number` / `roomId` / `data.room_id` の揺らぎを必ず複合抽出し `String(rawId).trim()` する。 |
| **偽退室 ＆ 同一アカウント検証** | サーバーソケット仕様 | **【罠4：入室直後の偽退室】** 再入室直後に旧ソケットの `aitools_game_exitroom` が遅れて届きゲストが即 AI 化する $\to$ **入室から `2,000ms` 以内の退室イベントを無視**。<br>**【罠5：同一アカウント複数端末検証厳禁】** 内部 `user_id` 単位でソケット管理されるため、同アカウント 2 台ログインで旧端末が切断フリーズする。必ず別アカウントで検証する。 |

### 8.3 メッセージ送受信（`sendMessage` 単一キー・UTF-8 1024B上限・`receiveMessage` 単一登録）
```javascript
// 標準送信形式：ルートキーは "message" のみ（room_id や msg_data を混ぜない）
window.AgentSDK.room.sendMessage({
  message: JSON.stringify(payloadObject)
});
```
1. **UTF-8 1024 バイト物理上限**：安全枠 **1,000B 以下** を UTF-8 バイト長で厳守（超過するとネイティブ側の送信キュー滞留と遅延増大を招く）。
2. **同一フレーム連打の死滅**：通常同期は **100ms 周期（10Hz）の単一パケットへ集約**する。
3. **`receiveMessage` 単一登録（多重登録バグ根絶）**：AgentSDK にリスナー解除 API は存在しないため、ガードフラグ（`_hasRegisteredListener = true`）で**アプリ起動中ただ 1 度だけ登録**する。受信時は `data.data.msg_data` / `data.msg_data` / `data.data.message` / `data.message` をフォールバック抽出し `try-catch` で JSON パースする。

---

## 第9章 `[マルチ専用]`：リアルタイム同期・1KBパケットバジェット・切断復旧

### 9.1 ホスト権威モデル・スロット制・シングル／マルチ共存マトリクス
専用サーバーがないため、**部屋作成者（または昇格者）を権威ノードとする P2P スター型モデル**を採用します。空きスロットは AI が担当し、退室時は固有進捗ステートをリセットして即 AI へ戻します。

| 機能・処理 | ソロモード（共存時） | マルチ（ホスト） | マルチ（ゲスト） |
| :--- | :--- | :--- | :--- |
| **自機物理・操作** | ローカル即時計算 | ローカル即時計算 ＋ 10Hz 送信 | ローカル即時計算 ＋ 10Hz 送信 |
| **他プレイヤー描画** | なし（全員 AI） | 受信座標へ指数 LERP（大乖離時スナップ） | 同左 |
| **AI（Bot）思考** | **実行する** | **実行する** ＋ 10Hz パケットに同封 | **実行しない**（ホスト配信の補間のみ） |
| **アイテム・撃破裁定** | ローカル即時裁定 | **権威として確定** ＋ 配信 | 対人は自己判定、対 NPC は先行ローカル＋ホスト確定 RPC |
| **試合タイマー管理** | ローカル更新 | 権威更新 ＋ 1 秒周期で `tl` 配信 | ローカル更新しつつホスト `tl` へ平滑補正 |
| **リスタート・ルール変更** | 実行可能 | **実行可能**（新シード＋ルール配信） | **非表示／操作ロック**（ホスト通知待機） |

### 9.2 DM招待Auto-Join・開始3連バースト・待機室自律脱出・カウントダウン同期ロック
1. **EntryShield ＆ DM招待 Auto-Join**：起動直後に最前面（`z-index: 9999`）へシールドを展開し認証と `getRoomId()` 照会を実行。部屋 ID があればロビーをバイパスして `joinRoom()`（自爆退室スキップ付）。失敗時はロビーへ戻す。
2. **開始 3 連バースト ＆ レートリミットバイパス**：`START_GAME` / `RESTART_GAME` は **0ms, 60ms, 150ms** の 3 連冗長送信（受信側は冪等ガード）。即時送信には最小送信間隔 **25ms** のガードを設ける（100ms 集約とは別枠の連投防止）。重要通知（`START_GAME`, `RESTART_GAME`, `KILL_ALERT`, `SYS_ALERT`, `ROOM_MEMBERS_SYNC`, `immediate: true`）は 100ms 集約をバイパスして即時送信するが、25ms ガード自体は維持する（3 連バーストの間隔 60ms / 90ms はこのガードを満たす）。ガードでスキップした要素はキューへ `unshift` で差し戻す。
3. **待機室自律脱出**：ゲストが待機室（`gameState === 'waiting'`）で開始合図をロストしても、ホストから対戦中フラグ付き座標パケット（`packet.act === true`）を受信した瞬間に自律開始する。
4. **スタートカウントダウン同期ロック ＆ 強制可視化**：3〜5 秒カウントダウン中は **①入力遮断、②AI 停止、③衝突停止、④タイマー停止、⑤毎フレーム直立姿勢＋`visible = true, scale = 1` の強制実体化**（無敵点滅中のリセット透明固着を防止）を行う。

### 9.3 1KB物理上限を守る「パケット・バジェット制」・タプル圧縮・試合タイマー平滑同期（`tl`）
事後に `JSON.stringify` を繰り返して削らず、**事前容量割り当て（安全枠 1,000B）**で構築します。
1. **フラットタプル配列 ＋ ビットマスク**：キー名を廃し、状態フラグ群を 1 バイト整数ビットマスク化、スキンも数値で同封。
2. **事前バジェット配分**：ヘッダー＋自機（`-90B`）$\to$ ランキング（2 回に 1 回間引き・名前 10 文字クランプ：`-320B`）$\to$ チャット・取得イベント $\to$ 全人間プレイヤー近傍の視界保証 AI（約 `48B/体`）$\to$ 残余でドロップ・生成イベントを投入（余剰は次 tick 繰り越し）。
3. **UTF-8 厳密バイト長フェイルセーフ（サロゲート安全化済）**：
   ```javascript
   export function getUtf8ByteLength(str) {
     let bytes = 0;
     for (let i = 0; i < str.length; i++) {
       const c = str.charCodeAt(i);
       if (c <= 0x7f) bytes += 1;
       else if (c <= 0x7ff) bytes += 2;
       else if (c >= 0xd800 && c <= 0xdbff && i + 1 < str.length) { bytes += 4; i++; }
       else bytes += 3;
     }
     return bytes;
   }
   ```
   構築後の実測が **1,000B を超えた場合**は、1,000B 以下になるまで低優先度要素をキューへ差し戻してから送出する（物理上限 1,024B に対する安全枠は 1,000B で全章統一）。
4. **静止時スマート Delta（10Hz $\to$ 5Hz）**：静止＆キュー空なら 200ms 周期へ抑制し、状態変化・着せ替え・死亡時は `forceImmediateSync()` で即送信。静止中は速度 0 のため受信側の外挿誤差は生じず、移動開始は即時送信で補うため、9.6 の外挿クランプ 250ms と競合しない。
5. **試合タイマー平滑同期（`tl`）**：ホストが 1 秒周期で小数第 1 位丸め `tl` を配信。ゲストは差 `< 0.4s` 無視、`0.4〜2.0s` LERP 補正、`> 2.0s` 即時スナップ。

### 9.4 途中参加（Late Join）時分割スナップショット・保留キュー・トランジット先読み＆カメラ即時スナップ
1. **時分割チャンク配信**：既存配置・消費済み ID を 6〜15 件単位へ分割し、ホスト `_snapshotQueue` から通常 10Hz パケットへ 1 チャンクずつ相乗り復元する。
2. **未生成エリア保留キュー（TTL 付 Map）**：マップ生成前に届いた取得イベント等は破棄せず TTL（10〜60 秒・上限キャップ付）付き `Map` へ保留し、生成直後に一括消化する。
3. **トランジット先読み ＆ カメラ即時スナップ**：移動ギミック搭乗中ホストへの合流時は到着先ステージ（`hostStage + 1`）へ先行スポーン。遠方ワープフレームはカメラ LERP をバイパスして即時スナップし、直後に古いエリアの `cleanupOldData()` を 1 回キックする。

### 9.5 自律ホスト昇格（スロット不変原則＋2段階スプリットブレイン調停＋サレンダーロック）
1. **2 段階ウォッチドッグ**：初期同期前は **8.0 秒**、対戦中は **5.0 秒** ホスト途絶で生存最若番スロットのゲストが `promoteToHost()`。
2. **スロット不変原則 ＆ `isHost` 明示判定**：昇格しても自身のスロット番号・チームカラーは変えず `isHost = true` のみ取得。「`slot === 0` ならホスト」とハードコードしない。
3. **スプリットブレイン 2 段階調停**：同時ホスト主張時は **①スロット番号が小さい方 $\to$ ②同スロット・未確定時は `clientId` 辞書順が小さい方** を優先し、劣位側が即降格。
4. **サレンダーロック（`_isSurrenderLocked`）**：降格直後は送信と AI 思考を停止ロックし、新ホストからの `ROOM_MEMBERS_SYNC` 受信で配席確定した瞬間に解除。
5. **生態系引継ぎ**：新ホストはゲスト時代に受信していた AI 座標・スコア・角度を引き継ぎ、`shiftHistory` で軌跡破綻を防いでシームレス継続。

### 9.6 対人戦・NPC撃破の同期原則・自己エコー排除・外挿クランプ・虚空オートレスキュー
1. **自己エコー排除**：全通知へ `senderId: this.clientId` を付与し、一致パケットを即無視。
2. **対人戦（PvP）クライアント自己判定主義**：他端末の代理処刑による理不尽死・ゾンビ復活を防ぐため、被害者自身の端末判定を正とし `KILL_ALERT` 通知。
3. **ゲストの NPC 撃破**：先行ローカル演出＋ホスト確定 RPC（`AI_KILL`）。二重ドロップ防止（`recentlyKilledPositions`: 半径 300px・TTL 1.8s）とゾンビ復活防止（`recentlyKilledAISlots`: TTL 3.0s）を併用。
4. **リモート補間・外挿クランプ・無通信パージ**：位置追従は指数 LERP（$1 - e^{-15 \Delta t}$）、途絶時の外挿は最大 **`250ms`** クランプ後に減速停止、**`7,000ms`** 無通信で強制非アクティブ化する（ホスト昇格ウォッチドッグ 5.0 秒より後に置き、昇格判定を先に成立させる）。
5. **リモート虚空オートレスキュー**：移動終了パケット欠損でエリア外に放置されたリモート走者を検知し（特殊アクション最大継続タイムアウト＋安全領域外 0.6 秒滞在）、所属エリア平地へ自動救出ワープ。

---

## 第10章 `[マルチ専用]`：マルチプレイ特有のワールド生成・AI・参加者管理・UI干渉対策

### 10.1 決定論的ワールド生成（2 大パターン）＆ 消費ビットマスク FIFO
通信量ゼロで全端末の地形・配置を 100% 一致させる手法です（※シングルでもシード再現したい場合は利用可）。
1. **パターンA：1D ステージ進行型（履歴非依存の完全独立ハッシュ）**：
   途中参加ゲストが一括生成してもホストとズレないよう、`(stageIdx, worldSeed)` のみから純粋ハッシュで算出し、直前重複時は決定論的に `+1` シフトする。
   ```javascript
   export function getDeterministicChoice(stageIdx, seed, salt, candidates, prevChoice = null) {
     const hash = Math.abs(Math.imul(stageIdx ^ 0x4D3A2B1C, (seed + salt) | 1));
     let chosen = candidates[hash % candidates.length];
     if (prevChoice !== null && chosen === prevChoice && candidates.length > 1) {
       chosen = candidates[(hash + 1) % candidates.length];
     }
     return chosen;
   }
   ```
2. **パターンB：2D 無限チャンク型（厳密 32bit `Math.imul` LCG ＋ 消費ビットマスク FIFO）**：
   ```javascript
   export function createChunkPRNG(baseSeed, gx, gy) {
     let s = (baseSeed ^ Math.imul(gx, 73856093) ^ Math.imul(gy, 19349663)) >>> 0;
     if (s === 0) s = 12345678;
     return function () {
       s = (Math.imul(s, 1664525) + 1013904223) >>> 0;
       return s / 4294967296;
     };
   }
   ```
   アンロード後もチャンク整数キーごとに **32bit 消費ビットマスク**（FIFO 上限 4,096 件）を保持し、再生成時はスキップ時も乱数消費回数を一致させて座標ズレを防ぐ。

### 10.2 大規模NPC/AIの軽量制御
*   **タイムスライス思考分散**：大量 AI は 4 フレーム分割バッチで思考分散し、物理移動のみ毎フレーム実行。
*   **全人間プレイヤー視界外リサイクル**：AI のリスポーン・ワープ・仮想成長はホストだけでなく**全生存人間プレイヤー（ホスト＋全ゲスト）の視界外**を条件とし、ゲスト眼前での突然出現を防ぐ。

### 10.3 参加者履歴の仮キー・実ID自動マージ・リザルト保護・死亡前フラッシュ・カスタム維持
*   **仮キー $\to$ 実 ID 自動マージ**：先行表示仮キー（`host_slot_0` 等）へ後から真の `user_id` が届いた際は同一名の仮キーを自動統合し、参加者一覧での重複増殖を防ぐ。
*   **リザルト画面強制消去の遮断**：`gameState === 'gameover'` 中の遅延 `START_GAME` 等で勝手に再開されないよう、明示フラグ（`isExplicitRetry = true`）を要求する。
*   **死亡前即時フラッシュ ＆ 二重撃破ガード**：自機死亡時はリザルト表示前に `isDead = true` 確定＋`forceImmediateSync()` を発火。多重撃破は `_hasBeenKilled` フラグで遮断。
*   **リトライ時カスタム維持**：リスポーン時に選択済みスキン（色・顔・名前等）を UI ストアから再適用する。

### 10.4 右辺「ルーム招待 ⇧」デッドゾーン回避・チャットキーボード復帰・弾幕通知一元化
*   **右辺下部「ルーム招待 ⇧」デッドゾーン回避**：ルーム入室後、画面右端の **`bottom: 110px〜160px` 帯** へ幅約 115px のネイティブタブが常時重畳される。右下ボタンは下端 70px 以内または `bottom: calc(var(--safe-bottom) + 185px)` 以上へ配置し、ボトムシート下部は **最低 `76px〜96px` の固定スペーサー** でチャット入力欄・決定ボタンを持ち上げる。
*   **弾幕チャット・システム通知の一元化**：画面上部 16%〜37% の高空セーフ帯（`pointer-events: none`）に流し、`animationend`＋フォールバックタイマーの二重回収、および `sender:text` キーの **800ms 重複排除フィルター** を 1 箇所に集約する。

---

# PART 3：実機防御リファレンス ＆ 運用テンプレート

---

## 第11章：実機障害パターン ＆ 防御アーキテクチャ早見表（共通 / マルチ識別付き）

| 適用区分 | 実機障害パターン | 根本原因 | 必須の防御メカニズム |
| :---: | :--- | :--- | :--- |
| **`[共通]`** | **404・ロード不能・シングルトン分裂** | 相対 `import`、サブフォルダズレ、ESModule `?v=` 部分更新 | 物理フラット配置 ＋ `<base href="https://.../">` ＋ 完全絶対URL ＋ **全モジュール `?v=` 統一** |
| **`[共通]`** | **120Hz ProMotion で倍速・発熱・電池消耗** | 可変 `dt` 物理積分、`frameCount` 依存演出、毎 `rAF` 120回描画 | 60Hz 基準固定タイムステップ ＋ `performance.now()` 秒ベース演出 ＋ **描画 60fps 上限アキュムレータ（`12.0ms` 閾値）** |
| **`[共通]`** | **アプリ往復で空中強制着地・無敵即消滅・盤面リセット** | `Date.now()` 進行、WebGL 復帰時の論理配列破棄 | 仮想時計 `simTimeMs`（または壁時計ギャップ選別シフト）＋ **WebGL 復帰時の論理状態非破壊再構築＆旧 `PMREM` 破棄** |
| **`[共通]`** | **ステージ遷移時の空中残留ゴミ（シミ）・プール目減り** | 状態側が論理配列を先に空にし描画側クリアが空振り | Free List プールへ**全確保済み配列（`allPoolMeshes`）**を併設し、全クリア時は全件走査で強制非表示＆全件再構築 |
| **`[共通]`** | **通知・切替時の誤発射・ジョグ再操作引っかかり・操作固着** | `touchcancel` で終了処理実行、完全フローティング原点、`touchend` 欠落による幽霊タッチ ID | 中断は専用 `onDragCancel` へ委譲 ＋ **固定中心＋ステートレス GPU ソフト追従** ＋ **`touchstart` 幽霊タッチ ID 自己修復** ＋ `550ms` ゴーストマウス遮断 ＋ `resetInputState()` |
| **`[共通]`** | **音ONでの画面切替復帰後無音・復帰時爆音・低音高音化・0ms音濁り** | 復帰時 `resume()` 任せ、BGM 過去音符一斉消化、低音折り返し、同一フレーム主役音重複 | **音デフォルトOFF必須** ＋ 離脱時 `stopAllLoops()` ＆ 復帰後初回操作ハード初期化 ＋ **BGM 復帰スナップ** ＋ 重低音直接設計 ＋ **`ctx.currentTime + delaySec` クロック遅延分離** ＋ `300ms` グレース ＋ 15ms フェードミュート |
| **`[共通]`** | **音量・UIボタンの崩れ・OS差異・世界観破綻** | 絵文字（🔊/🔇等）の流用や外部画像アイコンのロード失敗・解像度ボケ | **音量ボタン・全UIボタンで絵文字使用全面禁止** ＋ **インラインSVG／CSS／Canvas 2Dによる完全自前描画** |
| **`[共通]`** | **物理クラッシュ・微振動ブレ・攻撃貫通・多段即死** | 衝突イベント中の直接削除、判定タイマー即 0、共有判定バッファ未無効化、持続判定多重ヒット | 排他ロック＋`afterUpdate` 一括破棄生成 ＋ 判定タイマー高速減衰 ＋ **弾かれ時 `hitBox.active = false` 即時適用** ＋ **`attackSeq` 1 攻撃 1 ヒット保証** |
| **`[共通]`** | **3D 背景の色ムラ・影泳ぎ・端消失・GPUフリーズ・リフロー連発** | 背景 PBR 反射、追従シャドウ未丸め、`InstancedMesh` カリング、`backdrop-filter` / `shadowBlur`、DOM 交互計測 | **背景 `MeshBasicMaterial({ fog: false })`** ＋ **シャドウ 1 テクセルスナップ** ＋ **`frustumCulled = false`** ＋ 純半透明 `rgba` ＋ **DOM 3 パスバッチ計測** ＋ Rect キャッシュ ＋ リザルト静止省電力 |
| **`[共通]`** | **旧セッション誤発火・開始前崩壊・デバッグ時ランキング汚染・ストレージ例外** | タイマー未解除、`setTimeout` 余韻、`ENABLE_DEBUG_TOOLS` 時送信、裸の `localStorage` | `clearTimeout` / 世代管理 ＋ **余韻タイマーのメインループ `dt` 駆動** ＋ **`ENABLE_DEBUG_TOOLS` 時スコア送信遮断** ＋ `isWaitingStart` 進行停止 ＋ `SafeStorage` |
| **`[共通]`** | **プロフィール遷移時の 404 黒画面クラッシュ** | 表示用 ID 誤用、`location.href` 遷移、`<button>`＋`preventDefault()` | 真の内部 `user_id` ＋ シングルトン非表示 `iframe` キック ＋ `<div role="button">`＋`stopPropagation()` のみ（800ms デバウンス） |
| **`[マルチ専用]`** | **チャット入力不能・キーボード時 Canvas 崩壊** | `* { -webkit-user-select: none }`、16px 未満ズーム、入力中リサイズ | `input, textarea` のみ `user-select: text; font-size: 16px;` ＋ 入力中 `updateLayout()` スキップ ＋ `blur` 時 `scrollTo(0,0)` |
| **`[マルチ専用]`** | **入室直後のゲスト即 AI 化・自爆退室** | 旧ソケット偽退室、DM招待時の無条件 `exit()`、数値型 `room_id` | 入室後 `2,000ms` 退室無視グレース ＋ 型揺らぎ吸収 ＋ 目的 ID 一致時 `exit()` スキップ ＋ 700ms タイムアウト |
| **`[マルチ専用]`** | **1KB 超過ラグ・NPC 点滅・ゾンビアイテム** | 1024B 超過（送信キュー滞留）、事後削除、パージ漏れ | 100ms 単一パケット＋タプル＋事前バジェット制（UTF-8 計測）＋ 一元パージ ＋ TTL 付保留キュー |
| **`[マルチ専用]`** | **ホスト離脱スプリットブレイン・虚空放置** | 複数ゲスト同時昇格、移動中合流、終了パケット欠損 | スロット不変＋2 段階調停＋サレンダーロック ＋ トランジット先読み＆カメラ即スナップ ＋ 虚空オートレスキュー |

---

## 第12章：着工前・リリース前 絶対厳守チェックリスト ＆ AI向けスタートプロンプト

### 12.1 共通チェックリスト（シングル・マルチ全ゲーム必須） `[共通]`

| カテゴリ | チェック項目 | 確認 |
| :--- | :--- | :---: |
| **AI 進行・出力規約** | 無断でコード生成せず許可を取ったか？添付最新コードに対し**提案内容以外の修正は一切していないか**？架空統計を創作せず決定論的検証を行ったか？ヘッダーに `@version` / `@changes` があり、HTML/JS 形式で**全コード（省略なし）**・保存可能形式かつフェーズ完了＆次フェーズファイル名を報告したか？ | [ ] |
| **配信・パス・構成** | 開発者側本体 `<iframe>` 不使用、物理フラット配置（サブフォルダなし）、`<base href="https://.../">`、完全絶対URL、先頭 `/` ゼロ、**全モジュール `?v=` 統一**、配列インプレース更新、一元パージ、タイマー解放、`isWaitingStart` 進行停止、`SafeStorage` か？ | [ ] |
| **iPhone制御・画面** | `viewport`（`user-scalable=no, viewport-fit=cover`）、WebKit マスク CSS（`input` のみ `user-select: text; font-size: 16px`）、`gesture*` ＆ 300ms ダブルタップ抑止（`button, [role="button"], input, textarea, canvas` 除外）があるか？ | [ ] |
| **自動調節・余白** | `updateLayout()` が 2D/3D・固定アスペクト比・DPR 上限（最大 2x）・DOM 実測占有帯（仮デバッグ UI 除外）を整合処理し、`--safe-top` が `isInAppWebView` で正しく分岐（`52px` vs `8px`）し、キーボード入力中は Canvas リサイズをスキップしているか？操作域拡張時は上端を固定しているか？ | [ ] |
| **ボタン自前描画** | **音量ボタンを含む全UIボタンで絵文字を一切使わず**、インラインSVG／CSS／Canvas 2D で完全自前描画しているか？ | [ ] |
| **ループ・時間・物理・3D** | `rAF` 単一保証、60Hz 基準固定タイムステップ、120Hz 描画上限（`12.0ms`）、`frameCount` 依存演出なし、バックグラウンド壁時計シフト（または仮想時計）、衝突予約 $\to$ `afterUpdate` 実行、判定タイマー高速減衰、**共有判定バッファ即時無効化＆`attackSeq` 1 攻撃 1 ヒット**、**プール全確保配列基準クリア**、WebGL 復帰非破壊再構築（3D 時：`InstancedMesh` `frustumCulled = false`・テクセルスナップ影・背景フラット化）があるか？ | [ ] |
| **入力・UI・安全** | `activeTouchId` 単一追跡＋**幽霊タッチ ID 自己修復**＋**`550ms` ゴーストマウス遮断**、中断時安全キャンセル、固定中心ソフト追従ジョグ、先行入力キャッチ、`getBoundingClientRect()` キャッシュ、`resetInputState()`、8 イベント安全タップ、**DOM フローティング 3 パスバッチ＆`cleanup()` 回収**、Canvas 上 `backdrop-filter`＆`shadowBlur` 禁止、**余韻タイマーのメインループ `dt` 駆動**、状態遷移時メニュー閉じ、`escapeHTML`、`Array.from`、デバッグ 3 層遮断を守っているか？ | [ ] |
| **スコア・音響・遷移** | `postMessage` スコアは非負整数・確定瞬間 1 回・対象モード限定・**`ENABLE_DEBUG_TOOLS` 時は自動遮断（本番時は `false` 確認済み）**・遅延稼ぎ封鎖済みか？**音はデフォルトOFF必須**で、音が鳴っている時の画面切替→復帰時に `stopAllLoops()` ＆復帰後初回操作での強制ハード初期化、`state !== 'running'` 発音遮断、5 経路自動復旧（300ms グレース付）、**BGM 復帰バーストスナップ**、**クロック遅延分離**、15ms フェードミュートがあるか？ネイティブ遷移時は真の内部 `user_id` ＋ `<div role="button">` ＋非表示 `iframe` キックか？ | [ ] |

### 12.2 マルチプレイ追加チェックリスト（マルチプレイ開発時のみ必須） `[マルチ専用]`

| カテゴリ | チェック項目 | 確認 |
| :--- | :--- | :---: |
| **AgentSDK 通信** | `sendMessage` 単一キー `{ message }`・UTF-8 1024B 未満バジェット制（100ms 集約）、`receiveMessage` 単一登録、`senderId` 自己エコー除外、`getRoomId()` / `getPublicRoomList()` 型揺らぎ吸収があるか？ | [ ] |
| **入退室・同期・復旧** | 自爆退室スキップ＆700ms タイムアウト、**入室後 2,000ms 偽退室ガード**、開始 3 連バースト、待機室自律脱出、カウントダウン同期ロック＆強制可視化、試合タイマー平滑同期 `tl`、スロット不変＋2 段階調停＋サレンダーロック、250ms 外挿クランプ、7 秒無通信パージ（昇格判定 5.0 秒より後）、虚空オートレスキューがあるか？ | [ ] |
| **ワールド・AI・UI・検証** | 決定論的ワールド生成（1D 独立ハッシュ / 2D `Math.imul` LCG）、全人間視界外 AI リサイクル、仮キー実 ID 自動マージ、右辺「ルーム招待 ⇧」帯回避（下部 76〜96px スペーサー）、**同一アカウント複数端末検証禁止**を守っているか？ | [ ] |

### 12.3 他のAIに新規ゲーム・アプリを設計させる際のスタートプロンプト

新規プロジェクトを他の AI と立ち上げる際、本マスター設計書（`v5.2.1`）を添付した上で以下を貼り付けてください。

```text
あなたはGRAVITY iPhoneアプリ（iOS WebKit In-App WebView専用）向けのWebアプリ／ゲームを開発するリードアーキテクトです。
添付の『GRAVITY Webゲーム ＆ AIアプリ開発 汎用マスター設計書（v5.2.1）』の第0章（開発AI 絶対厳守ワークフロー＆コード生成規約・決定論的検証の誠実性）および該当パートの全規約を100%厳守し、以下の新規アプリの設計を行ってください。

【作りたいアプリ／ゲームの概要】
- プレイ形式：シングルプレイ専用 / マルチプレイ対応（※不要な方を削除）
- 描画方式：2D Canvas（固定アスペクト型 / フルスクリーン型） / 3D WebGL（Three.js）
- ジャンル・ルール・操作方法・プレイ時間・特徴：
（ここに詳細を記入）

【出力してほしい設計内容】
1. 物理フラット配置（サブフォルダ禁止）・論理4層構成のファイル分割表 ＆ 実装フェーズ計画（1フェーズ＝1ファイル、依存下位→上位順、循環参照ゼロ、完全絶対URL＆?v=統一、配列インプレース更新、一元パージ、タイマー解放、デバッグ3層遮断＆デバッグ時スコア送信遮断）
2. iPhone専用WebView完全マスク・自動画面調節（--safe-top 環境分岐、DPR最大2x、DOM実測占有帯連動、キーボード時Canvas保護、オプティカルセンター動的カード配置）設計
3. UIボタン・アイコンの完全自前描画設計（音量ボタン含む全UIボタンで絵文字使用禁止、インラインSVG／CSS／Canvas 2Dでの自前描画）
4. ゲームループ・物理・描画最適化設計（rAF単一、60Hz基準固定タイムステップ、120Hz描画上限12.0ms、壁時計シフトまたは仮想時計、衝突予約→afterUpdate実行、判定タイマー高速減衰、共有判定バッファ即時無効化＆1攻撃1ヒット保証、プール全確保配列基準クリア、3D時はInstancedMesh/テクセルスナップ影/背景フラット化/WebGL非破壊復帰）
5. タッチ操作・UI・UX設計（activeTouchId単一追跡＋幽霊タッチ自己修復＋550msゴーストマウス遮断、中断時安全キャンセル、固定中心ソフト追従ジョグ、先行入力キャッチ、Rectキャッシュ、resetInputState、8イベント安全タップ、DOMフローティング3パスバッチ＆cleanup回収、メインループdt駆動の余韻の間、backdrop-filter/shadowBlur禁止、XSS＆絵文字安全処理）
6. Web Audio API動的音響設計（音はデフォルトOFF必須、音が鳴っている時の画面切替→復帰時の強制ハード初期化シーケンス、state !== 'running' 発音遮断、5経路自動復旧＆300msグレース、BGM復帰バーストスナップ、同時主役音のクロック遅延分離、ペア別クールダウン＆ダッキング、iPhoneスピーカー最適化［重低音直接設計］、15msフェードミュート）
7. （必要時）GRAVITY公式スコア送信（確定瞬間1回限定・デバッグ時自動遮断・遅延稼ぎ封鎖）および slme://internal 非表示iframe遷移設計
8. （マルチプレイ時のみ：PART 2適用）AgentSDK 6大落とし穴対策・ホスト権威・入室後2000ms偽退室ガード・開始3連バースト・カウントダウンロック・1KBパケットバジェット制タプル通信・試合タイマー平滑同期・Late Join・スロット不変2段階調停・虚空レスキュー・決定論的ワールド生成・右辺「ルーム招待」帯回避の設計

※第0章に従い、まずは設計書とフェーズ計画のみを作成し、私から明確なコード生成許可が出るまで実装コードは一切出力しないでください。
```

---

## 改訂履歴 ＆ 技術知見の蓄積ルール

### 技術知見の蓄積ルール
1. **抽象化の原則**：個別タイトル固有の仕様ではなく、他ゲームへ転用できる汎用概念として記載する。
2. **原因と対策の対（ペア）記載**：「なぜ起きるか」と「どう防ぐか（実装パターン・数値基準）」をセットで記録する。
3. **単一情報源（SSOT）**：仕様の詳述は主担当章に 1 度だけ行う。第11章の早見表と第12章のチェックリストは要約としての再掲を許可するが、数値・条件は主担当章の値を正とし、改訂時は全出現箇所を機械検索で一致確認してから確定する。

| バージョン | 主な改訂内容 |
| :--- | :--- |
| **v1.0.0〜v3.0.0** | Minimal Loader、AgentSDK制約、`slme://internal` 404回避、物理フラット配置＆論理4層、1KBバジェット制タプル通信、自律ホスト昇格＆2段階調停、32bit負座標空間ハッシュ＆CCD、iPhone専用WebViewマスク＆自動レイアウトを確立 |
| **v4.0.0〜v4.1.0** | 重大矛盾 5 件を是正（停止中発音遮断、`--safe-top` 分岐、固定タイムステップ＆時間ベース演出、`<iframe>` と `postMessage` の整理、`[role="button"]` 除外）。ESModule キャッシュ統一・壁時計シフト・イベントキュー分離・中断安全キャンセル・先行入力・Rectキャッシュ・8イベント安全タップ・Canvas 2D/Web Audio 実戦最適化および第0章（AI開発規約）を統合 |
| **v5.0.0** | 全章を「第0章」「PART 1（全ゲーム共通基盤）」「PART 2（マルチプレイ専用）」「PART 3（防御早見表・分離チェックリスト・スタートプロンプト）」へ完全再編。AI クイックナビゲーション＆絶対禁止トップ10を新設し、`SafeStorage`・`isWaitingStart` 進行停止・非同期タイマー解放等を補強 |
| **v5.1.0** | **【音響・UI描画規約の厳格化と追記】** ①音はデフォルト OFF（`soundEnabled = false`）を必須規約化（OFF中は `AudioContext` 未生成維持）、②音が鳴っている状態での画面切替→復帰時の強制ハード初期化シーケンスを第6章 6.2 へ明文化、③第7章 7.3「UIボタン・アイコンの完全自前描画原則（絵文字全面禁止・インラインSVG/CSS/Canvas 2D自前描画）」を新設 |
| **v5.2.1** | **【整合性是正】** 目次アンカーリンク（第1〜10章）修正、4.3 壁時計シフトの `lastWallTimeMs` 初期化バグ是正、8.1 `getMyUserInfo` へ 1,500ms タイムアウト＋ゲスト進行を明記、送信バイト安全枠 1,000B へ全章統一、9.2 の 25ms 最小送信間隔を定義、無通信パージを 7,000ms へ変更し昇格判定との競合回避、6.3 のマスターローパスをピーキングEQへ是正、根拠不明数値・絶対表現の適正化、環境判定の再判定手順明記 |
| **v5.2.0** | **【実機開発・動画解析の汎用知見を厳選統合（ジャンル固有要素は除外）】** ①第0章 0.1 へ AI の決定論的検証（架空統計創作禁止）を追記、②第2章 2.2 / 第3章 3.4 へデバッグ有効時の公式スコア送信自動遮断＆遅延稼ぎ封鎖を追記、③第4章 4.1 / 4.4 へ WebGL 非破壊再構築・共有判定バッファ即時無効化・`attackSeq` 1 攻撃 1 ヒット保証を追記、④第5章 5.1〜5.3 へ全確保配列基準プールクリア・120Hz 描画上限アキュムレータ（`12.0ms`）・3D 実践 4 原則（`frustumCulled = false`・テクセルスナップ影・背景フラット化）を統合、⑤第6章 6.3 の重低音折り返し高音化バグを是正し BGM 復帰バースト遮断＆クロック遅延分離を追記、⑥第7章 7.2〜7.6 へ DOM 実測占有帯連動＆上端固定拡張・DOM フローティング 3 パスバッチ＆`cleanup()` 回収・固定中心ソフト追従ジョグ・幽霊タッチ ID 自己修復・`550ms` ゴーストマウス遮断・余韻タイマーのメインループ `dt` 駆動を統合し、第11章・第12章へ一貫反映 |