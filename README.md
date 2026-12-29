# Awesome Shiki（式）

[Shiki（式）](https://github.com/ks250206/shiki-lang) は、科学技術計算と形式検証のための静的型付きプログラミング言語です。ここでは、言語本体と、これまでに開発したライブラリ、開発ツール、サンプル、ベンチマークを紹介します。

[ブラウザで試す](https://ks250206.github.io/shiki-lang/playground/) · [日本語ガイド](https://ks250206.github.io/shiki-lang/) · [標準ライブラリ](https://ks250206.github.io/shiki-lang/reference/std/) · [CLI を入手する](https://github.com/ks250206/shiki-lang/releases)

## 言語本体とサンプル

- [shiki-lang](https://github.com/ks250206/shiki-lang) — コンパイラ、標準ライブラリ、CLI。単位付きの計算や契約の証明をサポートし、ネイティブ、WebAssembly、JavaScript などにコンパイルできます。
- [shiki-examples](https://github.com/ks250206/shiki-examples) — 題材ごとに独立したサンプル集。[充放電データの解析](https://github.com/ks250206/shiki-examples/tree/main/battery-report)、[HTTP API](https://github.com/ks250206/shiki-examples/tree/main/task-api)、[二分探索と挿入ソートの証明](https://github.com/ks250206/shiki-examples/tree/main/verified-search) から読み始められます。

## ライブラリ

| プロジェクト | 用途 | できること |
| --- | --- | --- |
| [shiki-ext](https://github.com/ks250206/shiki-ext) | 科学計算・実験自動化 | 論文用の図を作成し、パラメーター探索や実験装置の制御を自動化する。[日本語ガイド](https://ks250206.github.io/shiki-ext/) |
| [matlib](https://github.com/ks250206/matlib) | 材料分析・シミュレーション | X線回折や電池の充放電データを解析し、原子の運動や合金の凝固をシミュレーションする。[日本語ガイド](https://ks250206.github.io/matlib/) |
| [jiku（軸）](https://github.com/ks250206/jiku) | 多次元配列 | 軸名と座標で測定データを切り出し、座標を揃えて比較する |
| [gazo（画像）](https://github.com/ks250206/gazo) | 画像処理 | 画像の領域を分けて計測し、機械学習用のデータに変換する。[粒子分離デモ](https://ks250206.github.io/gazo/) |
| [jimu（事務）](https://github.com/ks250206/jimu) | Office 文書 | XLSX の読み取りとセル更新、PPTX のスライド作成、DOCX の報告書生成 |
| [michi（道）](https://github.com/ks250206/michi) | HTTP ルーティング | 同じルート定義で通信なしのテスト、HTTP サーバー、WebSocket を扱う |
| [maku（幕）](https://github.com/ks250206/maku) | ターミナル UI | 状態更新と差分描画を分け、端末なしで操作と表示をテストする |
| [akashi（証）](https://github.com/ks250206/akashi) | プロパティベーステスト | 期待する性質を満たさない入力を探し、再現しやすい小さな反例に絞る |

### 開発予定の Web アプリ向けライブラリ

| プロジェクト | 用途 | 実装予定の機能 |
| --- | --- | --- |
| [kensa（検査）](https://github.com/ks250206/kensa) | 入力検証 | JSON とフォームの値を検証し、入力欄ごとのエラーを返す |
| [shazo（写像）](https://github.com/ks250206/shazo) | ORM とマイグレーション | 型付きのクエリでデータを読み書きし、DB の変更履歴を管理する |
| [miyabi（雅）](https://github.com/ks250206/miyabi) | リアクティブ Web UI | 状態に応じてブラウザの表示を更新し、画面を部品として組み立てる |
| [sekisho（関所）](https://github.com/ks250206/sekisho) | 認証・認可 | ログイン状態を管理し、利用者の権限に応じて操作を制御する |
| [iroha（いろは）](https://github.com/ks250206/iroha) | UI コンポーネント | Miyabi 向けに、キーボードで操作できるフォームやダイアログを提供する |
| [keiko（稽古）](https://github.com/ks250206/keiko) | ブラウザ E2E テスト | 操作と画面の変化をブラウザで検証し、失敗時に記録を残す |
| [keiyaku（契約）](https://github.com/ks250206/keiyaku) | API 契約と SDK 生成 | 共通の API 定義から OpenAPI と型付きクライアントを生成する |

## エディタ・開発環境

- [shiki.nvim](https://github.com/ks250206/shiki.nvim) — Neovim 用プラグイン。ファイル形式の判定、インデント、LSP の設定、Tree-sitter パーサーの登録に対応しています。
- [tree-sitter-shiki](https://github.com/ks250206/tree-sitter-shiki) — Shiki の構文を解析する Tree-sitter 文法と、エディタ向けのクエリ集。
- [開発環境のセットアップ](https://ks250206.github.io/shiki-lang/guide/tools/) — CLI、LSP、VS Code 拡張機能、パッケージ管理の使い方。

## ベンチマーク

- [benchmarks-shiki](https://github.com/ks250206/benchmarks-shiki) — インタープリター、Native AOT、Wasm での実行性能に加え、言語の表現力や形式検証の能力を評価するベンチマーク集。
- [lang-bench](https://github.com/ks250206/blood-poc/tree/main/projects/lang-bench) — Shiki と Blood を含む 13 言語で同じ処理を実装し、ネイティブと WebAssembly で比較。[測定レポート](https://github.com/ks250206/blood-poc/blob/main/projects/lang-bench/reports/benchmark-report.md)
