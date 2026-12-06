# GitHub Copilot（エージェントモード）に渡すプロンプト：live-explain スキルの再生成（Node.js 版）

以下の「---」から下を、そのまま Copilot Chat（Agent モード）か Copilot CLI に貼ってください。
`<出力先>` だけ、最初に書き換えてください（例：リポジトリなら `.github/skills/live-explain`、個人用なら `~/.copilot/skills/live-explain`）。

使う PC に必要なもの：
- **Node.js 16.0 以上**（これが最低条件。入れられるなら最新の LTS の 22 か 24 を推奨。16〜20 はすでにサポート終了）
- Chrome か Edge（Windows には Edge が最初から入っている）
- gcc は不要。Python は任意（入っていれば Python コードを行ごとに追える）

Node.js を入れられない PC では、PowerShell 5.1 版のプロンプト（copilot-prompt-live-explain-powershell.md）を使ってください。両方を同じ場所に入れないでください（スキル名が同じ）。

---

あなたは Agent Skill「live-explain」をゼロから作り直します。完成するまで止まらず、最後に「受け入れテスト」をすべて通してください。質問は、どうしても決められないときだけにしてください。

出力先：`<出力先>`（ここに下の構成でファイルを作る）

参考：もし `~/.claude/skills/live-explain/` が読めるなら、それが元のスキルです。読んで構成・挙動を合わせてください（そのままコピーではなく、Copilot で動くように下の「Copilot 向けの変更」と「動かす環境」を入れる）。読めなければ、このプロンプトだけを仕様として作ってください。

### 動かす環境（必ず守る）

- 必須は **Node.js 16.0 以上** と **Chrome か Edge** だけ。npm パッケージも使わない（Node の標準モジュールのみ）
- 古い Node でも動くよう、スキルのスクリプト（live.mjs・ctypes.mjs・完成例の trace.mjs）では Node 16.0 より後に入った機能を使わない。使わないもの：`Array.prototype.at`（16.6）、`Object.hasOwn`（16.9）、`structuredClone`（17）、`Array.prototype.findLast`（18）、グローバルの `fetch`・`WebSocket`（18・22）、`node:test`（18）、`util.parseArgs`（18.3）、`fs.cpSync`（16.7）、`import ... with { type: 'json' }`。JSON は `JSON.parse(fs.readFileSync(...))` で読む
- live.mjs の先頭で `process.versions.node`（テスト用に環境変数 `LIVE_TEST_NODE_VERSION` があればそちら）を見て、16 未満なら「Node.js 16 以上が必要（今は vX）。新しい LTS を入れるか、PowerShell 版のスキルを使う」と出して終了コード 1 で止める
- **gcc・clang などの C コンパイラは使わない**（使う PC に入っていない）。C のコードも Node で値を出す（手順2のやり方）
- **Python は任意**。入っていれば pytrace で Python を追える。入っていなくてもスキルのほかの機能はすべて動き、受け入れテストも Python なしで通ること
- 元のスキルの C の完成例（trace.c）と Python の複数ファイルの完成例は、下の「9. 完成例」のとおり Node で動く形に置き換える

## 1. スキルの目的

コード・数式・アルゴリズム・仕組みの説明を、文章ではなく **ステップを進めると値が変わっていく1ファイルの HTML** で出すスキル。画面は必ず4欄：

| 欄 | 中身 | 学ぶ人が得るもの |
|---|---|---|
| ① 動く図 | 状態を絵にしたもの（積み木・グラフ・状態遷移・タイムライン・シーケンス図） | 全体のイメージ |
| ② コード | 実物のコードを1文字も変えずに貼り、今の行に ▶、行の下に値の注記。複数ファイルならタブ切り替え、見出しに今のファイルと行 | 図とコードの対応 |
| ③ 数式 | 記号 → 代入 → 結果 の3段 | 式の中で値がどう入れ替わるか |
| ④ 変遷表 | 行＝ステップ、列＝変数。変わったセルを強調。行クリックでそのステップへ | 時間を通した変化 |

同じ項（変数）は4欄すべてで同じ色になり、マウスを乗せると4欄で一緒に光る。

