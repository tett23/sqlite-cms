# sqlite-cms 仕様書

sqlite-cms は個人の記事置き場である。
組版システム golem とは独立したリポジトリであり、将来 golem のプレーンテキスト出力（横書き変種）を記事ソースとして受け入れる余地だけを残す。

この文書は sqlite-cms の目的、アーキテクチャ、意図的に採用しなかったもの、ディレクトリ構成を定める。
設計決定と実装ステップは `adr/` の連番 ADR に置く。

## 目的

自分の記事を置き、読める状態に保つ。
それ以上の機能（コメント、解析、購読）は持たない。
SEO は考慮しない。
読者は少数であり、検索エンジン経由の流入を設計目標にしないためである。

## コンテンツ種別

コンテンツは三種別に分ける（[ADR 0004](adr/0004-コンテンツ種別と固定ページ.md)）。

- **post**：ブログ的な軽量の記事。日付とタイトルだけを持つ。
- **article**：独立した読み物。一覧用の要約と改稿日を任意で持つ。
- **page**：自己紹介などの固定ページ。日付を持たない。

post と article の境界は書き手の判断に委ねる。

## リポジトリの分担

このリポジトリはツールだけを持つ。
記事などのコンテンツは別のリポジトリ（以下、コンテンツリポジトリ）で Markdown ファイルとして管理する（[ADR 0009](adr/0009-コンテンツリポジトリの分離.md)）。

- **このリポジトリ**：スキーマ（マイグレーション）、CLI `sqlite-cms`、SPA。
- **コンテンツリポジトリ**：サイトのメタデータと公開先（`site.toml`）、記事の Markdown、トップページの本文、画像。

コンテンツの更新でツールのリポジトリにコミットが生じず、ツールの変更で記事の履歴が汚れない。
このリポジトリの `example/` は動作確認用のサンプルであり、公開する記事ではない。

## 利用者と開発者

サイトの管理（プレビュー、書き出し、公開）は、すべて CLI `sqlite-cms` で行う（[ADR 0011](adr/0011-CLIによる管理とSPAの埋め込み.md)）。
利用者（コンテンツリポジトリの持ち主）が扱うのは、CLI のバイナリとコンテンツリポジトリだけである。
SPA はバイナリに埋め込まれて配布されるので、利用者は Node も TS のコードも意識しない。

TS（`web/`）は SPA を開発する人だけが触る。
開発の手順は `DEVELOPMENT.md` にまとめ、利用者向けの `README.md` からは切り離す。

## アーキテクチャ

サイトの組み立て時に全コンテンツを単一の SQLite ファイルへ格納し、SPA と画像と合わせて静的アセットとして配信する。
組み立ては Rust の単一バイナリ `sqlite-cms` が行う（[ADR 0006](adr/0006-ビルダーのRust化.md)、[0008](adr/0008-ビルダーの改名.md)、[0011](adr/0011-CLIによる管理とSPAの埋め込み.md)）。
マイグレーションと SPA はバイナリに埋め込まれており、バイナリはコンテンツリポジトリのディレクトリだけを引数に取る（[ADR 0009](adr/0009-コンテンツリポジトリの分離.md)、[0011](adr/0011-CLIによる管理とSPAの埋め込み.md)）。
DB に入れる本文は Markdown のままであり、HTML への変換はブラウザが行う（[ADR 0007](adr/0007-Markdown格納とブラウザ描画.md)）。
スキーマは連番 SQL マイグレーションの適用列として定義し、ビルドごとに空 DB へ全件適用する（[ADR 0005](adr/0005-DBマイグレーション.md)）。
フロントエンドは Preact（`preact/compat`）の SPA であり（[ADR 0039](adr/0039-Preactへの置き換え.md)）、起動時に SQLite ファイルを取得してブラウザ内で自前の読み手で読み（sql.js は使わない。[ADR 0047](adr/0047-自前のSQLiteの読み手.md)）、以後の一覧・本文表示はローカルの DB 参照だけで完結する。
ページ間の遷移にネットワークアクセスは発生しない。

