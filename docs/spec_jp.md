# QuickMarkPDF 仕様書

## 1. アプリ概要

- **名称**: QuickMarkPDF
- **目的**: 無料、広告無し、寄付無し、課金無し。シンプルなPDFページ編集ツール（分割・結合・並べ替え・回転・画像/PDF書き出し）。おまけでMarkdown（Mermaid図・数式対応）のPDF書き出しにも対応する
- **対象OS**: Windows 10 / 11 (64-bit)
- **実装**: C++17 (MinGW-w64) + WebView2 + HTML/CSS/バニラJS
- **配布形態**: GitHub Releases の ZIP（フラット構成）
- **表示言語**: 日本語 / English（メニューバー右端のボタンで切替、`localStorage`とレジストリに永続化）
- **バージョン**: v5.1.0

製品として出荷されるのは`src/app/`（C++17 + WebView2版）である。`proto/prototype/`（PySide6版）は開発中の挙動評価のための試作・評価用プロトタイプであり、製品として配布されない。

## 2. アーキテクチャ

```text
[HTML/CSS/JS (WebView2)]  ←WebMessage(JSON)→  [webview_main.cpp]  ←直接呼出→  [engine.cpp (PdfManager)]
```

- `engine.cpp` (`PdfManager`): PDFの読み込み・回転・削除・並べ替え・Undo・保存・切り出し・画像書き出し・テキスト抽出を担当。GUI非依存で、CLI版・自動テストからも同じAPIを呼ぶ
- `pdf_backend.cpp`: PDFiumを使ったページ描画・編集のラッパー
- `image_io.cpp`: PNG書き出し（自前実装）とJPEG書き出し（Windows Imaging Component経由）
- `webview_main.cpp`: Win32ウィンドウ生成、WebView2初期化、JSONメッセージの受け渡し、`IFileDialog`/`GetOpenFileNameW`/`GetSaveFileNameW`によるファイル選択・保存ダイアログ
- フロントエンド: フレームワーク非依存。`bundle_html.py`で1枚のHTMLへバンドルし、その際にMermaid/MathJaxの`<script>`タグとMathJax設定を注入する。バンドル済みHTMLとMermaid.js/MathJaxは、ビルド時に`QuickMarkPDF.exe`へ`RCDATA`リソースとして埋め込まれ、仮想オリジン（`https://appassets.quickmarkpdf.local/`）宛のリクエストに`WebResourceRequested`ハンドラが応答する形で提供される -- 実行時に`index.html`/`vendor/`をexeの隣に置く必要はない

## 3. 画面構成

| 領域 | 内容 |
| --- | --- |
| メニューバー | 「設定」（環境設定）、「ヘルプ」（使い方・バージョン情報） |
| メインツールバー | 開く／PDF切り出し／画像出力／右90°／左90°／180°／保存 |
| サムネイルサイズツールバー | サムネイル表示サイズの小・中・大切り替え |
| サムネイルパネル（左） | ページ一覧。ファイル名タグ・ページ番号（編集後の位置／元ファイル内番号）を表示 |
| プレビュー（右） | 選択ページの拡大表示。ホイールでズームまたはスクロール（環境設定で切替）、右ドラッグでパンまたはズーム。Ctrl+ホイールによるUI全体の拡大縮小は抑止され、PDFプレビュー領域上でのみPDFズームが動作する。右ドラッグでパン移動した後はマウスボタンを離しても右クリックメニューは表示されず、移動のない短いクリック（400ms未満）の時のみ右クリックメニューを表示する。既定では左ドラッグでテキスト選択・コピー、右クリックメニューから「範囲選択（画像切り出し）に切り替え」を選ぶと左ドラッグがクロップ範囲選択になる（ページを開き直すたびテキスト選択優先に戻る） |
| Markdownワークスペース | .mdファイルを開いた際に表示される、PDFワークスペースと排他のプレビュー領域 |
| ステータスバー | 直近の操作結果・進捗メッセージ |

## 4. 機能一覧