最重要の原則：**図や表に出す数値は、実際にコードを実行した結果だけを使う。暗算した値は使わない。** HTML は手で書かず、仕様ファイル（JS）を書いて `scripts/live.mjs build` で生成する。build は全ステップを検査し、欄の抜けや値の食い違いがあれば何も書き出さない。

## 2. ファイル構成

```
live-explain/
  SKILL.md
  assets/engine.html          … 4欄を描くエンジン（仕様を埋め込む先のテンプレート）
  scripts/live.mjs            … build / check / shot / pytrace（Node 16.0+、npm 依存なし）
  scripts/ctypes.mjs          … C の整数型を Node で再現する小さな関数集（手順2）
  scripts/pytrace.py          … Python の行ごとトレーサー（標準ライブラリのみ。Python があるときだけ使う）
  references/spec.md          … 仕様ファイルの全フィールド・テンプレート記法・検査項目
  references/figures.md       … ① の図の描き方、補助関数 h、内容ごとの図の型
  references/c-in-node.md     … C の計算を Node で再現するときの決まり（型・昇格・シフト・切り捨て）
  examples/moving-average/    … 1ファイル C の完成例（control_task.c, trace.mjs, trace.json, moving-average.js, moving-average.html）
  examples/request-cache/     … 複数ファイル JS の完成例（app.mjs, cache.mjs, db.mjs, trace.mjs, trace.json, request-cache.js, request-cache.html）
```

文書・UI・エラーメッセージはすべて日本語。エラーメッセージは「何が悪いか → どう直すか」の形にする。

## 3. SKILL.md

frontmatter（description はこのまま使う）：

```yaml
---
name: live-explain
description: コード・数式・アルゴリズム・仕組みの説明を、毎回「動かせる HTML」で出すスキル。画面は必ず4欄（① 動く図 ② 実物のコードと今の行 ③ 数式の記号→代入→結果 ④ ステップごとの値の変遷表）で、値は実際にコードを実行して得る。「わからない」「説明して」「解説して」「なぜ」「どう動く」「仕組み」「図で」「動かして」「この式の意味」「explain」「how does this work」と言われたとき、コード片や数式について質問されたとき、「live-explain で」と名前を出されたときに使う。C・JS・Python、複数ファイルにまたがる処理の流れ、非同期・イベントループにも使う。名前を出されなくても、何かを理解したい意図があれば使う。
---
```

本文に書くこと（命令形ではなく「〜する」で、各手順に完了条件を付ける）：

**HTML にしないとき**：ユーザーが「テキストで」「文章で」「HTML なし」「短く」と言った／説明するものがない（作業依頼、はい・いいえの確認）。作業と説明が混ざった依頼（「なぜ落ちる？直して」）は、作業を済ませてから原因の説明をこのスキルで作る。

**出力フォルダ `<work>`**：作業ディレクトリ直下の `live-explain/`。ただし作業ディレクトリがスキル・設定のフォルダの中なら `~/live-explain-work/`。仕様とトレースは `<work>/_src/<slug>.js`・`<work>/_src/<slug>-trace.*`、出力は `<work>/<slug>.html`。slug は英小文字ケバブケース。

**手順1 追うものを決めて1行で宣言する**：説明するコード（実物）、追う変数 3〜6個、ステップ 3〜12個（質問が複数・複数ファイルなら20個ほどまで、40超で WARN）、出来事 最低1つ。
- 出来事＝なぜそう書かれているかが分かる瞬間（ノイズ、境界値、負の値、オーバーフロー、分岐の切り替わり、タイムアウト、競合）
- 質問が複数なら質問ごとに出来事を1つ入れ、tryThis にも質問ごとの見どころを書く
- コードがない概念（優先度逆転、セマフォ、指数移動平均）は20行程度の最小モデルコードを書き、② の見出しに「モデル」と付ける
- 同じ行を同じ理由で通る回はまとめる（出来事とその前後は残す）
- 宣言例：「`sum[LEFT] += …` の1行を10ステップ追います。5回目にノイズ 480 を入れます」