単一 SQLite を選ぶ根拠は二つある。

- **デプロイの原子性**：コンテンツごとのファイル群を配る方式では、アップロード途中に一覧と本体の不整合が生じうる。単一ファイルとバージョン付きファイル名の組では、参照が切り替わった瞬間に必ず完全なスナップショットが見える。
- **クエリ能力**：CLI は SQL で DB を組み立てる。ブラウザは表の行を読み、一覧、日付順、全文検索を JavaScript で行う（[ADR 0047](adr/0047-自前のSQLiteの読み手.md)）。

DB ファイルはコンテンツハッシュ付きのファイル名で配信し、`immutable` キャッシュを与える。
SPA は無キャッシュの小さなマニフェストを読んで現行 DB の URL を解決する。
これにより、更新のたびに再取得されるのはマニフェストと差し替わった DB だけになる。

## 意図的に採用しなかったもの

- **SSR / SSG**：SEO を考慮しないため、クローラ向けの HTML 生成は持たない。
- **画像の DB 格納**：画像は少数でも DB に入れず、静的ファイルとして配信する。ブラウザキャッシュと遅延読み込みをそのまま使え、DB サイズを本文テキストだけに保てるためである。画像はコンテンツリポジトリの `content/media/` に置く。多用する段になったら CDN の画像最適化に載せる。
- **Cloudflare D1**：サーバサイドの DB 参照は要らない。遷移をネットワーク不要にするというアーキテクチャと矛盾するためである。
- **記事ごとの JSON 配信**：デプロイの原子性で単一 SQLite に劣る。
- **down マイグレーション**：DB は使い捨ての成果物であり、巻き戻しはマイグレーションファイルの削除で足りる。
- **パララックス、スクロール効果、ダークモード**：白背景で本文幅を制限した静的な見た目だけを持つ。

## 見た目

- 背景は白。装飾は持たない。
- 本文の行長は読みやすさのために制限する（およそ 65 字相当の最大幅）。
- CSS は Tailwind で書くが、見た目の目標は古いウェブサイトである。リンクは下線付きの青でよい。
- アクセシビリティとベストプラクティスは Lighthouse で 100 点を保つ。CI で `example/` の代表的なページを計測し、下回れば失敗させる（[ADR 0019](adr/0019-Lighthouseの計測とアクセシビリティ.md)、[0024](adr/0024-ベストプラクティスの必須化.md)）。
- JS と DB を読み込むまでの間は、`index.html` に書いた読み込み中の表示を出す（[ADR 0023](adr/0023-読み込み中の表示.md)）。
- `index.html` は、DB を先読みし、本体の CSS を埋め込んで持つ（[ADR 0038](adr/0038-表示の速さの改善.md)、[0047](adr/0047-自前のSQLiteの読み手.md)）。

## ディレクトリ構成

このリポジトリの構成は次のとおり。

```
cli/           -- CLI `sqlite-cms`（Rust。利用者向け）
web/           -- Preact SPA（TS。開発者向け。ビルド結果は CLI に埋め込まれる）
migrations/    -- 連番 SQL マイグレーション（CLI に埋め込まれる）
example/       -- 動作確認用のサンプル（コンテンツリポジトリと同じ構成）
```

コンテンツリポジトリの構成は次のとおり（[ADR 0010](adr/0010-サイトのメタデータとトップページと画像.md)）。

```
site.toml      -- サイトのメタデータ（必須）
content/
  index.md     -- トップページの本文（任意）
  header.md    -- ヘッダ（任意。site.toml の値を Mustache のような書き方で埋め込める。なければ既定のヘッダ。ADR 0043）
  favicon.svg  -- ファビコン（任意。/favicon.svg で配信する。なければサイト名の頭文字を描いた仮のものを配信する。ADR 0022）
  robots.txt   -- クローラへの指示（任意。/robots.txt で配信する。なければすべてのクロールを許可する内容を配信する。url があればサイトマップの場所を足す。ADR 0037）
  posts/       -- post の Markdown
  articles/    -- article の Markdown
  pages/       -- 固定ページの Markdown
  categories/  -- 記事のカテゴリ（ADR 0060）。<slug>.md がカテゴリのページ（/<slug>）
  media/       -- 画像など（任意。/media/ で配信する）
.env           -- deploy の認証情報（任意。Git に入れず、配信もしない。ADR 0027）
.env.example   -- .env の見本（init が作る）
.sqlite-cms-cache/ -- ビルドのときに取得したもの（リンクカードの画像、コードの埋め込みの中身。Git に入れない。ADR 0028、0065）
```