| # | 機能 | 説明 |
| --- | --- | --- |
| 1 | PDFを開く | 複数PDFの同時読み込み・連結表示。ファイルダイアログ、またはエクスプローラーからのドラッグ&ドロップ（読み込み済みかどうかによらず可能）。パスワード保護PDFは3回まで再試行。重複ファイルは検出してスキップ |
| 2 | Markdownを開く | .md/.markdownファイルを開き（ファイルダイアログまたはドラッグ&ドロップ）、Markdownプレビューモードに切り替える。PDF+Markdownの混在選択は警告して拒否。2MB以上の大容量ファイルは先頭5,000行を瞬時読み込みし、下部の「続きを読み込む」ボタンから逐次追加読み込みを行う |
| 3 | ページ選択 | クリック（単一）／Ctrl+クリック（複数）／Shift+クリック（範囲） |
| 4 | 並べ替え | サムネイルのドラッグ&ドロップ。複数ファイルをまたいだ移動も可能 |
| 5 | 回転 | 右90°／左90°／180°、複数選択可、右クリックメニューからも操作可 |
| 6 | 削除 | 選択ページを削除 |
| 7 | 元に戻す | 直前の編集操作（回転・削除・並べ替え）を1段階取り消し |
| 8 | PDF切り出し | 選択ページのみを新規PDFとして保存（元ファイル・Undo履歴に影響しない） |
| 9 | 画像出力 | PNG/JPEG、DPI（72/150/300/カスタム）、JPEG品質、出力範囲（全体/選択ページ）、クロップ範囲を指定して書き出し |
| 10 | 保存 | 単一ファイルのみ開いている場合は上書き保存／名前を付けて保存を選択可能。**複数ファイルを同時に開いている場合は上書き保存できず、常に名前を付けて保存になり、開いている全ファイルのページが1つの新規PDFへ連結して書き出される**（元ファイルは変更されない）。判定は`PdfManager::can_overwrite_source()`（全ページのsource_pathが同一かどうか）で行う |
| 11 | サムネイルサイズ切替 | 小（80px）／中（120px）／大（200px） |
| 12 | プレビュー操作 | 環境設定でホイールによるズーム（既定）と右ドラッグによるパン、またはホイールによるスクロールと右ドラッグによるズームを選べる。ブラウザー標準のズームキー（Ctrl++、Ctrl+-など）は無効で、Ctrl+ホイールはPDFプレビュー内だけを拡大・縮小する。手動で設定した表示倍率はページ移動後も維持する |
| 13 | クロップ範囲選択 | プレビュー上を左ドラッグして画像出力用の切り出し範囲を指定 |
| 14 | 未保存変更の確認 | 破棄を伴う操作の前に確認ダイアログを表示 |
| 15 | 右クリックメニュー | 右90°／左90°／180°回転、PDF切り出し、画像を切り出し、ページを削除、このファイルを閉じる。サムネイル・プレビューのどちらを右クリックしても同じ項目が出る（プレビューではこれに加えて「範囲選択（画像切り出し）に切り替え」/「テキスト選択に戻す」も表示）。プレビュー上で右ドラッグによるパンを行った後はメニューを表示せず、移動のない短い右クリック時のみメニューを表示する |
| 16 | キーボードショートカット | Ctrl+O／Delete／Ctrl+Z／Ctrl+S（詳細は7節） |
| 17 | Markdownプレビュー | 見出し・太字/斜体・インラインコード・コードブロック・引用・リスト・リンク・画像・水平線・表（GFM）に対応。許可リストにある一部の生HTMLも表示（8節） |
| 18 | Mermaid図 | ```` ```mermaid ```` フェンスブロックをMermaid.jsでレンダリング |
| 19 | 数式 | `$...$`（インライン）／`$$...$$`（ディスプレイ）記法をMathJaxでレンダリング |
| 20 | MarkdownのPDF書き出し | `ICoreWebView2_7::PrintToPdf`でMarkdownプレビューをPDF化（chrome部分は`@media print`で除外） |
| 21 | 環境設定 | プレビューのマウスホイール操作モード（ズーム/スクロール）を切替、`localStorage`に保存 |
| 22 | テキスト選択・コピー | プレビュー上のPDFテキストを、pdfiumのテキスト抽出APIで取得した行矩形をもとに透明なテキストレイヤーとして重ね、ブラウザ標準のドラッグ選択・Ctrl+Cコピーを可能にする。既定で有効。MathJaxの数式（SVGのベクターパスとして焼き込まれテキストオブジェクトを持たない）やスキャン画像PDF（元からテキストレイヤーを持たない）は選択対象の文字が無く、その部分だけ選択できない |
| 23 | 表示言語切替 | メニューバー右端の「日本語」／「English」ボタンでUI全体（ツールバー・メニュー・モーダル・ステータスメッセージ・ネイティブダイアログ）の言語を切替。JS側は`localStorage`、C++側はレジストリに独立して保存し、`set_language`メッセージで両者を同期する |
| 24 | テキスト抽出 | 右クリックメニューからダイアログを開き、全ページ／ページ番号を指定（例:「1,3,5-8」）／現在プレビュー表示中のページのいずれかを選び、「名前を付けて保存」ダイアログで.txtファイルとして書き出す。テキストは左上から右下へ読む順で抽出する（`PdfBackend::get_text_layout`が返す行矩形を行ごとにグループ化し、左から右へ再連結する）。段落番号・箇条書きマーカーは、元のPDFがそれらを実テキストとして持つ場合に限り保持される |

## 5. WebMessage プロトコル

### JS → native

| type | パラメータ | 説明 |
| --- | --- | --- |
| `open_pdf` | なし | ファイル選択ダイアログを開きPDF/Markdownを読み込む |
| `get_state` | なし | 現在のドキュメント状態を再取得 |
| `render_page` | `page_index`, `width` | 指定ページを指定幅でレンダリングし`page_rendered`で返す |
| `get_text_layout` | `page_index` | 指定ページの選択可能なテキスト（行矩形＋文字列）を取得し`text_layout`で返す |
| `reorder_pages` | `order` | ページの新しい並び順を適用 |
| `rotate_pages` | `indices`, `degrees` | 指定ページを回転 |
| `delete_pages` | `indices` | 指定ページを削除 |
| `undo_edit` | なし | 直前の編集を取り消す |
| `close_document` | `path` | 指定ファイルを閉じる |
| `export_images` | `indices`, `dpi`, `fmt`, `jpeg_quality`, `output_dir`, `prefix`、任意の `crop` | 画像として書き出す |
| `get_export_defaults` | `indices` | 画像出力ダイアログの初期値を取得 |
| `browse_export_folder` | なし | 出力先フォルダ選択ダイアログを開く |
| `save_pdf` | なし | 上書き保存（不可の場合は名前を付けて保存） |
| `split_pdf` | `indices` | 選択ページをPDF切り出し |
| `extract_text` | `indices` | 指定ページのテキストを抽出し、.txt保存ダイアログを開く |
| `save_markdown_pdf` | 任意の `output_path` | MarkdownプレビューをPDFへ書き出す。`output_path` を省略すると保存ダイアログ。テストはパスを渡してダイアログを省略できる |
| `get_markdown_chunk` | `start_line`, `count` | 大容量Markdownファイルの指定行以降のテキストを追加取得する |
| `set_language` | `lang`（`"ja"` / `"en"`） | 表示言語を切替。C++側の`g_language`を更新しレジストリへ保存する |

### native → JS

| type | パラメータ | 説明 |
| --- | --- | --- |
| `pdf_opened` | `loaded_files`, `failed_files` | PDF読み込み結果 |
| `markdown_opened` | `path`, `content`, 任意で `is_large`, `total_lines`, `loaded_lines`, `has_more`, `file_size` | Markdownファイルの読み込み完了、本文（大容量時は先頭チャンク）を送信 |
| `markdown_chunk` | `content`, `loaded_lines`, `has_more` | 要求されたMarkdownチャンクの読み込み結果 |
| `page_rendered` | `page_index`, 画像データ | ページの描画結果 |
| `text_layout` | `page_index`, `page_width_pt`, `page_height_pt`, `runs`（各`x0`/`y0`/`x1`/`y1`/`text`） | ページのテキストレイヤー用データ。`runs`はPDFポイント単位・左上原点の行矩形一覧 |
| `document_state` | ページ一覧・選択状態など | ドキュメント状態の再送信（各操作の後に送られる） |
| `backend_status` | `message` | バックエンド接続状況の通知 |
| `export_defaults` | `output_dir` 等 | 画像出力ダイアログの初期値 |
| `folder_picked` | `path` | フォルダ選択ダイアログの結果 |
| `status` | メッセージ文字列 | ステータスバー表示用の短いメッセージ |

## 6. 処理フロー

1. 起動時、コマンドライン引数にPDF/Markdownパスがあれば自動的に開く
2. ユーザー操作（ボタン/ショートカット/右クリック）→ WebMessage送信 → `webview_main.cpp`が`PdfManager`を呼び出し → 結果を`document_state`等で返す → `app.js`がDOMを更新
3. 画像出力・PDF切り出しはファイルI/Oを伴うため、完了後にステータスバーへ結果件数を表示する

## 7. キーボードショートカット

| キー | 動作 |
| --- | --- |
| `Ctrl+O` | ファイルを開く |
| `Delete` | 選択ページを削除 |
| `Ctrl+Z` | 元に戻す |
| `Ctrl+S` | 上書き保存 |
| `↑` / `↓`（サムネイルパネルにフォーカス時） | 前後のページを選択 |

## 8. 出力フォーマット仕様

- **PDF切り出し**: 選択ページのみを含む新規PDF（元のページ順を維持）
- **画像出力（PNG）**: 自前のPNGエンコーダで書き出し。可逆・無圧縮相当
- **画像出力（JPEG）**: Windows Imaging Component経由でエンコード。品質60〜100を指定可能
- **MarkdownのPDF書き出し**: WebView2の`PrintToPdf`によるA4相当のページ出力。ツールバー等のUI要素は`@media print`で除外される

### Markdown内のHTML

Markdownファイルに書かれたHTMLは、そのまま画面に渡しません。すべてのタグを解析し、許可リストと照合して、アプリが作り直します。許可リストにないものは破棄します（文字としても表示されません）。

| 表示するもの | 要素（属性） |
| --- | --- |
| 文字の装飾 | `b` `strong` `i` `em` `u` `s` `strike` `del` `ins` `mark` `small` `sub` `sup` `kbd` `code` `tt` `samp` `var` `cite` `q` `dfn` `span` `wbr` `br`、`abbr`（`title`）、`ruby` `rt` `rp` |
| リンク・画像 | `a`（`href`: http・https・mailto・`#…` のみ、`title`）、`img`（`src`: http・https・base64の`data:image/png|jpeg|gif|webp`のみ、`alt` `title` `width` `height` `align`） |
| 文章の構造 | `p` `div` `center` `h1`〜`h6` `hr` `blockquote` `pre` `ul` `ol`（`start`） `li` `dl` `dt` `dd` `details`（`open`） `summary` `figure` `figcaption`（`align` は left/right/center。要素によって有効） |
| 表 | `table` `caption` `thead` `tbody` `tfoot` `tr` `th` `td`（`colspan` `rowspan` `align`） |