**手順2 トレースを実行して作る**：
- C：コンパイラは使わない。`scripts/ctypes.mjs` を使い、C と同じ型の計算を Node のトレース用スクリプト（`<work>/_src/<slug>-trace.mjs`）で再現して JSON を出す。決まりは `references/c-in-node.md`。traceFrom に「C の型を ctypes.mjs で再現して Node で実行」と書き、実機・実コンパイラで確かめるべき点（処理系定義の動作、未定義動作の近く）があれば checkPoints に書く
- JS：node で実行
- Python：Python があれば `node <スキル>/scripts/live.mjs pytrace <script.py> --watch 変数,... --out <work>/_src/<slug>-trace.json`。Python がなければ、ユーザーに「Python があれば実物を追える」と伝えたうえで、追う部分だけを Node に移して実行する。移したことと、移したときに意味が変わりうる点（`//` の切り捨て方向、任意精度の int、dict の順序など）を simplifications と checkPoints に書く。② には元の Python コードを貼る
- RTOS の API はスタブで順序だけ再現し、simplifications に書く
- 本体が手元にない関数は仮の実装で動かし、仮であることを図・simplifications に、確かめる点を checkPoints に書く
- 1回の実行の中で行ごとにステップを分けるときは、その行を実行した時点の値を出す
- 元のままでは起きない状況（「失敗が続いたら？」）は、ユーザーのファイルを変えず `<work>/_src/<slug>-whatif.*` を作って実行（Python なら `--root <プロジェクト>`）。本文と simplifications に書く
- 合計・平均・差などの派生値もトレース側で計算して JSON に入れる
- 実行していない振る舞いを書くときは、そう分かる書き方にする

**手順3 仕様ファイルを書く**：完成例（1ファイルなら moving-average.js、複数ファイルなら request-cache.js）をコピーして書き換える。code.lines は1文字も変えない／複数ファイルは code.files と各ステップの file（name は実ファイル名だけ）／codeTerms と ③ の `[[項]]` に共通の項を1つ以上／③ の数字は必ず `{{キー}}`／columns は7個まで／vals はトレース JSON をそのまま写し、値がなければ `'—'`／text は1ステップ1アイデア1〜2文／例えや誇張は simplifications／drawFigure は引数 s と h だけから描く。

**手順4 ビルドして検査**：`node <スキル>/scripts/live.mjs build <work>/_src/<slug>.js --source <元ソース>`（複数ファイルなら --source を複数）。会話に貼られただけのコードは `<work>/_src/<slug>-source.*` に保存して渡す。完了条件は `✓ OK` で WARN なし（残すなら理由を言える）。検査は形と埋まりだけで、意味の正しさは手順5で見る。

**手順5 画像で目視**：`node <スキル>/scripts/live.mjs shot <work>/<slug>.html --step all`。PNG は一時フォルダ（`<OS の temp>/live-explain-shots/<slug>/`）。最初・出来事・最後を見て、文字の欠け・重なり、① と ③ の値の一致、④ の値が ② の今の行の時点として正しいか、出来事の前後で変化が見えるかを確かめる。

**手順6 渡す**：HTML を開く方法を伝え、会話には「結論1行」「最初に押すもの（次へを3回で出来事、など）」「試してみようを1つ」だけ書く。仕組みを本文で書き直さない。検査で確かめられなかったことがあれば一言添える。

### Copilot 向けの変更（元のスキルとの違い）

- 手順5：画像を自分で見られない環境では、PNG のパスをユーザーに示し、目視の観点を箇条書きで渡す。見られるなら自分で見る
- 手順6：「ブラウザペインで開く」ではなく、VS Code なら Simple Browser（`Simple Browser: Show` に `file:///…`）か、既定のブラウザで開く（Windows `start`、macOS `open`、Linux `xdg-open`）。HTML は1ファイルで完結しているのでダブルクリックでも動く
- `show_widget` など Claude 固有のツールへの言及は入れない
- スキル内のファイルを指すときは、SKILL.md のあるフォルダからの相対パスで書く

## 4. 仕様ファイルの形式（references/spec.md に全部書く）

仕様ファイルは `const EXPLAIN = { ... };` を1つ定義する JS。