`sqlite-cms` は、`site.toml` と `content/` から次の一式を組み立てる。

```
/index.html, /assets/...          -- 埋め込まれた SPA
/db/articles-<hash>.sqlite        -- 全コンテンツを格納した DB
/db/manifest.json                 -- 現行の DB を指すマニフェスト
/media/...                        -- content/media/ の中身
```

組み立てた一式を、`serve` は手元の HTTP サーバで返し、`build` はディレクトリに書き出し、`deploy` は Cloudflare にアップロードする。
`serve` は、要求が受け付けるなら、テキスト、JS、JSON、SVG、wasm、DB を gzip で圧縮して返す（[ADR 0026](adr/0026-serveのgzip圧縮.md)）。起動したら、別のスレッドで先に圧縮しておく（[ADR 0038](adr/0038-表示の速さの改善.md)）。
`serve` は `site.toml` と `content/` の変更を監視し、変わったら組み立て直して、Server-Sent Events でブラウザに読み込み直させる。`--no-reload` で止められる（[ADR 0034](adr/0034-serveの自動反映.md)）。

## サイトのメタデータ

`site.toml` で次を指定する。

| キー | 必須 | 用途 |
|---|---|---|
| `title` | 必須 | サイト名。ヘッダとページタイトル |
| `author` | 任意 | 著者名。フッター |
| `license.name` | `[license]` を書くなら必須 | ライセンス名（`CC0 1.0` など）。フッター |
| `license.url` | 任意 | ライセンスの URL。書けばライセンス名をリンクにする |
| `deploy.target` | 任意 | 公開先。`cloudflare`（省略したとき）、`github-pages`、`rsync` |
| `deploy.worker` | Cloudflare なら必須 | 公開先の Cloudflare Worker 名 |
| `deploy.branch`、`deploy.remote`、`deploy.cname` | GitHub Pages で任意 | push するブランチ（既定 `gh-pages`）、リモート（既定 `origin`）、独自ドメイン |
| `deploy.destination` | rsync なら必須 | rsync の送り先（`user@host:/path/` や手元のパス） |
| `timezone` | 任意 | `new` が入れる今日の日付のタイムゾーン。IANA の名前（`Asia/Tokyo`）か時差（`+09:00`）。省略すると環境のタイムゾーン |
| `description` | 任意 | ページの meta description。省略すると「`<title>`。記事とブログを置いているサイトです。」。要約を持つ article のページでは記事の要約を使う（[ADR 0022](adr/0022-faviconとmeta-description.md)） |
| `base_path` | 任意 | サイトを置くパス。`/` で始める（末尾の `/` は補う）。省略すると `/`。Cloudflare では使えない（[ADR 0030](adr/0030-GitHubPagesとrsyncへの公開.md)） |
| `url` | 任意 | 公開したサイトの URL（`https://…`）。書くと RSS 2.0 のフィード `/rss.xml`（[ADR 0033](adr/0033-統合一覧とRSS.md)）とサイトマップ `/sitemap.xml`（[ADR 0037](adr/0037-robots.txtとサイトマップ.md)）を作る。パスは `base_path` と同じにする |

知らないキーはエラーにする。
フッターは `author` と `license` のどちらかがあるときだけ表示する。

## コンテンツフォーマット

