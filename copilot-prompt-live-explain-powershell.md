# GitHub Copilot（エージェントモード）に渡すプロンプト：live-explain スキルの再生成（PowerShell 5.1 版）

以下の「---」から下を、そのまま Copilot Chat（Agent モード）か Copilot CLI に貼ってください。
`<出力先>` だけ、最初に書き換えてください（例：リポジトリなら `.github/skills/live-explain`、個人用なら `~/.copilot/skills/live-explain`）。

使う PC に必要なもの：
- **Windows PowerShell 5.1**（Windows 10 / 11 に最初から入っている）
- **Edge**（Windows に最初から入っている）か Chrome
- Node.js・gcc は不要。Python は任意（入っていれば Python コードを行ごとに追える）

Node.js を入れられる PC では、Node.js 版のプロンプト（copilot-prompt-live-explain-node.md）のほうが作りが単純で確実です。両方を同じ場所に入れないでください（スキル名が同じ）。

---

あなたは Agent Skill「live-explain」をゼロから作り直します。完成するまで止まらず、最後に「受け入れテスト」をすべて通してください。質問は、どうしても決められないときだけにしてください。

出力先：`<出力先>`（ここに下の構成でファイルを作る）

参考：もし `~/.claude/skills/live-explain/` が読めるなら、それが元のスキル（Node.js で動く版）です。画面・仕様ファイルの形・検査の中身は元に合わせ、道具は下の「動かす環境」のとおり PowerShell 5.1 と Edge に置き換えてください。読めなければ、このプロンプトだけを仕様として作ってください。

### 動かす環境（必ず守る）

- 使ってよいのは **Windows PowerShell 5.1（powershell.exe）** と **Edge か Chrome** だけ。**Node.js・npm・gcc は使わない**（使う PC に入っていない前提）。PowerShell のモジュールを追加でインストールしない
- PowerShell 7（pwsh）専用の書き方を使わない：`?.`・`??`・`&&`・`||`・三項演算子・`ForEach-Object -Parallel`・`ConvertFrom-Json -AsHashtable`・`Join-Path` の3引数以上・`-replace` の置換に scriptblock、はどれも 5.1 では動かない
- JavaScript を実行する必要がある処理（仕様ファイルの検査、トレース用スクリプトの実行、C の型の再現）は、**Edge のヘッドレスモードの中で実行する**。PowerShell は、HTML を組み立てて Edge に渡し、`--dump-dom` の出力から結果を読むだけ
- Python は任意。入っていれば pytrace で Python を追える。入っていなくてもほかの機能はすべて動き、受け入れテストも Python なしで通ること

### PowerShell 5.1 の落とし穴（スクリプトを書くときに守る）