| フィールド | 必須 | 中身 |
|---|---|---|
| title | ○ | 見出し |
| takeaway | ○ | 結論1行 |
| traceFrom | ○ | 値をどう得たか（実行したプログラムとコマンド）。8文字以上 |
| terms | ○ | `{ id: { sym, label } }`。定義順に6色を割り当てる |
| code.lines | ○※ | 1ファイルのとき。実物のコード行の配列 |
| code.files | ○※ | 複数ファイル：`[{ id, name, start?, lines }]`。② にタブ、④ に「場所（ファイル名:行）」列が自動で増える |
| code.start / code.file | | 表示用の開始行番号／② の見出し（モデルなら「モデル」） |
| codeTerms | ○ | `{ 項id: 'コード中の文字列' }`（配列も可）。長い文字列を優先して色付け。識別子の途中に含まれるだけ（`get_user` の中の `user`）は数えない |
| notes | | `{ 行番号: 'テンプレート' }`。今の行の下に注記。複数ファイルは `'ファイルid:行番号'` |
| formulas | ○ | `{ 名前: { symbolic, substituted, result } }` |
| columns | ○ | `[{ key, label, term? }]`。7個まで |
| steps | ○ | 3個以上 |
| drawFigure(el, s, h) | ○ | ① を描く関数 |
| tryThis | ○ | 2つ以上。どのステップで何を見るか |
| simplifications | ○ | 1つ以上。なければ「なし（実コードどおり）」 |
| checkPoints | ○ | 1つ以上 |
| autoMs | | 自動再生の間隔（既定 1400ms） |

steps の要素：title ○、text ○、file（複数ファイル時）、line ○（1始まり）、formula ○、vals ○（columns の全キーとテンプレートで使う全キー。値なしは `'—'`。表に出さないキーも可）、visited（通った行。配列か `{ファイルid: [行]}`）、msg（h.sequence の矢印 `{from,to,label,kind,term?}`、配列可）、path（通った分岐名。④ に列が出る）、event（出来事名。全体で最低1つ。④ とグラフに印）、note（このステップだけ notes を上書き）。

テンプレート記法（title・text・formulas・notes で使える）：`{{キー}}` は今のステップの vals[キー]（その列や同名の項に色があればその色）、`[[項id]]` は terms[項id].sym を項の色で。

## 5. assets/engine.html

- 1ファイルの HTML。外部 CDN・フォントなどに依存しない（オフラインで動く）
- `<title>/*__TITLE__*/</title>` と、2つ目の `<script>` の先頭に `/*__EXPLAIN__*/` を置く。live.mjs がここを置き換える
- レイアウト：見出し（title）、takeaway、項の凡例、操作ボタン（◀ 戻る／次へ ▶／⟲ 最初から／▶ 自動）、`n / N` のカウンタ、ステップ名と出来事バッジ、ステップの説明文（caption）。その下に ① と ② を横並び、③ と ④ を全幅。最下部に「試してみよう」「簡略化・例えにしたところ」「確かめるポイント」の3枠。キーボードの ←→ でも移動できるとよい
- 要素 id：`title, takeaway, legend, b-prev, b-next, b-reset, b-auto, counter, steptitle, event, caption, fig, code, code-h, tabs, formula, hist, try, simp, checkp`
- ②：コード行は `.cl`、今の行は `.cl.cur` で ▶、visited の行は薄く色付け、今の行の下に notes の注記。codeTerms の文字列に `data-term` を付けて色付け。複数ファイルはタブ（今のファイルのタブに `.tab.on.here`）、見出しに「ファイル名:行」
- ③：3段をそれぞれ `.frow` で（ラベル：記号／代入／結果）。色付きの項には `data-term`
- ④：`<table>`、tbody の各行がステップ。今の行は `tr.cur`。今より先のステップの値は「·」で伏せる（行は見えていてクリックで移れる）。前の行から変わったセルを強調、ただし8割以上の行で変わる列は強調しない。複数ファイルなら「場所」、path があれば「通った分岐」、event があれば「出来事」列を自動で足す
- 色：terms の定義順に6色。CSS 変数で定義し、ライト／ダーク（prefers-color-scheme）で読める色にする。`data-term` の要素にマウスを乗せると、同じ term の要素が4欄すべてで強調される
- URL ハッシュ：`#step=N`（1始まり）でそのステップを開く。移動のたびに `history.replaceState` で更新（埋め込み表示で失敗しても無視）
- `#selftest`：全ステップを順に描いて検査し、結果を `<pre id="selftest-result">{"ok":bool,"steps":N,"errors":[...]}</pre>` として body に足す。検査項目：
  - ① `#fig` が空でない（drawFigure の例外も捕まえてエラーにする）
  - ② `.cl.cur` がある／複数ファイルなら `.tab.on.here` がある
  - ③ `.frow` がちょうど3つ
  - ④ tbody の行数＝ステップ数、`tr.cur` がある
  - 4欄・caption・steptitle の文字に `NaN|undefined|??|{{|[[` がない
  - `#fig` の innerHTML に `NaN|undefined|Infinity` がない
  - 最後から逆順に描き直したとき、4欄の innerHTML が順に描いたときと完全一致（drawFigure が前の状態に依存していない）
  - ③ に data-term の項があり、そのうち1つ以上が ② にもある
