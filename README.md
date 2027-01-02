# Awesome Shiki（式）

[Shiki（式）](https://github.com/ks250206/shiki-lang) は、科学技術計算と形式検証のための静的型付きプログラミング言語です。

[ブラウザで試す](https://ks250206.github.io/shiki-lang/playground/) · [日本語ガイド](https://ks250206.github.io/shiki-lang/) · [標準ライブラリ](https://ks250206.github.io/shiki-lang/reference/std/) · [CLI を入手する](https://github.com/ks250206/shiki-lang/releases)

[Web アプリ開発の早見表](#web-アプリ開発の早見表) · [用途別の標準ライブラリ](#用途別の標準ライブラリ) · [shiki-ext のパッケージ](#shiki-ext-のパッケージ) · [ライブラリ](#ライブラリ)

## 言語本体とサンプル

- [shiki-lang](https://github.com/ks250206/shiki-lang) — コンパイラ、標準ライブラリ、CLI。単位付きの計算や契約の証明をサポートし、ネイティブ、WebAssembly、JavaScript などにコンパイルできます。
- [shiki-examples](https://github.com/ks250206/shiki-examples) — 題材ごとに独立したサンプル集。[充放電データの解析](https://github.com/ks250206/shiki-examples/tree/main/battery-report)、[HTTP API](https://github.com/ks250206/shiki-examples/tree/main/task-api)、[二分探索と挿入ソートの証明](https://github.com/ks250206/shiki-examples/tree/main/verified-search) から読み始められます。

## Web アプリ開発の早見表

[会議室予約アプリ「Hare Rooms」](https://github.com/ks250206/shiki-examples/tree/main/room-booking) は、Shiki で画面と HTTP API を作り、SQLite に予約を保存するサンプルです。Docker Compose で起動し、利用者の申請から管理者の承認までを試せます。計測データの送信、お知らせの Webhook とメールでの送信、写真の登録は、[起動時の指定](https://github.com/ks250206/shiki-examples/tree/main/room-booking#readme)で有効になります。

| やりたいこと | 使うもの | 会議室予約アプリの実装 |
| --- | --- | --- |
| 画面を更新し、フォームやダイアログを表示する | [miyabi](https://github.com/ks250206/miyabi)、[iroha](https://github.com/ks250206/iroha) | [予約一覧と入力画面](https://github.com/ks250206/shiki-examples/blob/main/room-booking/ui/src/lib.shiki) |
| フォームや JSON の入力を検証する | [kensa](https://github.com/ks250206/kensa) | [予約の入力規則](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/contract.shiki) |
| API を定義し、OpenAPI と SDK を生成する | [keiyaku](https://github.com/ks250206/keiyaku) | [予約 API の定義](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/contract.shiki) |
| リクエストを振り分け、操作権限を確認する | [michi](https://github.com/ks250206/michi)、[sekisho](https://github.com/ks250206/sekisho) | [ルーティングと権限判定](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/main.shiki) |
| SQLite にデータを保存する | [shazo](https://github.com/ks250206/shazo) | [予約の取得と更新](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/reservations.shiki) |
| 応答時間を集計し、遅い処理を調べる | [observe](https://ks250206.github.io/shiki-ext/guide/observe/)、[observe_michi](https://github.com/ks250206/shiki-ext/tree/main/observe_michi) | [リクエストと DB 処理の計測](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/telemetry.shiki) |
| 時間のかかる処理を後で実行する | [tehai](https://github.com/ks250206/tehai) | [使われなくなった写真の片付け](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/photos.shiki) |
| アプリ内通知、メール、Webhook でお知らせを送る | [hikyaku](https://github.com/ks250206/hikyaku) | [承認・却下のお知らせ](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/notices.shiki) |
| 画像や添付ファイルを S3 互換ストレージに保存する | [kura](https://github.com/ks250206/kura) | [会議室の写真の登録](https://github.com/ks250206/shiki-examples/blob/main/room-booking/api/src/photos.shiki) |
| ブラウザで一連の操作をテストする | [keiko](https://github.com/ks250206/keiko) | [予約申請と再読み込み](https://github.com/ks250206/shiki-examples/blob/main/room-booking/e2e/src/lib.shiki) |

### 動作確認済みのバージョン

次の組み合わせで、会議室予約アプリの API、画面、ブラウザテストが動くことを Shiki v0.15.2（Linux x86_64）で確認しています。

| ライブラリ | バージョン | コミット |
| --- | --- | --- |
| michi | [v0.2.0](https://github.com/ks250206/michi/tree/v0.2.0) | [`3e149bb`](https://github.com/ks250206/michi/commit/3e149bba2aa55578ae33d97cef734dc9c9ba1537) |
| kensa | [v0.1.0](https://github.com/ks250206/kensa/tree/v0.1.0) | [`88fca21`](https://github.com/ks250206/kensa/commit/88fca21072e3f5e7cae73b3e76b84921fc6dabcd) |
| shazo | [v0.2.0](https://github.com/ks250206/shazo/tree/v0.2.0) | [`36f38d8`](https://github.com/ks250206/shazo/commit/36f38d85d0b0634cd8fa2b896e724dce74cdd762) |
| sekisho | [v0.2.0](https://github.com/ks250206/sekisho/tree/v0.2.0) | [`1ce5602`](https://github.com/ks250206/sekisho/commit/1ce56025725f35a676218baac9a9ef6c5d631786) |
| keiyaku | [v0.1.0](https://github.com/ks250206/keiyaku/tree/v0.1.0) | [`c6cb6f6`](https://github.com/ks250206/keiyaku/commit/c6cb6f657767ce37810b421d979604c74ff23aee) |
| miyabi | [v0.1.0](https://github.com/ks250206/miyabi/tree/v0.1.0) | [`05cdf54`](https://github.com/ks250206/miyabi/commit/05cdf5483d7b373087dc04a4ba213b88171440c4) |
| iroha | [v0.1.0](https://github.com/ks250206/iroha/tree/v0.1.0) | [`cd321ba`](https://github.com/ks250206/iroha/commit/cd321ba98fd81093f3166b872f351bbdbb956355) |
| keiko | [v0.1.0](https://github.com/ks250206/keiko/tree/v0.1.0) | [`f5c9b9f`](https://github.com/ks250206/keiko/commit/f5c9b9f5e1c74167be0a05c39f5c88bf5300e6a3) |
| tehai | [v0.1.0](https://github.com/ks250206/tehai/tree/v0.1.0) | [`ab002e5`](https://github.com/ks250206/tehai/commit/ab002e5539641066f3dbfe5806f7714a58c070f4) |
| hikyaku | [v0.1.0](https://github.com/ks250206/hikyaku/tree/v0.1.0) | [`03566e0`](https://github.com/ks250206/hikyaku/commit/03566e09b7b4ff44fb8bae261006d466ab3d15e3) |
| kura | [v0.1.0](https://github.com/ks250206/kura/tree/v0.1.0) | [`e0c12d8`](https://github.com/ks250206/kura/commit/e0c12d864525cc9b82527a42cf9cacf43c049a2a) |
| observe・observe_michi | タグなし | [`8ea4492`](https://github.com/ks250206/shiki-ext/commit/8ea44925e4ab95fea73411e8a1f31b406c1140dd) |

sekisho と observe_michi は michi、keiyaku は kensa、iroha は miyabi、hikyaku は tehai に依存します。アプリからも直接使う場合は、`shiki.toml` の `rev` に表と同じコミットを指定してください。リビジョンが異なると依存を解決できません。

## 用途別の標準ライブラリ

標準モジュールは `import std.http` のように読み込みます。各リンクから API と使用例を確認できます。[標準ライブラリ全体を検索する](https://ks250206.github.io/shiki-lang/reference/std/)

| 用途 | 主なモジュール | できること |
| --- | --- | --- |
| HTTP 通信 | [`std.http`](https://ks250206.github.io/shiki-lang/reference/std/http/)、[`std.web`](https://ks250206.github.io/shiki-lang/reference/std/web/)、[`std.webformat`](https://ks250206.github.io/shiki-lang/reference/std/webformat/) | リクエストと応答を組み立て、サーバーやクライアントで送受信する。ファイルを含むフォームも解析できる |
| HTML とキャッシュ | [`std.html`](https://ks250206.github.io/shiki-lang/reference/std/html/)、[`std.template`](https://ks250206.github.io/shiki-lang/reference/std/template/)、[`std.cache`](https://ks250206.github.io/shiki-lang/reference/std/cache/) | HTML を生成し、ETag や有効期限を扱う |
| ログイン状態の管理 | [`std.session`](https://ks250206.github.io/shiki-lang/reference/std/session/)、[`std.jwt`](https://ks250206.github.io/shiki-lang/reference/std/jwt/) | 署名付き Cookie や JWT を発行・検証する |
| データ変換と検証 | [`std.serde`](https://ks250206.github.io/shiki-lang/reference/std/serde/)、[`std.schema`](https://ks250206.github.io/shiki-lang/reference/std/schema/)、[`std.csv`](https://ks250206.github.io/shiki-lang/reference/std/csv/) | データを変換し、JSON Schema で検証する。CSV を読み書きする |
| データベース | [`std.db`](https://ks250206.github.io/shiki-lang/reference/std/db/)、[`std.sql`](https://ks250206.github.io/shiki-lang/reference/std/sql/) | SQLite と PostgreSQL のエラーを分類する。SQLite では型付きクエリも使える |
| ファイルと画像 | [`std.fs`](https://ks250206.github.io/shiki-lang/reference/std/fs/)、[`std.path`](https://ks250206.github.io/shiki-lang/reference/std/path/)、[`std.image`](https://ks250206.github.io/shiki-lang/reference/std/image/) | パスを組み立て、ローカルファイルを読み書きし、画像の画素を扱う |
| メールと Webhook | [`std.email`](https://ks250206.github.io/shiki-lang/reference/std/email/)、[`std.web`](https://ks250206.github.io/shiki-lang/reference/std/web/) | 添付ファイル付きメールを SMTP で送る。Webhook の送信先に HTTP POST で通知する |
| 国際化と日時 | [`std.i18n`](https://ks250206.github.io/shiki-lang/reference/std/i18n/)、[`std.time`](https://ks250206.github.io/shiki-lang/reference/std/time/) | 複数形に応じて訳文を選び、通貨や日時を地域に合わせて表示する |
| 設定管理 | [`std.env`](https://ks250206.github.io/shiki-lang/reference/std/env/)、[`std.ini`](https://ks250206.github.io/shiki-lang/reference/std/ini/) | 環境変数を整数や真偽値として読み込み、`.env` や INI の内容を解析する |
| 定期処理と再試行 | [`std.cron`](https://ks250206.github.io/shiki-lang/reference/std/cron/)、[`std.retry`](https://ks250206.github.io/shiki-lang/reference/std/retry/) | cron 式から次の実行時刻を求め、再試行までの待ち時間を計算する |
| ログ出力 | [`std.log`](https://ks250206.github.io/shiki-lang/reference/std/log/) | ログレベルを指定し、テキストや JSON で出力する |
| テストと性能測定 | [`std.test`](https://ks250206.github.io/shiki-lang/reference/std/test/)、[`std.bench`](https://ks250206.github.io/shiki-lang/reference/std/bench/) | 期待値や数値誤差を検証し、処理時間を測る |
| 数値計算 | [`std.linalg`](https://ks250206.github.io/shiki-lang/reference/std/linalg/)、[`std.stats`](https://ks250206.github.io/shiki-lang/reference/std/stats/)、[`std.fft`](https://ks250206.github.io/shiki-lang/reference/std/fft/)、[`std.units`](https://ks250206.github.io/shiki-lang/reference/std/units/) | 線形代数、統計、フーリエ変換、単位付きの計算を行う |
| データ分析と作図 | [`std.data`](https://ks250206.github.io/shiki-lang/reference/std/data/)、[`std.parquet`](https://ks250206.github.io/shiki-lang/reference/std/parquet/)、[`std.plot`](https://ks250206.github.io/shiki-lang/reference/std/plot/)、[`std.plot.export`](https://ks250206.github.io/shiki-lang/reference/std/plot.export/) | 表形式のデータを処理し、図を組み立ててファイルに書き出す |
| 装置との通信 | [`std.scpi`](https://ks250206.github.io/shiki-lang/reference/std/scpi/)、[`std.modbus`](https://ks250206.github.io/shiki-lang/reference/std/modbus/)、[`std.mqtt`](https://ks250206.github.io/shiki-lang/reference/std/mqtt/) | 計測器や制御機器と通信し、測定値を配信する |

## shiki-ext のパッケージ

[shiki-ext](https://github.com/ks250206/shiki-ext) から必要なパッケージを選んで追加できます。リクエストがどの処理に時間を使ったかを追うには `observe`、中断したワークフローを再開するには `flow` が使えます。[日本語ガイド](https://ks250206.github.io/shiki-ext/)

| パッケージ | 用途 | できること |
| --- | --- | --- |
| [observe](https://ks250206.github.io/shiki-ext/guide/observe/) | ログ・メトリクス・分散トレース | 構造化ログを記録し、メトリクスとトレースを収集する。Prometheus 形式で公開し、OpenTelemetry Collector にも送信できる |
| [observe_michi](https://github.com/ks250206/shiki-ext/tree/main/observe_michi) | michi の計測 | ミドルウェアを1つ登録し、リクエストごとのスパン、応答時間、ステータス別の件数を記録する |
| [flow](https://ks250206.github.io/shiki-ext/guide/flow/) | ワークフロー | 依存関係に沿って処理を並行実行し、失敗した処理を再試行する。保存した実行状態から再開できる |
| [state](https://ks250206.github.io/shiki-ext/guide/state/) | 状態遷移 | 階層や並列の状態を定義し、イベント履歴を保存する |
| [parse](https://ks250206.github.io/shiki-ext/guide/parse/) | 構文解析 | テキストやバイナリの読み取り規則を組み合わせ、入力の誤りを位置付きで報告する |
| [book](https://ks250206.github.io/shiki-ext/guide/book/) | ドキュメント生成 | Markdown から日英の検索に対応した HTML サイトを生成し、リンク切れを調べる |
| [plot](https://ks250206.github.io/shiki-ext/guide/plot/) | 論文用の作図 | 曲線や残差図、ヒートマップを論文誌の指定寸法に合わせて描く |
| [tune](https://ks250206.github.io/shiki-ext/guide/tune/) | 最適化 | 試行結果を使って次に試すパラメーターを選び、複数の目的を同時に最適化する |
| [lab](https://ks250206.github.io/shiki-ext/guide/lab/) | 実験自動化 | 計測器の制御、安全停止、条件の走査、測定結果の記録を組み合わせる |

参照版の数値計算を呼び出すための [compat](https://github.com/ks250206/shiki-ext/tree/main/compat) もあります。実行には MoonBit 製の外部プログラムを使います。

## ライブラリ

### Web アプリ

| プロジェクト | 用途 | できること |
| --- | --- | --- |
| [michi（道）](https://github.com/ks250206/michi) | HTTP ルーティング | 同じルート定義で通信なしのテスト、HTTP サーバー、WebSocket を扱う |
| [kensa（検査）](https://github.com/ks250206/kensa) | 入力検証 | JSON とフォームに同じ規則を適用し、型付きの値または入力欄ごとのエラーを返す |
| [shazo（写像）](https://github.com/ks250206/shazo) | DB マッピングとマイグレーション | 列定義からレコード、型付きの操作関数、SQLite と PostgreSQL 用の名前付き SQL を生成し、スキーマの変更履歴を管理する |
| [sekisho（関所）](https://github.com/ks250206/sekisho) | 認証・認可 | michi で OIDC ログイン、Cookie セッション、操作ごとの権限判定を組み合わせる。セッションはメモリまたは DB に保存する |
| [tehai（手配）](https://github.com/ks250206/tehai) | 永続ジョブキュー | ジョブを SQLite または PostgreSQL に保存し、複数のワーカーで分担する。失敗した処理の再試行と、止まったワーカーからの引き継ぎに対応する |
| [hikyaku（飛脚）](https://github.com/ks250206/hikyaku) | 通知 | 1つのお知らせをアプリ内通知、メール、署名付きの Webhook に送り、送り先ごとの配信履歴と既読を SQLite または PostgreSQL に保存する。検査は手元のサーバーで行い、実際のメールサービスでは未検査 |
| [kura（蔵）](https://github.com/ks250206/kura) | S3 互換ストレージ | ファイルを保存、取得、一覧し、ブラウザから直接送受信するための期限付き URL を作る。検査は MinIO で行い、Amazon S3 の実環境では未検査 |
| [keiyaku（契約）](https://github.com/ks250206/keiyaku) | API 契約と SDK 生成 | 共通の API 定義から OpenAPI 3.1 と Shiki・TypeScript のクライアントを生成する |
| [miyabi（雅）](https://github.com/ks250206/miyabi) | リアクティブ Web UI | 状態から画面を組み立て、変更のあった DOM を更新する |
| [iroha（いろは）](https://github.com/ks250206/iroha) | UI コンポーネント | Miyabi 向けに、キーボードで操作できるフォームやダイアログを提供する |
| [keiko（稽古）](https://github.com/ks250206/keiko) | ブラウザ E2E テスト | Shiki で操作と期待値を記述し、Playwright と Chromium で検証する |

sekisho の DB セッションと shazo の PostgreSQL 対応は、それぞれ v0.2.0 で使えます。tehai の最新版は [v0.1.0](https://github.com/ks250206/tehai/tree/v0.1.0)、hikyaku の最新版は [v0.1.0](https://github.com/ks250206/hikyaku/tree/v0.1.0)、kura の最新版は [v0.1.0](https://github.com/ks250206/kura/tree/v0.1.0) です。

### 科学計算・文書・開発ツール

| プロジェクト | 用途 | できること |
| --- | --- | --- |
| [sushiki（数式）](https://github.com/ks250206/sushiki) | 記号計算・証明 | [v0.9.0](https://github.com/ks250206/sushiki/releases/tag/v0.9.0) で条件分岐式、定義域付きの有理式積分、ローラン級数、補題を組み合わせた自動証明に対応。証明手順を JSON で保存・再検査できる。[ブラウザで試す](https://ks250206.github.io/sushiki/#play) · [条件分岐と補題](https://ks250206.github.io/sushiki/#v09) · [日本語ガイド](https://ks250206.github.io/sushiki/) |
| [zairyo（材料）](https://github.com/ks250206/zairyo) | 材料分析・シミュレーション | X線回折、電池の充放電データ、EIS スペクトル（等価回路フィット・DRT）を解析し、原子の運動や合金の凝固をシミュレーションする。[日本語ガイド](https://ks250206.github.io/zairyo/) |
| [yoso（要素）](https://github.com/ks250206/yoso) | 汎用有限要素法・連成解析 | 高次要素、適応メッシュ、自動時間刻み、有限変形、大滑り接触に対応。[圧密試験の CSV から厚さ・イオン伝導率を同定](https://ks250206.github.io/yoso/loading.html)できる。[粉体圧密・多成分輸送・Li 電析と弾塑性破壊の連成例](https://ks250206.github.io/yoso/coupled.html)、[三次元破壊と計算の再開](https://ks250206.github.io/yoso/v1.html)、[EIS 順解析と Zairyo 連携](https://ks250206.github.io/yoso/advanced.html#eis)を収録。[周波数掃引・電流条件ごとの比較](https://ks250206.github.io/yoso/sweep.html) · [前回解と行列の再利用](https://ks250206.github.io/yoso/reuse.html) · [ブラウザで電気・熱解析](https://ks250206.github.io/yoso/bench.html) · [日本語ガイド・38 例](https://ks250206.github.io/yoso/) · [API 検索](https://ks250206.github.io/yoso/api.html) |
| [kairo（回路）](https://github.com/ks250206/kairo) | 電子回路シミュレーション | ブラウザの回路図エディタや SPICE 形式の CLI で、直流・交流・過渡応答、雑音、高調波を解析する。[kairo Studio を開く](https://ks250206.github.io/kairo/studio.html)・[日本語ガイド](https://ks250206.github.io/kairo/)・[MOSFET・BJT・サブ回路](https://ks250206.github.io/kairo/devices.html)・[半波整流と ngspice の比較](https://ks250206.github.io/kairo/spice.html) |
| [jiku（軸）](https://github.com/ks250206/jiku) | 多次元配列 | 軸名と座標で測定データを切り出し、座標を揃えて比較する |
| [shikigor](https://github.com/ks250206/shikigor) | Igor Pro ファイル入出力・マクロ実行 | [v0.4.0](https://github.com/ks250206/shikigor/releases/tag/v0.4.0) で IBW・ITX の多次元 Wave、PXP・PXT の分解と再構築、IFN・IHF の可変長編集に対応。Igor 本体なしで IPF の一部を実行し、グラフ・表・パネルを操作できる。[実験ワークスペース](https://ks250206.github.io/shikigor/assets/lab.html) · [公式ガイド](https://ks250206.github.io/shikigor/) · [Wave ビューア](https://ks250206.github.io/shikigor/viewer/) · [IFN・IHF](https://ks250206.github.io/shikigor/notebook/) · [IBW ⇄ ITX](https://ks250206.github.io/shikigor/convert/) |
| [gazo（画像）](https://github.com/ks250206/gazo) | 画像処理 | 画像の領域を分けて計測し、機械学習用のデータに変換する。[粒子分離デモ](https://ks250206.github.io/gazo/) |
| [jimu（事務）](https://github.com/ks250206/jimu) | Office 文書 | XLSX の読み取りとセル更新、PPTX のスライド作成、DOCX の報告書生成 |
| [shiki-pdf](https://github.com/ks250206/shiki-pdf) | PDF 生成・編集 | [v0.7.0](https://github.com/ks250206/shiki-pdf/tree/v0.7.0) は Pure Shiki で大容量 PDF の部分読み込み・結合、[日本語組版・税率別帳票・QR コード](https://ks250206.github.io/shiki-pdf/workflows/)、[表の CSV 抽出・タグ付き PDF 生成](https://ks250206.github.io/shiki-pdf/publishing/)に対応。PDF/A-2b・PDF/UA-1 の見本は veraPDF で機械検査済み。電子署名には拡張 CLI を使用。[公式ガイド](https://ks250206.github.io/shiki-pdf/) · [ブラウザで編集](https://ks250206.github.io/shiki-pdf/play/) · [請求書 PDF](https://ks250206.github.io/shiki-pdf/tax.pdf) |
| [maku（幕）](https://github.com/ks250206/maku) | ターミナル UI | 状態更新と差分描画を分け、端末なしで操作と表示をテストする |
| [akashi（証）](https://github.com/ks250206/akashi) | プロパティベーステスト | 期待する性質を満たさない入力を探し、再現しやすい小さな反例に絞る |

## エディタ・開発環境

- [shiki.nvim](https://github.com/ks250206/shiki.nvim) — Neovim 用プラグイン。ファイル形式の判定、インデント、LSP の設定、Tree-sitter パーサーの登録に対応しています。
- [tree-sitter-shiki](https://github.com/ks250206/tree-sitter-shiki) — Shiki の構文を解析する Tree-sitter 文法と、エディタ向けのクエリ集。
- [開発環境のセットアップ](https://ks250206.github.io/shiki-lang/guide/tools/) — CLI、LSP、VS Code 拡張機能、パッケージ管理の使い方。

## ベンチマーク

- [benchmarks-shiki](https://github.com/ks250206/benchmarks-shiki) — インタープリター、Native AOT、Wasm での実行性能に加え、言語の表現力や形式検証の能力を評価するベンチマーク集。[結果ダッシュボード（GitHub Pages）](https://ks250206.github.io/benchmarks-shiki/) · [v0.15.2 総合レポート](https://github.com/ks250206/benchmarks-shiki/blob/main/reports/2027-01-02-v0.15.2-pr1261-benchmark.md)
- [lang-bench](https://github.com/ks250206/benchmarks-shiki/tree/main/lang-bench) — Shiki と Blood を含む 13 言語で同じ処理を実装し、ネイティブと WebAssembly で比較（benchmarks-shiki に収録）。[測定レポート](https://github.com/ks250206/benchmarks-shiki/blob/main/lang-bench/reports/benchmark-report.md)