frontmatter（YAML）にメタデータを置き、本文は Markdown で書く。
frontmatter は YAML のうち、1 行に 1 つの「キー: 値」と、文字列のリスト（`[a, b]` か、`- a` の行の並び）だけを受け付ける（[ADR 0014](adr/0014-Rust依存の更新と削減.md)、[0048](adr/0048-ハッシュタグ.md)）。
値はクォートなし、ダブルクォート、シングルクォートのいずれかで書き、複数行の値、入れ子、アンカーはエラーにする。リストを書けるのは `tags` だけである。
slug はファイル名（拡張子を除く）から取る。ファイル名が UUIDv7 で始まる（`<UUIDv7>-<名前>.md`、`sqlite-cms new` が post と article に付ける）ときは、UUIDv7 だけを slug にする（[ADR 0058](adr/0058-UUIDv7のファイル名とURL.md)）。同じ slug になるファイルが二つあれば、ビルドをエラーにする。
article は、frontmatter に `slug` を書けば、それを slug（URL）にする（[ADR 0059](adr/0059-articleのslugと並べる順の鍵.md)）。`category` に、属するカテゴリ（`content/categories/<slug>.md`）の slug を書く（一つだけ。[ADR 0060](adr/0060-記事のカテゴリ.md)）。
カテゴリのファイルは、frontmatter に `title`（必須）、`description`、`order`（並び順の整数）を持ち、本文はカテゴリのページに出す。同じ日付の記事は、ファイル名から取った鍵（`sort_key`。UUIDv7 か、ファイル名）の順に並べる。

| キー | post | article | page |
|---|---|---|---|
| `title` | 必須 | 必須 | 必須 |
| `date` | 必須 | 必須 | なし |
| `description` | なし | 任意 | なし |
| `updated` | なし | 任意 | なし |
| `tags` | 任意 | 任意 | なし |
| `slug` | なし | 任意 | なし |
| `category` | なし | 任意 | なし |

`tags` はタグのリストで、記事のページに `#タグ` として表示し、押すとそのタグで検索する（[ADR 0048](adr/0048-ハッシュタグ.md)）。タグは DB の `tags` の表に、書いた順に入れる。