- drawFigure に渡す `s`：`{ i（0始まり）, step, vals, prev（前のステップ、最初は null）, steps, N }`
- 補助関数 `h`：
  - `h.svg(el, w, h)`：viewBox 付き SVG を作って el に入れて返す
  - `h.add(parent, tag, attrs, text)`：SVG 要素を足す。`attrs.term` で項の色クラスと data-term を付ける
  - `h.color(term)`：項の色（CSS 変数の文字列）
  - `h.chart(el, { upto, series:[{key, term, kind:'line'|'dots'}], xLabel, yMin, yMax, w, h })`：全ステップの vals から折れ線／点グラフ。今のステップに縦線、出来事のステップに点線。`'—'` は飛ばす
  - `h.sequence(el, { lanes:[{id,label,term?}], upto, w, row })`：シーケンス図。各ステップの step.msg を最初から upto まで上から描く。今のステップの矢印は太く。kind：call 実線／return 破線／async 点線。from===to は自分への矢印。高さは全ステップの msg 数で固定（進めても伸び縮みしない）
  - `h.stack(svg, { x, y, title, items, dir:'up'|'right', slots, w, bw, term })`：箱の列。up は下から積む呼び出しスタック（最後の要素が一番上で塗られる）、right は左から並ぶキュー。slots で段数固定。空なら「（空）」。使った高さ（right なら幅）を返す

## 6. scripts/live.mjs（Node 16.0+、標準モジュールのみ）

```
node live.mjs build <spec.js> [--out x.html] [--source 元ソース ...]   # 検査 → 書き出し → 自動で check
node live.mjs check <x.html>                                         # ヘッドレスで #selftest を実行
node live.mjs shot  <x.html> [--step N|all] [--out dir]              # ステップごとの PNG
node live.mjs pytrace <script.py> [--watch a,b.c] [--root dir] [--out trace.json] [--max N] [-- 引数]
```
引数なし・不明なモードは usage を出して終了コード 2。成功 0、失敗 1。

**build**：
- 仕様は `node:vm` の空コンテキストで実行して EXPLAIN を取り出す
- ERROR（1つでもあれば何も書き出さず `✗ n 件のエラー。何も書き出していない`）：
  - 必須フィールドがない（traceFrom が8文字未満、steps が3未満、tryThis が2未満、simplifications・checkPoints が空 を含む）
  - code.files の id 重複・lines なし、terms の sym なし、formulas の3段の欠け、columns の key/label の欠け・存在しない term
  - event を持つステップがない
  - 各ステップ：title/text の欠け、file が code.files にない、line・visited が範囲外、formula がない、vals に列のキーがない、テンプレートの `{{キー}}` が vals にない、`[[項]]` が terms にない、数値が NaN/Infinity
  - codeTerms の文字列がコードにない（識別子の途中に含まれるだけは数えない）、③ と ② に共通の項がない
  - `--source` 指定時、コード行が元ソースにない（各ファイルは同じファイル名のソースと、無ければ全ソースと照合。行の前後の空白は区別する）
  - 仕様の本文に `</script` が含まれる（`<\/script` と書くよう案内）