- タグの間にあるMarkdownは、これまでどおり変換されます（`<div align="center">` … `</div>`、`<details>`、`<table>` など）。`p` と `center` は `div` として出力します。
- **中身ごと破棄**（同じ段落の中にある対応する閉じタグまで。閉じタグがなければ、その開きタグだけ）: `script` `style` `iframe` `frame` `frameset` `object` `embed` `applet` `template` `noscript` `noembed` `noframes` `textarea` `title` `head` `select` `svg` `math` `canvas` `audio` `video` `xmp`。
- **タグだけ破棄**（中の文字は残る）: 上記以外の、許可リストにない要素すべて（`font`、`form`、`input`、`button`、`label`、`marquee`、`picture`、`source`、`link`、`meta`、`base`、`html`、`body` など）。
- **属性の破棄**: 許可リストにないもの。特に `class`、`style`、`id`、`name`、`on…`（イベント）、`target`、`rel`。リンクには常に `target="_blank" rel="noopener noreferrer"` が付きます。`href` が許可されないリンクは `<a>` を外して文字だけ残し、`src` が許可されない画像は表示しません。
- HTMLコメント `<!-- … -->`、`<!DOCTYPE>`、`<?…?>`、`<![CDATA[…]]>` は取り除かれます。タグの形をしているが文法に合わないものも取り除かれます。
- 文字のまま残るもの: `<` の直後が空白・数字・`=` のもの（`1 < 2`、`a <= b`）、コードブロック・インラインコード・数式 `$…$` の中。タグに見える文字はタグとして読まれます。`a<x>c` は `ac` になり（未対応のタグ `<x>` は消えます）、`a<b>c` は段落の残りが太字になります。`a &lt; b` か `a < b` と書くか、インラインコードで囲んでください。
- 入れ子は自動で対応づけ（閉じていない要素は閉じ、対応のない閉じタグは無視）、20段までに制限します。