ビルダーは frontmatter の検証だけを行い、本文の Markdown を加工せずに DB へ格納する。
SPA が remark（react-markdown）で本文を描画する。
記法は CommonMark に GFM（表、取り消し線、タスクリスト、自動リンク、脚注）を加えたものとする。
ただし、段落の中の改行一つは、空白ではなく改行（`<br>`）にする（Zenn と同じ、[ADR 0054](adr/0054-改行一つで改行する.md)）。段落を分けるのは空行。
コードブロックは、言語名が Shiki の言語の名前か別名なら Shiki で色を付け、それ以外は色なしで表示する（[ADR 0017](adr/0017-Shikiによるシンタックスハイライト.md)）。よく書かれる 50 の言語の文法は Shiki と一緒に読み込み、ほかの言語の文法は言語ごとのチャンクにして、その言語のコードブロックを色分けする前に読み込む（[ADR 0067](adr/0067-more-highlight-languages.md)）。言語名と別名の一覧は Shiki から生成して本体に持ち、Shiki を読み込む前に色を付けるかを判断する。コードの埋め込みでは、ファイル名か拡張子から言語を決める。Shiki、KaTeX、mermaid は、それを使うコードブロック、数式、図が画面の近くに来て、本文を描いた後に初めて読み込み、読み込むまでは生のテキストを表示する（[ADR 0029](adr/0029-必要になったときの読み込み.md)、[0038](adr/0038-表示の速さの改善.md)）。コードブロックは一つずつ色分けする。色分けと数式は、Web Worker の中で行う（[ADR 0046](adr/0046-メインスレッドを空ける.md)、[0053](adr/0053-依存関係ツリーと使っていないJSの警告.md)）。図は、オリジンを持たない sandbox の iframe（`mermaid-frame.html`）の中で描き、SVG を受け取る（[ADR 0055](adr/0055-図を作業用のiframeで描く.md)）。
本文中の HTML は、許可したタグと属性だけを残す（[ADR 0018](adr/0018-本文で許可するHTML.md)）。
Zenn を参考にした拡張（`:::message`、`:::details`、コードのファイル名と `diff 言語`、数式、mermaid の図、画像の幅と説明、インラインの脚注、URL だけの行のリンクカード）を加える（[ADR 0025](adr/0025-Markdownの拡張.md)）。記法の解析は自前の remark のプラグインで行い、数式は KaTeX、図は mermaid を、それぞれ必要なページでだけ非同期に読み込んで描く。
リンクカードの画像は、CLI がサイトを組み立てるときに各ページの `og:image` を取得して `/link-cards/` から配信し、URL との対応を DB の `link_cards` に入れる（[ADR 0028](adr/0028-リンクカードの画像.md)）。画像は、カードの大きさ（240 × 126 px）に縮めた WebP にして配信する。カードを描く部品は本体と別のチャンクにし、URL だけの行が画面の近くに来てから読み込む（[ADR 0049](adr/0049-リンクカードのWebPと後からの読み込み.md)）。
URL だけの行が GitHub のファイル（`/blob/`、行の範囲 `#L10-L20` を付けられる）か Gist（`#file-<名前>` で絞れる）なら、CLI がサイトを組み立てるときに中身を取得して DB の `code_embed_files` に入れ、SPA がリンクカードの代わりに、ファイル名の見出しと、行番号つきで Shiki で色を付けたコードブロックを描く（[ADR 0065](adr/0065-embed-github-files-and-gists.md)）。
取得は `raw.githubusercontent.com` と GitHub の API（Gist）から、トークンを使わずに行い、結果は `.sqlite-cms-cache/code-embeds/` に保存する。中身が変わりうる URL（`<ref>` が 40 桁のコミットの SHA でないファイルと、Gist）は、通信できるなら組み立てるたびに取り直し（`serve` は起動したときだけ）、取り直せなければ保存した結果を使う（[ADR 0074](adr/0074-refresh-mutable-code-embeds.md)）。一つの埋め込みは 100 KB まで。取得できないものはリンクカードにする。行番号は CSS のカウンタで描き、本文のコードブロックには出さない。中身は全文検索と RSS の対象にしない。
許可するのは Markdown では書けない表現のためのタグ（`details`、`summary`、`kbd`、`sub`、`sup`、`ruby`、`rt`、`rp`、`mark`、`abbr`、`dl`、`dt`、`dd`、`br`）で、それ以外のタグは外して中身の文字を残す。
`script`、`iframe`、`style` とコメントは中身ごと取り除き、`class`、`style`、イベント属性、脚注以外の `id` は取り除く。
本文の画像（`content/media/`）は、CLI が組み立てるときに大きさを読み（PNG、JPEG、GIF、WebP はヘッダ、SVG は `width` と `height` か `viewBox`）、DB の `media_sizes` に入れる。SPA は `img` に `width` と `height` を付け、画像を読み込む前から場所を取る（[ADR 0051](adr/0051-CoreWebVitalsの改善.md)）。
長い本文は少しずつ描く。最初の画面には、本文の先頭の部分だけを解析して描き、全体の解析と残りの部分は、画面に出た後に別のタスクで描く。数式は、組む前から、組んだ後の高さの見積もりだけ場所を取る（[ADR 0051](adr/0051-CoreWebVitalsの改善.md)）。

本文中のサイト内リンク（`/` で始まる URL）は SPA 内の遷移として扱い、ページの再読み込みを起こさない。
サイトの外へのリンク（ほかのオリジンへの http と https のリンク）は、新しいタブで開く（`target="_blank"`、`rel="noopener"`。[ADR 0057](adr/0057-外へのリンクを新しいタブで開く.md)）。本文、リンクカード、フッタのライセンスのリンクが対象である。

## ルーティング