- WARN（書き出すが表示）：`--source` なし／前のステップと vals が完全に同じで行だけ違う／code.files の name と同名の --source がない／steps が40超
- 書き出し先：`--out` があればそこ。なければ仕様が `_src/` にあればその親フォルダ、なければ同じフォルダに `<仕様名>.html`
- engine.html の `/*__TITLE__*/` を title（`<` `&` をエスケープ）、`/*__EXPLAIN__*/` を仕様のソースそのままで置き換える（置換文字列中の `$` が解釈されないよう関数で置き換える）
- 書き出したら続けて check を実行し、`✓ OK（N ステップ。4欄・値・戻る操作を確認）` か ERROR 一覧を出す

**ブラウザ探し**：環境変数 `LIVE_BROWSER` → Windows の Chrome・Edge の標準パス → macOS の Chrome・Edge → Linux の google-chrome / chromium / chromium-browser / microsoft-edge。見つからなければ「LIVE_BROWSER にパスを入れる」と案内。

**check**：`<browser> --headless=new --disable-gpu --virtual-time-budget=4000 --dump-dom file:///…#selftest` を実行し、出力 DOM から `<pre id="selftest-result">` を取り出して HTML エスケープを戻して JSON.parse。取れなければ「スクリプトの構文エラーの可能性。ブラウザで開いてコンソールを見る」。

**shot**：先に selftest でステップ数を得る。`--headless=new --disable-gpu --hide-scrollbars --virtual-time-budget=2000 --window-size=1280,2200 --screenshot=<png> file:///…#step=N`。既定の保存先は `os.tmpdir()/live-explain-shots/<名前>/<名前>-stepN.png`（出力フォルダには置かない）。各 PNG のパスを表示。

**pytrace**（任意機能）：Python が見つからなければ、エラーで止めずに「Python が見つからない。LIVE_PYTHON に python のパスを入れるか、追う部分を Node に移して実行する（SKILL.md 手順2）」と出して終了コード 1。Python 3 を `LIVE_PYTHON` → `%LOCALAPPDATA%/Programs/Python/Python3*`（新しい順）→ PATH の python3 / python / `py -3` の順に探す。Windows の WindowsApps の偽物（ストアを開くだけのもの）は飛ばす。見つかったら `python -I scripts/pytrace.py [--watch ..] [--out ..] [--max ..] [--root ..] -- <script> [引数]` で実行し、使った python のパスを stderr に出す。

## 6.5 scripts/ctypes.mjs と references/c-in-node.md（C を Node で再現する）

C コンパイラなしで、C と同じ整数の結果を出すための小さなモジュール。依存なし。

- 型ごとの変換：`u8, u16, u32, i8, i16, i32`（Number で、`& 0xFF`・`& 0xFFFF`・`>>> 0`・`| 0` などで折り返す）と `u64, i64`（BigInt で `BigInt.asUintN(64, …)`・`asIntN`）
- 演算：`add, sub, mul（32bit は Math.imul）, div（0 方向への切り捨て）, mod（C と同じ符号）, shl, shr（符号なしは論理、符号付きは算術）`。第1引数に結果の型名（`'u32'` など）
- 通常の算術変換（integer promotion と usual arithmetic conversions）を関数で表す：`promote(type)` と `common(typeA, typeB)`。int は 32bit、long は 32bit（Windows と組み込みの多く）と仮定し、違う場合は引数で変えられる
- 例：`sum += x - (sum >> 3)`（sum: uint32_t、x: uint16_t）は、x が int に昇格 → `sum >> 3` は uint32 → 引き算は uint32 で折り返す → sum に足して uint32 で折り返す、の順で書く。負の差が 4294967294 のように見えても、足すと正しく戻ることが再現される
- c-in-node.md には、上の決まり、よくある落とし穴（uint16 同士の掛け算は int に昇格する、符号付きの右シフトは処理系定義、オーバーフローする符号付き演算は未定義動作なので「実機で確かめる」と書く）、ctypes.mjs の使用例を書く
- ctypes.mjs には自己テスト（`node scripts/ctypes.mjs --test`）を入れる。最低限、u32 の折り返し、u16 の掛け算の昇格、i32 の割り算と剰余の符号、算術右シフト、u64 の折り返しを、C の規格どおりの期待値（手で書いた定数）と照合する