## 9. パフォーマンス

### サムネイルの遅延読込み

ドキュメントを開いた瞬間にサムネイルの`render_page`リクエストを全ページ分一斉送信することはしない。C++側は`render_page`メッセージをUIスレッド上で1件ずつ同期処理するため（下記「並列化設計」参照）、開いた瞬間に全ページ分をリクエストすると、プレビュー自体、およびその後の各サムネイルの表示が、ページ数にほぼ比例して遅延してしまう。代わりにプレビューを先にリクエストし、サムネイルはサムネイルパネル内で実際に画面内へスクロールで入ったものだけを`IntersectionObserver`（`app.js`の`ensureThumbObserver`、`rootMargin`は400px）で都度リクエストする。

### 並列化設計

現状、ページ描画・書き出しは同期的に処理する。大量ページの並列レンダリングは未実装。

### プレビューの動的解像度

手動で拡大・縮小するまでは、選択したページを表示領域の幅に合わせる。拡大・縮小後は用紙サイズが異なるページに移動しても、PDFの1ポイントあたりの表示ピクセル数を維持する。すべてのページを閉じると、次に開くPDFは幅合わせで表示する。

プレビューはページ選択直後にまず900px幅（`PREVIEW_RENDER_WIDTH`）で素早く表示し、その後ズーム操作が250ms止まったタイミングで、実際の表示ピクセル数（natural幅×ズーム倍率×`devicePixelRatio`、上限4000px）に合わせて`render_page`を再リクエストして高解像度の画像に差し替える（`app.js`の`scheduleHighResPreviewRerender`）。ホイール/ドラッグ中に都度レンダリングしないためのデバウンス処理であり、テキストレイヤーの矩形はPDFポイント座標のまま保持し、解像度変更時は`#text-layer`の`transform: scale`を再計算するだけで済む（座標の再取得は不要）。

### キャッシュ

`PdfBackend`は直近使用したソースドキュメントを最大4件（パス＋パスワード単位）開いたまま保持し、`render_page`/`inspect`の呼び出しのたびにファイルの再読込・xref再パースを行わないようにしている。`PdfBackend::save()`は書き込み成功直後に出力先パスのキャッシュを破棄するため、上書き保存後は必ず次回描画に反映される。

## 10. 今後の実装予定

- Markdown のネストしたリストへの対応
- 大量ページの並列描画・書き出し
- 製品級の CLI（現状の `QuickMarkPDF_cli.exe` はページモデルのデモ）
- GitHub Release の公開（v3.3.1 は未タグ。v1.1.0 は公開済み）