- `/`：トップページ。`content/index.md` の本文と、article・post の一覧。
- `/posts/:slug`、`/articles/:slug`：本文。
- `/about`：自己紹介（`pages` の slug `about`）。
- `/search`：全文検索。`?q=` に探す言葉を入れる（[ADR 0031](adr/0031-全文検索.md)）。`#` で始まる言葉は、そのタグの付いた記事だけを探す（[ADR 0048](adr/0048-ハッシュタグ.md)）。ヘッダに検索ボックスを置き、送ると `/search?q=` に移る。入力中は候補を 5 件まで出し、なければその旨を出す（[ADR 0041](adr/0041-ヘッダの検索ボックス.md)、[0042](adr/0042-検索の候補.md)）。
- `/categories`：カテゴリの一覧（[ADR 0060](adr/0060-記事のカテゴリ.md)）。
- `/:slug`：カテゴリのページ（`content/categories/<slug>.md`）。本文と、そのカテゴリの article の一覧（[ADR 0060](adr/0060-記事のカテゴリ.md)）。ほかのページと重なる slug は、CLI がカテゴリに使わせない。
- `/archive`：post と article をまとめた一覧。年ごとに新しい順に並べる（[ADR 0033](adr/0033-統合一覧とRSS.md)）。同じ日付の記事は、ファイル名から取った鍵（UUIDv7 か、ファイル名）の降順に並べる。UUIDv7 なら、後から作ったものが先になる（[ADR 0058](adr/0058-UUIDv7のファイル名とURL.md)、[0059](adr/0059-articleのslugと並べる順の鍵.md)）。

## CLI

```
sqlite-cms init [SITE_DIR] [--title <TITLE>] [--force]
                                               -- 記事リポジトリに必要なファイルを作る（ADR 0016、0027）
sqlite-cms new <post|article|page> [SLUG] [SITE_DIR] [--title <TITLE>] [--date <YYYY-MM-DD>]
                                               -- 記事の雛形を作る（ADR 0015、0020）
sqlite-cms serve  [SITE_DIR] [--port <PORT>] [--no-reload]
                                               -- 手元でプレビューする（記事の変更を自動で反映する）
sqlite-cms build  [SITE_DIR] [--out <DIR>]     -- 配信用のディレクトリに書き出す
sqlite-cms deploy [SITE_DIR]                   -- Cloudflare Workers に公開する
```

`SITE_DIR` の既定はカレントディレクトリである。

## 公開

`sqlite-cms deploy` は、`site.toml` の `[deploy] target` で選んだ公開先に公開する（[ADR 0030](adr/0030-GitHubPagesとrsyncへの公開.md)）。

| `target` | 公開の方法 |
|---|---|
| `cloudflare`（省略したとき） | Cloudflare Workers の静的アセット配信（下記） |
| `github-pages` | 記事リポジトリの `gh-pages` ブランチ（`branch`）に、リモート `origin`（`remote`）を通して、公開用の一式だけのコミットを強制的に push する。作業ツリー、インデックス、手元のブランチには触れない。`.nojekyll` と、`cname` を書いたときは `CNAME` を置く |
| `rsync` | `destination` に `rsync -rlptz --delete` で送る。送り先が空か、目印の `.sqlite-cms` があるときだけ送る |

サイトをドメインの直下でない場所（GitHub Pages のプロジェクトのページなど）に置くときは、`site.toml` の `base_path` を指定する。
CLI は SPA の `index.html` のアセットのパスを `base_path` から始まる形に書き換え、`<meta name="sqlite-cms-base">` で SPA に伝える。
SPA はルータ、DB の取得、本文のサイト内のリンクと画像のパスに `base_path` を付ける。
`serve` も `base_path` の下で配信する。
Cloudflare では `base_path` を使えない。
SPA のフォールバックの設定がない配信先のため、`index.html` と同じ中身の `404.html` を置く。

### Cloudflare Workers