## 7. scripts/pytrace.py（標準ライブラリのみ、sys.settrace。Python があるときだけ使う）

- 対象スクリプトを runpy で実行し、対象スクリプトと `--root`（既定はスクリプトのフォルダ）以下の .py だけを記録（標準ライブラリは追わない）。`--root` は sys.path にも入れる。クラス本体の実行は記録しない
- イベント：call / line / return / exception。各イベントに `n, ev, file（root からの相対）, line, func, depth, stack（"file:func" の列）`
- line イベントには `before`（その行の直前の値）と `after`（同じフレームで次のイベントが来た時点の値＝直後の値）
- return には `ret`。例外でフレームを抜けた return には `by_exception: true` を付け、ret は付けない。exception には `exc: "型: メッセージ"`
- 変数名：関数のローカルは名前のまま（uid）、モジュールのグローバルは「ファイル名.名前」（cache.store）。`--watch` に素の名前を書いてもグローバルならそのキーになる。属性 `self.calls` も指定できる（グローバルなら main.client.calls）
- `--watch` なしなら全ローカルと、そのモジュールのグローバル（関数・モジュール・クラス・`_` 始まりを除く）
- 値は JSON にできる形へ（数値・文字列・bool・None はそのまま、list/tuple/dict は再帰、ほかは repr を短く切る）
- `--max`（既定 3000）イベントで打ち切り `truncated: true`
- 出力 JSON：`{ script, argv, python, root, files, truncated, stdout, error（最後に例外で終わったら "型: メッセージ"、正常なら null）, traceback（["file:line func", ...]）, events }`。スクリプトの stdout は記録して JSON に入れる
- スクリプトが例外で終わっても JSON は書き出し、「対象スクリプトが例外で終了」と表示（トレーサーの失敗ではない）
- `except ... as err` の err は except を抜けると消えるので、except の最後の行の after には無い（spec.md に注意書きとして書く）

## 8. references/figures.md

上の h の説明に加え、「内容ごとの図の型」の表を書く（内容／① に描くもの／ステップの単位／出来事の例）：
1行の計算・漸化式（積み木や棒＋下に h.chart）、分岐・状態機械（状態の箱、今の状態を塗る、今回の遷移の矢印だけ太く）、タスクとキュー・通知 FreeRTOS（横軸時間、縦にタスクのレーン、実行区間を帯、キューを箱の列）、ビット・型（32マスのビット列、変わったビットを塗る）、配列・リングバッファ（マスとポインタ矢印）、関数をまたぐ呼び出し（h.sequence＋h.stack＋状態）、非同期（h.sequence、待ちの間に戻る矢印は async）、イベントループ（h.stack を3つ：呼び出しスタック up、マイクロタスクキュー right、タスクキュー right。キューの中身はモデルであると simplifications に書く）、パラメータ比較（スライダーでなくステップで N=2,4,8,16）。
描き方の決まり：例えの図には図中に小さく「例え」、縮尺を誇張したら図中に書く、変化は前のステップとの差で見せる（消えるものは点線枠、入るものは項の色）、グラフの軸に名前、文字 12〜14、viewBox 横 640 前後、形と文字に term を付ける。

## 9. 完成例