- **.ps1 は UTF-8（BOM 付き）で保存する**。BOM がないと 5.1 は ANSI（Shift_JIS）として読み、日本語のメッセージや文字列が壊れる
- ファイルの読み書きは `[System.IO.File]::ReadAllText($p, [System.Text.Encoding]::UTF8)` と `[System.IO.File]::WriteAllText($p, $text, (New-Object System.Text.UTF8Encoding $false))`（BOM なし UTF-8）を使う。`Set-Content`・`Out-File`・`>` は 5.1 では既定の文字コードが違うので使わない
- 相対パスは `[System.IO.Path]::GetFullPath((Join-Path (Get-Location) $p))` で絶対パスにしてから .NET に渡す（.NET の現在フォルダは PowerShell の `Get-Location` と違うことがある）
- `ConvertTo-Json` は `-Depth` を必ず指定する（既定 2 で深い所が文字列になる）。要素1個の配列が配列でなくなるので `ConvertTo-Json -InputObject @($x) -Depth 10` の形にする。5.1 の ConvertTo-Json は `<` `>` `&` `'` を `<` などにエスケープする（HTML に埋め込むにはむしろ都合がよい）
- 文字列の置き換えは正規表現の `-replace` ではなく `.Replace()` を使う（置き換える文字列の中の `$` が解釈されないように）
- **Edge の起動に `Start-Process -RedirectStandardOutput` と `Wait-Process` を使わない**。msedge.exe は起動用のプロセスがすぐ終わり、子プロセスが出力ファイルをつかんだままになるので、読もうとすると「別のプロセスが使用中」で失敗し、中身も空になる（Windows 11 + PowerShell 5.1 + Edge で確認済み）。代わりに次の形で起動し、標準出力を最後（EOF）まで読む。EOF は子プロセスもすべて終わった時点で来る：

  ```powershell
  $psi = New-Object System.Diagnostics.ProcessStartInfo
  $psi.FileName = $edge
  $psi.Arguments = "--headless=new --disable-gpu --no-first-run `"--user-data-dir=$ud`" --virtual-time-budget=5000 --dump-dom `"$url`""
  $psi.UseShellExecute = $false
  $psi.RedirectStandardOutput = $true
  $psi.RedirectStandardError = $true
  $psi.StandardOutputEncoding = [System.Text.Encoding]::UTF8
  $p = [System.Diagnostics.Process]::Start($psi)
  $errTask = $p.StandardError.ReadToEndAsync()   # 両方を非同期で読む（片方だけだと詰まることがある）
  $outTask = $p.StandardOutput.ReadToEndAsync()
  if (-not $outTask.Wait(90000)) { <# タイムアウトとして扱う #> }
  $dom = $outTask.Result
  ```
  `--screenshot` のときも同じ形で起動し、標準出力の EOF を待ってから PNG ができたかを確かめる。引数の中のパスと URL は `"` で囲む
- 終了コードは `exit 0`（成功）・`exit 1`（失敗）・`exit 2`（使い方の誤り）で返す
- 実行ポリシーで .ps1 が止められないよう、呼び出し用の `live.cmd`（`@powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0live.ps1" %*` と `exit /b %ERRORLEVEL%`）を置き、SKILL.md からはこれを呼ぶ。`-ExecutionPolicy Bypass` はその実行だけに効き、PC の設定は変えない。会社のグループポリシーで止められている場合は、その旨を表示して止まるだけにする（設定を変えようとしない）

## 1. スキルの目的

コード・数式・アルゴリズム・仕組みの説明を、文章ではなく **ステップを進めると値が変わっていく1ファイルの HTML** で出すスキル。画面は必ず4欄：

| 欄 | 中身 | 学ぶ人が得るもの |
|---|---|---|
| ① 動く図 | 状態を絵にしたもの（積み木・グラフ・状態遷移・タイムライン・シーケンス図） | 全体のイメージ |
| ② コード | 実物のコードを1文字も変えずに貼り、今の行に ▶、行の下に値の注記。複数ファイルならタブ切り替え、見出しに今のファイルと行 | 図とコードの対応 |
| ③ 数式 | 記号 → 代入 → 結果 の3段 | 式の中で値がどう入れ替わるか |
| ④ 変遷表 | 行＝ステップ、列＝変数。変わったセルを強調。行クリックでそのステップへ | 時間を通した変化 |

同じ項（変数）は4欄すべてで同じ色になり、マウスを乗せると4欄で一緒に光る。

最重要の原則：**図や表に出す数値は、実際にコードを実行した結果だけを使う。暗算した値は使わない。** HTML は手で書かず、仕様ファイル（JS）を書いて `scripts/live.cmd build` で生成する。build は全ステップを検査し、欄の抜けや値の食い違いがあれば何も書き出さない。

## 2. ファイル構成

```
live-explain/
  SKILL.md
  assets/engine.html          … 4欄を描くエンジン（仕様を埋め込む先のテンプレート）。仕様の検査（#validate）と自己テスト（#selftest）もここで行う
  assets/jsrun.html           … トレース用 JS を Edge の中で実行するための入れ物
  scripts/live.cmd            … live.ps1 を呼ぶだけの入口
  scripts/live.ps1            … build / check / shot / jsrun / pytrace（PowerShell 5.1、UTF-8 BOM 付き）
  scripts/ctypes.js           … C の整数型を JS で再現する関数集（普通の <script> として読み込める形。import/export は使わない）
  scripts/pytrace.py          … Python の行ごとトレーサー（標準ライブラリのみ。Python があるときだけ使う）
  references/spec.md          … 仕様ファイルの全フィールド・テンプレート記法・検査項目
  references/figures.md       … ① の図の描き方、補助関数 h、内容ごとの図の型
  references/c-in-js.md       … C の計算を JS で再現するときの決まり（型・昇格・シフト・切り捨て）
  references/jsrun.md         … トレース用 JS の書き方（emit、読み込み順、できないこと）
  examples/moving-average/    … 1ファイル C の完成例（control_task.c, trace.js, trace.json, moving-average.js, moving-average.html）
  examples/request-cache/     … 複数ファイル JS の完成例（db.js, cache.js, app.js, trace.js, trace.json, request-cache.js, request-cache.html）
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

本文に書くこと（命令形ではなく「〜する」で、各手順に完了条件を付ける）。コマンドはすべて PowerShell で書き、スキルのフォルダは `<スキル>` と書く：

**HTML にしないとき**：ユーザーが「テキストで」「文章で」「HTML なし」「短く」と言った／説明するものがない（作業依頼、はい・いいえの確認）。作業と説明が混ざった依頼（「なぜ落ちる？直して」）は、作業を済ませてから原因の説明をこのスキルで作る。

**出力フォルダ `<work>`**：作業ディレクトリ直下の `live-explain\`。ただし作業ディレクトリがスキル・設定のフォルダの中なら `$HOME\live-explain-work\`。仕様とトレースは `<work>\_src\<slug>.js`・`<work>\_src\<slug>-trace.js`・`<work>\_src\<slug>-trace.json`、出力は `<work>\<slug>.html`。slug は英小文字ケバブケース。

**手順1 追うものを決めて1行で宣言する**：説明するコード（実物）、追う変数 3〜6個、ステップ 3〜12個（質問が複数・複数ファイルなら20個ほどまで、40超で WARN）、出来事 最低1つ。
- 出来事＝なぜそう書かれているかが分かる瞬間（ノイズ、境界値、負の値、オーバーフロー、分岐の切り替わり、タイムアウト、競合）
- 質問が複数なら質問ごとに出来事を1つ入れ、tryThis にも質問ごとの見どころを書く
- コードがない概念（優先度逆転、セマフォ、指数移動平均）は20行程度の最小モデルコードを書き、② の見出しに「モデル」と付ける
- 同じ行を同じ理由で通る回はまとめる（出来事とその前後は残す）
- 宣言例：「`sum[LEFT] += …` の1行を10ステップ追います。5回目にノイズ 480 を入れます」

**手順2 トレースを実行して作る**：値は `<スキル>\scripts\live.cmd jsrun` で、Edge の中でトレース用 JS を実行して得る。書き方は `references/jsrun.md`。
- C：コンパイラは使わない。`ctypes.js`（jsrun が自動で読み込む）を使い、C と同じ型の計算をトレース用 JS で再現して `emit(結果)` で出す。決まりは `references/c-in-js.md`。traceFrom に「C の型を ctypes.js で再現して Edge で実行」と書き、実機・実コンパイラで確かめるべき点（処理系定義の動作、未定義動作の近く）があれば checkPoints に書く
- JS：ブラウザで動く部分（計算、関数呼び出し、Promise、setTimeout）は、元のファイルを jsrun にそのまま読み込ませて実行する。`require`・`import`・`fs`・`process` など Node 専用の部分は動かないので、追う部分だけをトレース用 JS に移し、そのことを simplifications に書く
- Python：Python があれば `<スキル>\scripts\live.cmd pytrace <script.py> --watch 変数,... --out <work>\_src\<slug>-trace.json`。Python がなければ、ユーザーに「Python があれば実物を追える」と伝えたうえで、追う部分だけを JS に移して jsrun で実行する。移したことと、移したときに意味が変わりうる点（`//` の切り捨て方向、任意精度の int、dict の順序など）を simplifications と checkPoints に書く。② には元の Python コードを貼る
- RTOS の API はスタブで順序だけ再現し、simplifications に書く
- 本体が手元にない関数は仮の実装で動かし、仮であることを図・simplifications に、確かめる点を checkPoints に書く
- 1回の実行の中で行ごとにステップを分けるときは、その行を実行した時点の値を出す
- 元のままでは起きない状況（「失敗が続いたら？」）は、ユーザーのファイルを変えず `<work>\_src\<slug>-whatif.*` を作って実行する。本文と simplifications に書く
- 合計・平均・差などの派生値もトレース側で計算して JSON に入れる
- 実行していない振る舞いを書くときは、そう分かる書き方にする

**手順3 仕様ファイルを書く**：完成例（1ファイルなら moving-average.js、複数ファイルなら request-cache.js）をコピーして書き換える。code.lines は1文字も変えない／複数ファイルは code.files と各ステップの file（name は実ファイル名だけ）／codeTerms と ③ の `[[項]]` に共通の項を1つ以上／③ の数字は必ず `{{キー}}`／columns は7個まで／vals はトレース JSON をそのまま写し、値がなければ `'—'`／text は1ステップ1アイデア1〜2文／例えや誇張は simplifications／drawFigure は引数 s と h だけから描く。

**手順4 ビルドして検査**：`<スキル>\scripts\live.cmd build <work>\_src\<slug>.js --source <元ソース>`（複数ファイルなら --source を複数）。会話に貼られただけのコードは `<work>\_src\<slug>-source.*` に保存して渡す。完了条件は `✓ OK` で WARN なし（残すなら理由を言える）。検査は形と埋まりだけで、意味の正しさは手順5で見る。

**手順5 画像で目視**：`<スキル>\scripts\live.cmd shot <work>\<slug>.html --step all`。PNG は `$env:TEMP\live-explain-shots\<slug>\`。最初・出来事・最後を見て、文字の欠け・重なり、① と ③ の値の一致、④ の値が ② の今の行の時点として正しいか、出来事の前後で変化が見えるかを確かめる。画像を自分で見られない環境では、PNG のパスをユーザーに示し、この観点を箇条書きで渡す。

**手順6 渡す**：HTML を開く（VS Code なら Simple Browser に `file:///…`、または `Start-Process <work>\<slug>.html` で既定のブラウザ）。HTML は1ファイルで完結しているのでダブルクリックでも動く。会話には「結論1行」「最初に押すもの（次へを3回で出来事、など）」「試してみようを1つ」だけ書く。仕組みを本文で書き直さない。検査で確かめられなかったことがあれば一言添える。

`show_widget` など Claude 固有のツールへの言及は入れない。スキル内のファイルは SKILL.md のあるフォルダからの相対パスで書く。

## 4. 仕様ファイルの形式（references/spec.md に全部書く）

仕様ファイルは `const EXPLAIN = { ... };` を1つ定義する JS（drawFigure が関数なので JS のまま。実行は Edge の中で行う）。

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

画面と自己テストは元のスキルと同じ。これに加えて、Node 版では Node がしていた **仕様の検査（#validate）もこのページの中で行う**。

- 1ファイルの HTML。外部 CDN・フォントなどに依存しない（オフラインで動く）
- 置き換え用の目印を3つ置く：`<title>/*__TITLE__*/</title>`、仕様を入れる `<script>/*__EXPLAIN__*/</script>`、検査用の元ソースを入れる `<script type="application/json" id="live-sources">/*__SOURCES__*/</script>`（完成品では `[]`）
- 仕様の `<script>` で構文エラーや例外が起きても検査結果を返せるよう、それより前の `<script>` で `window.onerror` を登録し、メッセージと行番号を記録する。EXPLAIN が定義されなかったらその内容をエラーとして返す
- レイアウト：見出し（title）、takeaway、項の凡例、操作ボタン（◀ 戻る／次へ ▶／⟲ 最初から／▶ 自動）、`n / N` のカウンタ、ステップ名と出来事バッジ、ステップの説明文（caption）。その下に ① と ② を横並び、③ と ④ を全幅。最下部に「試してみよう」「簡略化・例えにしたところ」「確かめるポイント」の3枠。キーボードの ←→ でも移動できるとよい
- 要素 id：`title, takeaway, legend, b-prev, b-next, b-reset, b-auto, counter, steptitle, event, caption, fig, code, code-h, tabs, formula, hist, try, simp, checkp`
- ②：コード行は `.cl`、今の行は `.cl.cur` で ▶、visited の行は薄く色付け、今の行の下に notes の注記。codeTerms の文字列に `data-term` を付けて色付け。複数ファイルはタブ（今のファイルのタブに `.tab.on.here`）、見出しに「ファイル名:行」
- ③：3段をそれぞれ `.frow` で（ラベル：記号／代入／結果）。色付きの項には `data-term`
- ④：`<table>`、tbody の各行がステップ。今の行は `tr.cur`。今より先のステップの値は「·」で伏せる（行は見えていてクリックで移れる）。前の行から変わったセルを強調、ただし8割以上の行で変わる列は強調しない。複数ファイルなら「場所」、path があれば「通った分岐」、event があれば「出来事」列を自動で足す
- 色：terms の定義順に6色。CSS 変数で定義し、ライト／ダーク（prefers-color-scheme）で読める色にする。`data-term` の要素にマウスを乗せると、同じ term の要素が4欄すべてで強調される
- URL ハッシュ：`#step=N`（1始まり）でそのステップを開く。移動のたびに `history.replaceState` で更新（失敗しても無視）
- `document.title` も E.title で設定する

**`#validate`**（build が一時ファイルに対して使う）：次の検査をして、結果を `<pre id="live-result">{"ok":bool,"title":"…","steps":N,"errors":[...],"warns":[...]}</pre>` として body に足す。ERROR がなければ続けて下の自己テストも行い、その errors も同じ結果に入れる。
- ERROR：
  - 仕様の構文エラー・実行時の例外、EXPLAIN がない
  - 必須フィールドがない（traceFrom が8文字未満、steps が3未満、tryThis が2未満、simplifications・checkPoints が空 を含む）
  - code.files の id 重複・lines なし、terms の sym なし、formulas の3段の欠け、columns の key/label の欠け・存在しない term
  - event を持つステップがない
  - 各ステップ：title/text の欠け、file が code.files にない、line・visited が範囲外、formula がない、vals に列のキーがない、テンプレートの `{{キー}}` が vals にない、`[[項]]` が terms にない、数値が NaN/Infinity
  - codeTerms の文字列がコードにない（識別子の途中に含まれるだけは数えない）、③ と ② に共通の項がない
  - `live-sources` に元ソースがあるとき、コード行が元ソースにない（各ファイルは同じファイル名のソースと、無ければ全ソースと照合。行の前後の空白は区別する）
- WARN：元ソースがない／前のステップと vals が完全に同じで行だけ違う／code.files の name と同名のソースがない／steps が40超

**`#selftest`**（check が完成品に対して使う。#validate の後半でも使う）：全ステップを順に描いて検査し、結果を同じ `<pre id="live-result">` に `{"ok","steps","errors"}` で出す。
- ① `#fig` が空でない（drawFigure の例外も捕まえてエラーにする）
- ② `.cl.cur` がある／複数ファイルなら `.tab.on.here` がある
- ③ `.frow` がちょうど3つ
- ④ tbody の行数＝ステップ数、`tr.cur` がある
- 4欄・caption・steptitle の文字に `NaN|undefined|??|{{|[[` がない
- `#fig` の innerHTML に `NaN|undefined|Infinity` がない
- 最後から逆順に描き直したとき、4欄の innerHTML が順に描いたときと完全一致（drawFigure が前の状態に依存していない）
- ③ に data-term の項があり、そのうち1つ以上が ② にもある

drawFigure に渡す `s`：`{ i（0始まり）, step, vals, prev（前のステップ、最初は null）, steps, N }`

補助関数 `h`：
- `h.svg(el, w, h)`：viewBox 付き SVG を作って el に入れて返す
- `h.add(parent, tag, attrs, text)`：SVG 要素を足す。`attrs.term` で項の色クラスと data-term を付ける
- `h.color(term)`：項の色（CSS 変数の文字列）
- `h.chart(el, { upto, series:[{key, term, kind:'line'|'dots'}], xLabel, yMin, yMax, w, h })`：全ステップの vals から折れ線／点グラフ。今のステップに縦線、出来事のステップに点線。`'—'` は飛ばす
- `h.sequence(el, { lanes:[{id,label,term?}], upto, w, row })`：シーケンス図。各ステップの step.msg を最初から upto まで上から描く。今のステップの矢印は太く。kind：call 実線／return 破線／async 点線。from===to は自分への矢印。高さは全ステップの msg 数で固定（進めても伸び縮みしない）
- `h.stack(svg, { x, y, title, items, dir:'up'|'right', slots, w, bw, term })`：箱の列。up は下から積む呼び出しスタック（最後の要素が一番上で塗られる）、right は左から並ぶキュー。slots で段数固定。空なら「（空）」。使った高さ（right なら幅）を返す

## 6. assets/jsrun.html と references/jsrun.md（トレース用 JS を Edge で実行する）

- jsrun.html は、目印 `/*__CTYPES__*/`（ctypes.js の中身）と `/*__SCRIPTS__*/`（実行する JS を順に `<script>` で並べたもの）を持つ入れ物
- ページは先に次のグローバルを用意する：`emit(obj)`（結果を1回だけ登録し、`<pre id="live-result">` に `{"ok":true,"result":obj,"logs":[...]}` を出す）、`console.log` の横取り（logs に文字列で記録）、`window.onerror` と `unhandledrejection`（`{"ok":false,"error":"メッセージ（ファイル名:行）","logs":[...]}` を出す）
- 非同期（Promise・setTimeout）のトレースは、すべて終わってから emit を呼ぶ。emit が呼ばれないまま終わったら live.ps1 が「emit が呼ばれなかった」と表示する
- 読み込むファイルごとに `<script>` を分け、それぞれ `//# sourceURL=<ファイル名>` を付ける（エラーの場所にファイル名が出るように）。中身の `</script` は `<\/script` に置き換えてから埋め込む
- ES モジュール（import / export）は file:// では読み込めないので使えない。複数ファイルは「グローバルに関数や名前空間を置く普通のスクリプト」として、依存される側から順に読み込む
- jsrun.md には、emit の使い方、読み込み順、使えないもの（import/export、require、fs、process、ネットワーク）、Node 専用のコードを追うときの移し方を書く

## 7. scripts/live.ps1（PowerShell 5.1）

```
live.cmd build  <spec.js> [--out x.html] [--source 元ソース ...]   # 検査 → 書き出し → 自動で check
live.cmd check  <x.html>                                         # ヘッドレスで #selftest
live.cmd shot   <x.html> [--step N|all] [--out dir]              # ステップごとの PNG
live.cmd jsrun  <a.js> [<b.js> ...] [--out trace.json]           # トレース用 JS を Edge で実行して emit の結果を JSON に
live.cmd pytrace <script.py> [--watch a,b.c] [--root dir] [--out trace.json] [--max N] [-- 引数]
```
引数は `$args` を自分で解析する（`--source` は複数回指定できる）。引数なし・不明なモードは usage を出して終了コード 2。成功 0、失敗 1。

**共通：Edge で HTML を開いて結果を読む関数**
- ブラウザ探し：環境変数 `LIVE_BROWSER` → `${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe` → `$env:ProgramFiles\Microsoft\Edge\Application\msedge.exe` → Chrome の標準パス（Program Files と `$env:LOCALAPPDATA\Google\Chrome\Application`）。見つからなければ「LIVE_BROWSER に msedge.exe のパスを入れる」と案内
- 起動引数：`--headless=new --disable-gpu --no-first-run --user-data-dir=<一時フォルダ> --virtual-time-budget=5000 --dump-dom <file:/// の URL>`。`--user-data-dir` は、ユーザーが Edge を開いていても別のプロセスとして動かすために必ず付け、終わったら消す
- file URL は `([System.Uri]$absPath).AbsoluteUri` に `#validate` などを足して作る
- 起動と出力の読み方は「PowerShell 5.1 の落とし穴」の System.Diagnostics.Process の形を使う
- 標準出力（DOM）から `<pre id="live-result">…</pre>` を取り出し、HTML エスケープ（`&lt; &gt; &quot; &#39; &amp;`）を戻して `ConvertFrom-Json`。取れなければ「結果が出なかった。仕様の構文エラーの可能性がある。HTML をブラウザで開いて開発者ツールのコンソールを見る」
- 一時ファイルは `$env:TEMP\live-explain-tmp\` に作り、終わったら消す

**build**：
1. 仕様ファイルを UTF-8 で読む。`</script` を含んでいたら「`<\/script` と書く」と案内して止める
2. `--source` のファイルを読み、`@(@{ name = ファイル名; lines = 行の配列 })` を JSON にする（改行は CRLF・LF どちらでも分割できるように）
3. engine.html の3つの目印を `.Replace()` で置き換えた一時 HTML を書き、`#validate` で開く
4. WARN を表示。ERROR があれば一覧を出して `✗ n 件のエラー。何も書き出していない` で終了コード 1（出力ファイルは作らない）
5. ERROR がなければ、`/*__SOURCES__*/` を `[]`、`/*__TITLE__*/` を結果の title（`<` `&` をエスケープ）にした完成品を書き出す。書き出し先：`--out` があればそこ。なければ仕様が `_src` フォルダにあればその親、なければ同じフォルダに `<仕様名>.html`
6. 続けて check を実行し、`✓ OK（N ステップ。4欄・値・戻る操作を確認）` か ERROR 一覧を出す

**check**：完成品を `#selftest` で開いて結果を表示。

**shot**：先に selftest でステップ数を得る。`--headless=new --disable-gpu --hide-scrollbars --no-first-run --user-data-dir=<一時> --virtual-time-budget=2000 --window-size=1280,2200 --screenshot=<png> <URL>#step=N`。既定の保存先は `$env:TEMP\live-explain-shots\<名前>\<名前>-stepN.png`（出力フォルダには置かない）。各 PNG のパスを表示。

**jsrun**：ctypes.js と指定した JS を jsrun.html に埋め込んで Edge で開き、結果が ok なら `result` を JSON（`-Depth 20`）で `--out` に書く（なければ標準出力）。logs があれば表示する。error なら表示して終了コード 1。

**pytrace**（任意機能）：Python が見つからなければ「Python が見つからない。LIVE_PYTHON に python.exe のパスを入れるか、追う部分を JS に移して jsrun で実行する（SKILL.md 手順2）」と出して終了コード 1。探す順：`LIVE_PYTHON` → `$env:LOCALAPPDATA\Programs\Python\Python3*\python.exe`（新しい順）→ PATH の python / `py -3`。`WindowsApps` の中のもの（ストアを開くだけの偽物）は飛ばす。見つかったら `python -I scripts\pytrace.py [--watch ..] [--out ..] [--max ..] [--root ..] -- <script> [引数]` で実行し、使った python のパスを表示。

## 8. scripts/ctypes.js と references/c-in-js.md（C を JS で再現する）

C コンパイラなしで、C と同じ整数の結果を出すための関数集。普通のスクリプトとして読み込め、グローバルの `CT` に関数を置く。

- 型ごとの変換：`CT.u8, u16, u32, i8, i16, i32`（Number で、`& 0xFF`・`& 0xFFFF`・`>>> 0`・`| 0` などで折り返す）と `CT.u64, i64`（BigInt で `BigInt.asUintN(64, …)`・`asIntN`）
- 演算：`CT.add, sub, mul（32bit は Math.imul）, div（0 方向への切り捨て）, mod（C と同じ符号）, shl, shr（符号なしは論理、符号付きは算術）`。第1引数に結果の型名（`'u32'` など）
- 通常の算術変換を関数で表す：`CT.promote(type)` と `CT.common(typeA, typeB)`。int は 32bit、long は 32bit（Windows と組み込みの多く）と仮定し、違う場合は設定で変えられる
- 例：`sum += x - (sum >> 3)`（sum: uint32_t、x: uint16_t）は、x が int に昇格 → `sum >> 3` は uint32 → 引き算は uint32 で折り返す → sum に足して uint32 で折り返す、の順で書く。負の差が 4294967294 のように見えても、足すと正しく戻ることが再現される
- c-in-js.md には、上の決まり、よくある落とし穴（uint16 同士の掛け算は int に昇格する、符号付きの右シフトは処理系定義、オーバーフローする符号付き演算は未定義動作なので「実機で確かめる」と書く）、使用例を書く
- 自己テスト：`CT.selfTest()` が `{ ok, failures }` を返す。最低限、u32 の折り返し、u16 の掛け算の昇格、i32 の割り算と剰余の符号、算術右シフト、u64 の折り返しを、C の規格どおりの期待値（手で書いた定数）と照合する。`scripts\ctypes-test.js`（`emit(CT.selfTest())` だけのファイル）を置き、jsrun で実行できるようにする

## 9. scripts/pytrace.py（標準ライブラリのみ、sys.settrace。Python があるときだけ使う）

- 対象スクリプトを runpy で実行し、対象スクリプトと `--root`（既定はスクリプトのフォルダ）以下の .py だけを記録（標準ライブラリは追わない）。`--root` は sys.path にも入れる。クラス本体の実行は記録しない
- イベント：call / line / return / exception。各イベントに `n, ev, file（root からの相対）, line, func, depth, stack（"file:func" の列）`
- line イベントには `before`（その行の直前の値）と `after`（同じフレームで次のイベントが来た時点の値＝直後の値）
- return には `ret`。例外でフレームを抜けた return には `by_exception: true` を付け、ret は付けない。exception には `exc: "型: メッセージ"`
- 変数名：関数のローカルは名前のまま（uid）、モジュールのグローバルは「ファイル名.名前」（cache.store）。`--watch` に素の名前を書いてもグローバルならそのキーになる。属性 `self.calls` も指定できる（グローバルなら main.client.calls）
- `--watch` なしなら全ローカルと、そのモジュールのグローバル（関数・モジュール・クラス・`_` 始まりを除く）
- 値は JSON にできる形へ（数値・文字列・bool・None はそのまま、list/tuple/dict は再帰、ほかは repr を短く切る）
- `--max`（既定 3000）イベントで打ち切り `truncated: true`
- 出力 JSON（UTF-8）：`{ script, argv, python, root, files, truncated, stdout, error（最後に例外で終わったら "型: メッセージ"、正常なら null）, traceback（["file:line func", ...]）, events }`。スクリプトの stdout は記録して JSON に入れる
- スクリプトが例外で終わっても JSON は書き出し、「対象スクリプトが例外で終了」と表示（トレーサーの失敗ではない）
- `except ... as err` の err は except を抜けると消えるので、except の最後の行の after には無い（spec.md に注意書きとして書く）

## 10. references/figures.md

上の h の説明に加え、「内容ごとの図の型」の表を書く（内容／① に描くもの／ステップの単位／出来事の例）：
1行の計算・漸化式（積み木や棒＋下に h.chart）、分岐・状態機械（状態の箱、今の状態を塗る、今回の遷移の矢印だけ太く）、タスクとキュー・通知 FreeRTOS（横軸時間、縦にタスクのレーン、実行区間を帯、キューを箱の列）、ビット・型（32マスのビット列、変わったビットを塗る）、配列・リングバッファ（マスとポインタ矢印）、関数をまたぐ呼び出し（h.sequence＋h.stack＋状態）、非同期（h.sequence、待ちの間に戻る矢印は async）、イベントループ（h.stack を3つ：呼び出しスタック up、マイクロタスクキュー right、タスクキュー right。キューの中身はモデルであると simplifications に書く）、パラメータ比較（スライダーでなくステップで N=2,4,8,16）。
描き方の決まり：例えの図には図中に小さく「例え」、縮尺を誇張したら図中に書く、変化は前のステップとの差で見せる（消えるものは点線枠、入るものは項の色）、グラフの軸に名前、文字 12〜14、viewBox 横 640 前後、形と文字に term を付ける。

## 11. 完成例

**examples/moving-average/**（1ファイル C、FreeRTOS のタスク内の移動平均）
- `control_task.c`：FreeRTOS の制御タスク。`uint32_t sum[SENSOR_COUNT]` を「平均の 2^AVERAGE_SHIFT 倍（AVERAGE_SHIFT=3）」として持ち、初回は `sum[LEFT] = (uint32_t)sample.an1 << AVERAGE_SHIFT;`、以降は `sum[LEFT] += sample.an1 - (sum[LEFT] >> AVERAGE_SHIFT);`。xQueueReceive・ulTaskNotifyTake・xQueueOverwrite を含む40行ほどの関数でよい
- `trace.js`：上の計算を `CT` で同じ型のまま再現し、入力列（例：400, 405, 398, 402, **480（ノイズ＝出来事）**, 401, …）について各ステップの `path, x, sumBefore, shifted, diff, diffU32, sumAfter, avg` を `emit` する。`diff` が負のとき uint32 では 4294967294 のように折り返すが、足すと正しく戻ることを見せる
- `trace.json`：`live.cmd jsrun examples\moving-average\trace.js --out …` の実際の出力（手で書かない）
- `moving-average.js`：code は該当の9行ほど（`code.start` に元の行番号）、terms は sum / x / shifted / avg、formulas は init と update、① は積み木（例え）＋ h.chart
- `moving-average.html`：build の出力

**examples/request-cache/**（複数ファイル JS。import/export を使わない普通のスクリプト）
- `db.js`：`var DB = { TABLE: {1: "Alice", 2: "Bob"}, queries: 0, fetchUser: function (uid) { … } }` のように名前空間で置く
- `cache.js`：`var CACHE = { store: {}, getUser: function (uid) { … } }`。ヒットなら store から返し、ミスなら `DB.fetchUser(uid)` を呼んで保存
- `app.js`：`function handle(path)` が uid を取り出して `CACHE.getUser(uid)` を呼ぶ
- `trace.js`：3ファイルの後に読み込まれ、`DB.fetchUser`・`CACHE.getUser`・`handle` を外から包んで、呼び出し・戻りごとに「ファイル・行・関数・呼び出しスタック・追う変数（uid, hit, user, store の中身, queries）」を記録し、`/users/1` を2回処理した結果を `emit` する。元の3ファイルには記録のための処理を足さない
- `trace.json`：`live.cmd jsrun examples\request-cache\db.js examples\request-cache\cache.js examples\request-cache\app.js examples\request-cache\trace.js --out …` の実際の出力
- `request-cache.js`：code.files に3ファイル、① は h.sequence（app / cache / db のレーン）＋ h.stack（呼び出しスタック）＋ store の中身と queries。出来事は「1回目はミス」「2回目はヒットで db を呼ばない」
- `request-cache.html`：build の出力
- pytrace の使い方は、この例を Python にした場合のコマンド例として spec.md に書くだけにする（Python のファイルは置かない）

## 12. 受け入れテスト（すべて `powershell.exe`（5.1）で実行して結果を報告する。pwsh では試さない）

テストの最初に、その PowerShell のセッションでだけ PATH から Node.js を外す（`$env:PATH = ($env:PATH -split ';' | Where-Object { $_ -notmatch 'nodejs' }) -join ';'`）。Node がなくても全部通ることを確かめるため。

1. `$PSVersionTable.PSVersion` が 5.1 であることを表示する。`scripts\live.cmd`（引数なし）→ usage、終了コード 2
2. scripts フォルダの .ps1 に `node`・`npm`・`gcc`・`pwsh` を呼ぶ箇所がない。.ps1 が UTF-8 BOM 付きである（先頭3バイトが EF BB BF）
3. `scripts\live.cmd jsrun scripts\ctypes-test.js` の結果が ok で failures が空
4. `scripts\live.cmd jsrun examples\moving-average\trace.js` の出力が trace.json と同じで、moving-average.js の vals とも一致する
5. `scripts\live.cmd build examples\moving-average\moving-average.js --source examples\moving-average\control_task.c` → `✓ OK`、WARN なし
6. request-cache の jsrun の出力が trace.json と同じ。`scripts\live.cmd build examples\request-cache\request-cache.js --source examples\request-cache\db.js --source examples\request-cache\cache.js --source examples\request-cache\app.js` → `✓ OK`、WARN なし
7. わざと壊した仕様（一時フォルダにコピーして、event を全部消す／columns のキーを1つ vals から消す／code.lines の1行を1文字変えて --source 付き／カンマを1つ消して構文エラー）で、それぞれ ERROR が出て HTML が書き出されない。構文エラーのときもメッセージに行番号が出る
8. drawFigure が外の変数に状態をためる版（一時フォルダ）で、check が「戻ったときの表示が…違う」で落ちる
9. Edge を普通に開いたままの状態で build と check が動く（`--user-data-dir` が効いている）
10. 日本語を含む仕様・ソース（コメントが日本語の control_task.c）で、HTML の日本語が化けていない（完成品を UTF-8 で読んで、元の日本語の行がそのまま含まれていることを確かめる）
11. `scripts\live.cmd shot examples\moving-average\moving-average.html --step all` → ステップ数ぶんの PNG ができる。見られるなら最初・出来事・最後を見て、文字の欠けや重なりがないことを確かめる
12. Python について：Python が見つからない環境では、pytrace が案内を出して終了コード 1 で終わる（落ちない）。Python がある環境なら、一時フォルダに3ファイルの小さな Python（app → cache → db）を作って pytrace し、events に3ファイルの行が出る。どちらだったかを報告する
13. 生成した HTML をブラウザで開き、次へ・戻る・自動・行クリック・ホバーの連動・`#step=5` での直接表示が動く（できない環境なら手で確かめる手順を報告に書く）

最後に、作ったファイルの一覧と、各テストの結果（通った／通らなかった・理由）を報告してください。