Cloudflare Workers の静的アセット配信に公開する。
`sqlite-cms deploy` が Cloudflare の API を直接呼び、wrangler も Node も使わない（[ADR 0011](adr/0011-CLIによる管理とSPAの埋め込み.md)）。
認証情報は環境変数 `CLOUDFLARE_API_TOKEN` と `CLOUDFLARE_ACCOUNT_ID` で渡し、公開先の Worker 名は `site.toml` の `[deploy] worker` で指定する。
環境変数は記事リポジトリの `.env` にも書ける。両方あれば環境変数を優先する。`init` は見本の `.env.example` を作り、`.gitignore` に `.env` を書く（[ADR 0027](adr/0027-envファイル.md)）。
API トークンに要る権限は、アカウントの「Workers スクリプト：編集」（Workers Scripts Write）だけである。

コンテンツリポジトリの CI は、リリースから `sqlite-cms` のバイナリを取得して `sqlite-cms deploy` を実行する。
このワークフローの雛形を `example/.github/workflows/deploy.yml`（Cloudflare）と `example/.github/workflows/deploy-github-pages.yml`（GitHub Pages）に置く。

## 配布

`v*` のタグを push すると、このリポジトリの CI が SPA を埋め込んだバイナリをビルドし、GitHub Release に添付する。
利用者はこのバイナリを使う。

## 未決事項

次の項目は、[ADR 0031](adr/0031-全文検索.md)、[0033](adr/0033-統合一覧とRSS.md)、[0034](adr/0034-serveの自動反映.md) で対応した：全文検索（[0031](adr/0031-全文検索.md)）、統合一覧と RSS（[0033](adr/0033-統合一覧とRSS.md)）、`serve` の自動反映（[0034](adr/0034-serveの自動反映.md)）。

- golem のプレーンテキスト出力を記事ソースに取り込む経路（`.txt` の記事として受け入れる案を作ったが、golem の仕様が固まるまで保留した）
- X（Twitter）などに URL を貼ったときのカード。SPA の `index.html` はタイトルが空で OGP の meta もなく、JavaScript を実行しない X のクローラにはサイト名も説明も見えない。`build` が `site.toml` の `title` と `description`（記事のページなら記事の題名と要約）を HTML に書き込む方法が考えられる。ページごとに HTML を作る案（0035）を作って保留し、のちに画像なしの OGP をページごとの HTML に入れる形（[0061](adr/0061-ページごとのOGP.md)）を試作したが、採らなかった（下の「破棄した ADR」）
- Linux x86_64 と macOS arm64 以外のバイナリの配布
- 利用者がコードの色分けの言語を増やす方法。Shiki の言語はすべて使える（[ADR 0067](adr/0067-more-highlight-languages.md)）が、Shiki にない言語は、SPA がバイナリに埋め込まれているので、記事リポジトリの側からは足せない。案は次のとおりで、どれもまだ決めていない
  - 記事リポジトリに TextMate の文法（JSON）を置き、CLI が配信して SPA が読み込む（`site.toml` で言語名と別名を指定する）
  - CDN から読み込む（閲覧のときにほかのサイトと通信するので、[ADR 0028](adr/0028-リンクカードの画像.md) の方針に反する）

## 古い形の ADR

[0063](adr/0063-loose-list-paragraph-spacing.md) より前の ADR は、日本語のファイル名と、`## 状態` の節の古い形で書いてある（[ADR 0064](adr/0064-align-adr-conventions-with-global-rules.md)）。
コミットした ADR は、ステータスの行のほかは書き換えられない（adr-guard が拒む。ステータスの行の変更と、ステータスの行がなかった ADR への追加は `--allow-status` で許す。[ADR 0069](adr/0069-adr-guard-0-5-and-allow-status.md)、[0072](adr/0072-adr-guard-0-8-and-status-lines.md)）ので、名前も形もそのまま残す。
CI は adr-guard v0.14.0 で ADR を検査する（[ADR 0079](adr/0079-update-adr-guard-to-v0.14.0.md)）。
ADR はステータスの行をちょうど 1 つ持たなければならない（adr-guard 0.7.0 から）ので、古い形の ADR にも、題名の行の次にステータスの行を足した（[ADR 0072](adr/0072-adr-guard-0-8-and-status-lines.md)）。
ステータスの行は、ほかの ADR と同じく、行頭が `Status:` の新しい形に移した（[ADR 0078](adr/0078-adr-guard-0-13-1-and-canonical-status-lines.md)）。
今のステータスは、この行にある。状態の節は書いたときのまま残っていて、書き方が今のステータスと違うものは、次のとおりに読む。