**examples/moving-average/**（1ファイル C、FreeRTOS のタスク内の移動平均）
- `control_task.c`：FreeRTOS の制御タスク。`uint32_t sum[SENSOR_COUNT]` を「平均の 2^AVERAGE_SHIFT 倍（AVERAGE_SHIFT=3）」として持ち、初回は `sum[LEFT] = (uint32_t)sample.an1 << AVERAGE_SHIFT;`、以降は `sum[LEFT] += sample.an1 - (sum[LEFT] >> AVERAGE_SHIFT);`。xQueueReceive・ulTaskNotifyTake・xQueueOverwrite を含む40行ほどの関数でよい
- `trace.mjs`：上の計算を `scripts/ctypes.mjs` で同じ型のまま再現し、入力列（例：400, 405, 398, 402, **480（ノイズ＝出来事）**, 401, …）について各ステップの `path, x, sumBefore, shifted, diff, diffU32, sumAfter, avg` を JSON で出す。`diff` が負のとき uint32 では 4294967294 のように折り返すが、足すと正しく戻ることを見せる
- `trace.json`：`node trace.mjs` の実際の出力（手で書かない）
- `moving-average.js`：code は該当の9行ほど（`code.start` に元の行番号）、terms は sum / x / shifted / avg、formulas は init と update、① は積み木（例え）＋ h.chart
- `moving-average.html`：build の出力

**examples/request-cache/**（複数ファイル JS。Python なしで動く）
- `app.mjs`：`handle(path)` が uid を取り出して `getUser(uid)` を呼び、`/users/1` を2回処理する
- `cache.mjs`：`store = new Map()`、`getUser(uid)` はヒットなら store から返し、ミスなら `fetchUser(uid)` を呼んで保存
- `db.mjs`：`TABLE = {1: "Alice", 2: "Bob"}`、`queries` を数える `fetchUser(uid)`
- 各モジュールは状態を読むための関数（`cacheState()`・`dbState()` など）も export する。トレース用であることをコメントに書く
- `trace.mjs`：3つのモジュールを import して `handle` を呼び、呼び出し・戻りごとに「ファイル・行・関数・呼び出しスタック・追う変数（uid, hit, user, store の中身, queries）」を記録して JSON に出す。記録のために元のコードへ処理を足さない（関数を外から包む、状態を読む関数を呼ぶ、で取る）
- `trace.json`：`node trace.mjs` の実際の出力
- `request-cache.js`：code.files に3ファイル、① は h.sequence（app / cache / db のレーン）＋ h.stack（呼び出しスタック）＋ store の中身と queries。出来事は「1回目はミス」「2回目はヒットで db を呼ばない」
- `request-cache.html`：build の出力
- pytrace の使い方は、この例を Python にした場合のコマンド例として spec.md に書くだけにする（Python のファイルは置かない）

## 10. 受け入れテスト（すべて実行して結果を報告する）

1. `node scripts/live.mjs`（引数なし）→ usage、終了コード 2
2. `node scripts/ctypes.mjs --test` が全件通る。`node examples/moving-average/trace.mjs` の出力が trace.json と同じで、moving-average.js の vals とも一致する
3. `node scripts/live.mjs build examples/moving-average/moving-average.js --source examples/moving-average/control_task.c` → `✓ OK`、WARN なし
4. `node examples/request-cache/trace.mjs` の出力が trace.json と同じ。`node scripts/live.mjs build examples/request-cache/request-cache.js --source examples/request-cache/app.mjs --source examples/request-cache/cache.mjs --source examples/request-cache/db.mjs` → `✓ OK`、WARN なし
5. Python について：Python が見つからない環境では、`node scripts/live.mjs pytrace <一時フォルダの小さな .py>` が案内を出して終了コード 1 で終わる（落ちない）。Python がある環境なら、一時フォルダに3ファイルの小さな Python（app → cache → db）を作って pytrace し、events に3ファイルの行が出る。どちらだったかを報告する
6. わざと壊した仕様（一時フォルダにコピーして、event を全部消す／columns のキーを1つ vals から消す／code.lines の1行を1文字変えて --source 付き）で、それぞれ ERROR が出て HTML が書き出されない
7. drawFigure が外の変数に状態をためる版（一時フォルダ）で、check が「戻ったときの表示が…違う」で落ちる
8. `node scripts/live.mjs shot examples/moving-average/moving-average.html --step all` → ステップ数ぶんの PNG ができる。見られるなら最初・出来事・最後を見て、文字の欠けや重なりがないことを確かめる
9. Node 16.0 より後の機能を使っていない：上の「使わないもの」の一覧を scripts と examples の .mjs から検索して、出てこないことを示す。live.mjs の版チェックは、テスト用の環境変数 `LIVE_TEST_NODE_VERSION`（あればこれを Node の版として扱う）に `14.21.3` を入れて実行し、案内が出て終了コード 1 になることを確かめる
10. 生成した HTML をブラウザで開き、次へ・戻る・自動・行クリック・ホバーの連動・`#step=5` での直接表示が動く（できない環境なら手で確かめる手順を報告に書く）

最後に、作ったファイルの一覧と、各テストの結果（通った／通らなかった・理由）を報告してください。