- [0001](adr/0001-記事フォーマットとSQLite生成.md) から [0037](adr/0037-robots.txtとサイトマップ.md) の「採用。」は、採択と同じ意味である（ステータスの行は `Status: accepted`）。
- [0038](adr/0038-表示の速さの改善.md) から [0060](adr/0060-記事のカテゴリ.md) と [0062](adr/0062-開発サーバーのDBの書き出し直し.md) は、状態の節が「提案。」のままだが、実装してリリースしたので採択である（ステータスの行は `Status: accepted`）。
- [0061](adr/0061-ページごとのOGP.md) の「破棄。」は、破棄である（ステータスの行は `Status: discarded`。下の「破棄した ADR」）。

古い形の ADR の多くは、後の ADR で一部を改めている。その記録は、改めた側（とときに改められた側）の状態の節にあり、ステータスの行には書いていない（`superseded` にしていない）。

## 破棄した ADR

案を作ったが採らなかった ADR の経緯と理由を、ここに書く（[ADR 0064](adr/0064-align-adr-conventions-with-global-rules.md)）。破棄した ADR は、ステータスを「破棄」にして残す。
0032 と 0035 は、[ADR 0036](adr/0036-機能の統合.md) の統合のときに取り下げ、ファイルは作らなかった。番号は使い直さない。

### 0032 プレーンテキストの記事

golem のプレーンテキスト出力を、`.txt` の記事として取り込む案を作った（[ADR 0036](adr/0036-機能の統合.md) と同じときに作り、統合に入れなかった）。
golem の仕様が固まっていないので、取り込む形式を決めるのは早いと判断し、取り下げた。
上の「未決事項」に残している。

### 0035 ページごとの HTML と OGP

X などのカードのために、ページごとに HTML を作る案を作った（[ADR 0036](adr/0036-機能の統合.md) と同じときに作り、統合に入れなかった）。
ページごとに HTML を作ると、生成するファイルが記事の数だけ増えるので、取り下げてほかの方法を考えることにした。
上の「未決事項」に残している。

### [0061](adr/0061-ページごとのOGP.md) ページごとの OGP

0035 の案を、画像なしの OGP（`twitter:card` は `summary`）で試作した。
ビルドのときに、トップ、post、article、カテゴリ、自己紹介のページごとに `index.html` の写しを作り、`<title>`、`description`、`og:type`、`og:site_name`、`og:title`、`og:description`、`og:url`、`twitter:card` を入れて、`/<パス>.html` に置く形である。
手元のテスト、E2E、Lighthouse、Core Web Vitals は通ったが、試作を見て採らないと決めた。試作で見えた問題は次のとおり。

- 説明に使う本文の書き出しが、文中のコード（`` `<ruby>` `` など）を取り除くので、文が欠ける（RSS の要約も同じ）。
- post の説明が、HTML（本文の書き出し）と、SPA が開いた後に入れるもの（サイトの説明）で食い違う。
- ページの数だけ HTML が増える（見本で 19 ページ、1 ページあたり gzip 後で約 5 KB）。
- rsync の送り先では、サーバーに `.html` を探す設定（nginx の `try_files $uri $uri.html …` など）が要る。
- Cloudflare が `/<パス>` に `/<パス>.html` を返すことと、各サービスでの表示は、公開して確かめていない。

試作のブランチは破棄した。ページごとの OGP が要るようになったら、記事ごとの画像（`og:image`）かサイト全体の既定の画像を使うか、説明の書き出しで文中のコードを残すこと、SPA の meta description を HTML と同じ規則にそろえることを考える。

## 文書変更時の CI

[CI](../.github/workflows/ci.yml) は、README、CONTRIBUTING、調査などの文書だけを更新したときにビルドとテストを省く。差分と ADR・記録の検査は続ける。
