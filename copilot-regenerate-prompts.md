
# Copilot でスキルを作り直すためのプロンプト

Microsoft 365 Copilot に、下の【プロンプト1】〜【プロンプト6】を**同じチャットで順番に**貼り付けます。
1回に貼るのは1つだけにしてください。Copilot が答え終わってから次を貼ります。
どのプロンプトも8,000文字未満にしてあるので、貼り付けの文字数制限にかかりません。

- 最後に、Copilot がスキル一式の ZIP（SKILL.md・references・scripts）を作ります。
- **スキルを使える場合（Premium ライセンス）**：その ZIP を「エージェント → スキルをアップロード」で入れます。
- **スキルを使えない場合**：エージェントビルダーで新しいエージェントを作り、指示欄に SKILL.md の本文を貼ります。使うたびに render.py をチャットに添付します。
- 途中でエラーが出たら、そのエラー文を Copilot にそのまま返して直してもらいます。

---

## 【プロンプト1】準備と文書ファイル

```
これから6回に分けて、資料を図解スライドにするスキル一式を作ってもらいます。今回は準備と文書ファイル2つです。

■ 最初に確認
コード実行環境で次を実行し、結果を教えてください。
import sys, pptx, lxml; print(sys.version, pptx.__version__)
python-pptx が無い場合は、その旨を伝えてください（その場合は HTML 出力だけで作ります）。

■ ファイル1：SKILL.md（このまま保存）
---
name: visual-knowledge-explainer
description: エージェントのナレッジ（PDF・Word・Excel・TIF・HTML・URL）の内容を、文字の少ない図解スライドで説明し、PowerPoint（.pptx）と HTML の両方で出すスキル。資料の事実を一つも落とさず、どの事実をどのページで説明したかの網羅チェック表を付ける。「ナレッジを図で説明して」「この資料を絵でわかるように」「図解スライドにして」「文字を少なく説明して」「新人向けに図で」と言われたときに使う。
---
# ナレッジ図解スキル
資料を読んで事実を全部抜き出し、図の型に当てはめて spec.json を書き、scripts/render.py で PPTX と HTML を同時に作る。図はスクリプトが図形で描く。画像生成や PowerPoint を直接組むコードは使わない。
## 1. 事実を全部抜き出す
資料に書かれた事実を facts に1件1文で並べる。数値・期限・条件・例外・担当者は資料の言葉のまま。src に「資料id + ページ／シート名!セル／見出し」。資料にないことは足さない。読めなかった資料は推測で埋めず、最後に名前を挙げる。
## 2. 章と図の型を決める
事実を2〜6個の章にまとめ、型を選ぶ。手順=flow、繰り返し=cycle、条件で分岐=decision、誰がどの手順=swimlane、期限・順序=timeline、構成・役割=tree か cards、比較=compare、変更点=beforeafter、数量=bars、多数の値の一覧=table、2つの条件で判断=matrix。1スライドで伝えるのは1つだけ。
## 3. spec.json を書く
references/spec-format.md の形式で書く。label は12文字以内の名詞。説明文は detail へ。takeaway に結論1行。icon は意味のわかる絵文字だけ。全 fact をどこかの item の facts に入れる。
## 4. 出力する
python scripts/render.py spec.json --out <名前> を実行。エラーは spec.json を直して再実行。警告（文字数）はラベルを短くする。--allow-gaps はユーザーが一部だけでよいと言ったときだけ。
## 5. 返答
2つのファイルと「何枚で事実を何件説明したか」の1行だけ。読めなかった資料があれば名前を挙げる。

■ ファイル2：references/spec-format.md
次の内容を、見出しと表を使った Markdown で書いてください。
- 全体: {"title", "docs":[{"id":"D1","name"}], "facts":[{"id":"F1","text","src"}], "sections":[{"id":"S1","label"}], "slides":[...]}。全体マップ（1枚目）と網羅チェック（最後）はスクリプトが自動で足す。
- スライド: id, section, type, title(20文字以内), takeaway(任意, 25文字以内), items。型ごとの追加キー: matrix は x_axis, y_axis。compare と beforeafter は rows（任意, 行見出し）。swimlane は lanes（[{"label","icon"}], 2〜5個）。table は columns（2〜5個）。
- item: label(12文字以内), icon(任意), value(bars は数値必須, timeline は時期, cards は大きく出す値), unit(任意), points(compare/beforeafter, 各10文字以内, 全列同数), when(decision の分岐先の条件, 12文字以内), lane(swimlane, lanes の label), cells(table, columns と同数, 各12文字以内), detail(60文字以内), facts(説明している fact の id)。
- 型と items の数: flow 2〜6, cycle 3〜6, timeline 2〜6, tree 3〜7(1つ目が親), compare 2〜4, cards 2〜8, bars 2〜8, matrix 4(左上,右上,左下,右下), decision 3〜5(1つ目が判断、残りが分岐先), swimlane 2〜8(左から順), beforeafter 2(変更前,変更後), table 2〜10行。
- 検査: どの item にも入っていない fact・存在しない id・個数違反はエラーで出力しない。文字数超えと、1枚の表示文字数が60文字超え（table は150、beforeafter は90）は警告。

2つのファイルを作ったら、中身を表示せずに「できた」とだけ答えてください。
```

---

## 【プロンプト2】render.py の土台と検査

```
次に scripts/render.py を4回に分けて作ります。今回はその前半の土台です。1つのファイルに書き足していきます。

■ 考え方
spec.json から、レイアウトを一度だけ計算して「図形リスト」（インチ単位）を作り、それを PPTX と HTML の両方に書き出す。だから2つの出力は同じ見た目になる。

■ 定数
SW,SH=13.333,7.5（16:9）。図の領域 CX0,CY0,CW,CH=0.6,1.55,12.13,4.5。
FONT="Meiryo UI"、EMOJI_FONT="Segoe UI Emoji"。
色: INK=1F2933, SUB=52606D, MUTED=9AA5B1, LINE_C=CBD2D9, BG_SOFT=F5F7FA, NAV_BG=1F2933, WHITE=FFFFFF, RED=D64545。
PALETTE=[2F6FDE,0E9F6E,E8833A,8B5CF6,D6457A,1A9BB0]（章ごとに順に割り当てる）。
LIMITS: title20, takeaway25, label12, point10, detail60, section6。VISIBLE_MAX=60、table150、beforeafter90。
COUNTS は spec-format.md の型ごとの個数。

■ 補助関数
- tint(hex,k): 色を白に k の割合で寄せる。
- text_w(s,size): 文字幅の概算（インチ）。全角(コード>0x2E80)は1em、半角0.55em、1em=size/72。
- fit(s,w,h,base,lo=10): base から1ずつ下げ、「行数=ceil(text_w/(w-0.15)) が2以下 かつ 行数×size×1.35/72 ≦ h」になる最大サイズ。
- fmt_value(v): 数値なら3桁区切り（12000→12,000）。
- 図形は辞書で表す。
  box: l,t,w,h, lines(行のリスト), fill, line(枠色), shape(round/rect/ellipse/diamond/none), link(飛び先ページ番号), item(要素番号), align(center/left/right), rot(回転度), lw(枠の太さpt)。
  行: text,size(pt),bold,color,emoji(絵文字フォントを使うか)。
  line: x1,y1,x2,y2,color,width(pt),head(矢印の先を付けるか)。
- item_lines(it,w,h,color,big_icon=True,big_value=False): 「アイコン / ラベル / 値」の行を作る。アイコンの大きさ=min(44,max(20,h×15))（big_icon=False なら20）。値の大きさ= big_value なら min(34,max(18,h×11)) 、そうでなければ15。ラベルの基準サイズ=min(26,max(16,h×9))で、残りの高さに fit で合わせ、太字・INK。値は fmt_value(value)+unit を太字・color。

■ 検査 check(spec)
spec-format.md の検査をすべて実装し、errs, warns, gaps(未説明の fact) を返す。加えて:
- decision の分岐先に when が無ければエラー。
- swimlane の各 item の lane が lanes に無ければエラー。
- table の cells の数が columns と違えばエラー。
- compare/beforeafter の points の数が列で揃っていない、または rows の数と違えばエラー。
- bars の value が数値でなければエラー。
表示文字数 = title+takeaway+rows+columns+lanes の label+各 item の label・value・when・points（table は cells だけ）の文字数の合計。
normalize(spec): table の行に label が無ければ cells[0] を label にする。

コードはまだ実行しなくてよいです。書けたら「できた」とだけ答えてください。
```

---

## 【プロンプト3】図の型12種類のレイアウト

```
render.py に、型ごとのレイアウト関数を足します。どれも (slide, 章の色) を受け取り、図形リストを返します。座標はインチ。c は章の色。

1. flow: 間隔0.55で横に並べる。w=(CW-0.55×(n-1))/n、h=min(2.6,CH-0.4)、縦は中央。箱は角丸・塗り tint(c,.88)・枠 c。箱の間に矢印（太さ3）。
2. cycle: 中心(CX0+CW/2, CY0+CH/2)、横半径4.3・縦半径1.55の楕円上に、上から時計回りに置く（x=cx+rx·sin(2πi/n), y=cy−ry·cos(2πi/n)）。箱2.5×1.25。次の箱へ矢印（箱の縁まで縮める）。中央に「🔁 くり返し」。
3. timeline: y=CY0+1.25 に横線（太さ4、右端に矢印）。等間隔 step=CW/n の中心に丸（0.34、塗り c、白枠）。丸の上に value（時期）を太字 c で、下に短い縦線、その下に箱（幅 step−0.3、高さ2.3、value 以外を表示）。
4. tree: 1つ目を上中央の箱3.6×1.25（塗り c、文字は白）。残りは下段に間隔0.3で横並び（高さ2.0）。親から中間の高さまで縦線、横線でつなぎ、各子へ矢印。
5. compare: 列ごとに PALETTE の色。見出し箱（高さ1.25、塗りその色、文字白）。その下に points を1行ずつ（行の高さ=min(0.75,(CH−1.25−0.15)/行数−0.1)、角なし、塗り tint(色,.9)）。rows があれば左に幅1.9の行見出し（BG_SOFT、太字 SUB）。
6. cards: 4個までは1行、それ以上は2行。間隔0.3、高さは最大3.2で縦中央。白地・枠 c（2pt）。value を大きく（big_value）。
7. bars: 左にラベル（幅3.0、右寄せ、アイコン+label）、棒の長さ=(CW−3.0−1.6−0.3)×value/最大値（角なし、塗り c）、棒の右に値+単位（太字 c）。
8. matrix: 左に軸用の幅1.0。L字の軸（下と左、矢印付き、SUB）。2×2の箱（間隔0.2、角なし、1つ目は c、他は PALETTE の別の色）。x_axis を下中央、y_axis を左に270度回転して置く。
9. decision: 左に判断のひし形3.7×2.7（塗り c、文字白、縦中央）。右端に幅5.0の分岐先の箱を縦に並べる（高さ=min(1.25,…)、間隔0.25）。分岐先ごとに PALETTE の別の色を使い、箱は塗り tint(その色,.88)・枠その色・文字は INK（ベタ塗りにしない）。ひし形の右の頂点から、0.35右で折れ曲がる線（色 c、太さ2.5）で各分岐先へつなぎ、最後の横線だけに矢印。その横線の上に when を、その分岐先の色の太字で左寄せに書く。
10. swimlane: 左に幅1.8の担当者の列（各レーンを PALETTE の色で塗り、白字でアイコン+名前）。レーンの高さ=CH/レーン数で、背景を BG_SOFT と白で交互に塗る。手順は左から1列ずつ（列幅=(CW−1.8)/n、箱の幅=列幅−0.45、高さ=min(レーン高−0.3,1.2)）、lane のレーンに置く。白地・枠はそのレーンの色。次の手順へ矢印。レーンが変わるときは「横→縦→横」の折れ線で、最後の横線に矢印。
11. beforeafter: 左（変更前）の見出しはグレー 7B8794、右（変更後）は c、文字白。間に幅0.8で太い矢印（太さ5）。points を行ごとに左右に並べる。左（変更前）の行はいつも tint(グレー,.88)・文字 SUB。右は、値が違う行は右側を tint(c,.72)・太字・枠 c にし、間に「➜」を置く。同じ行は tint(c,.92)。rows があれば左に行見出し。
12. table: columns を見出し行（高さ0.5、塗り c、白の太字）。列幅は1列目が他の1.3倍。各行の高さ=min(0.6,(CH−0.5)/行数−0.05)、塗りは tint(c,.9) と BG_SOFT を交互。1列目は太字で、icon があれば前に付ける。行全体を item 番号にする。

どの箱にも、その箱が表す要素の番号を item に入れてください（HTML でクリックすると詳細が開くため）。書けたら「できた」とだけ答えてください。
```

---

## 【プロンプト4】ページの組み立て

```
render.py に build_pages(spec, gaps) を足します。ページの並びは「全体マップ1枚 → 説明スライド → 網羅チェック（10件ずつ）」です。

■ 全ページ共通の上部ナビ（高さ0.55、塗り NAV_BG）
- 左に「⌂ 全体マップ」ボタン（1.35×0.39、押すと1枚目へ）。
- 続けて章のタブ（幅=max(1.1, 文字幅+0.45)、間隔0.1）。今いる章は章の色、ほかは 3E4C59。押すとその章の最初のスライドへ。
- 右に「✔ 網羅チェック」ボタン（押すと網羅チェックの1枚目へ）と、ページ番号「3 / 15」。
- ナビの下に進み具合のバー（高さ0.06、幅=SW×(今のページ/全ページ)、PALETTE[0]）。

■ 1枚目：全体マップ
タイトル（最大32pt、左寄せ）、その下に「N 枚で説明 ・ 事実 M 件 ・ 資料 K 点　タイルを押すとその章へ」（13pt、SUB）。
章ごとのタイル（3個までは1行、それ以上は2行、間隔0.3、高さ最大3.6、塗り tint(章の色,.92)、枠は章の色2pt）。タイルの中は中央揃え（横も縦も）で、章の名前（28pt、章の色）と、その章のスライドを「p2 誰が関わるか」の形で最大5件（1行なら17pt、2行なら14pt、SUB）。押すとその章の最初のスライドへ。

■ 説明スライド
ナビ、タイトル（y=0.75、最大28pt、左寄せ）、型のレイアウト、takeaway（y=6.2、高さ0.62、角なしの四角、左寄せ、「→ 」+結論、22pt太字、章の色、塗り tint(章の色,.9)）。
最下部に「出典: 」+そのスライドの facts の src を重複なしで「、」区切り（10pt、MUTED）。右下に「詳細はノート欄」（HTML では「図をクリックで詳細」に差し替える）。
ノート欄には item ごとに「■ ラベル: detail [F1: 事実の文（出典）]」を書く。

■ 網羅チェック
見出し「網羅チェック　13 / 13 件を図で説明」（未説明があれば赤）。
表の列: ID(0.7) / 資料に書かれていること(7.6) / 出典(2.0) / 説明しているページ(1.83)。見出し行は SUB に白字。行の高さ0.42、交互に BG_SOFT と白。
「説明しているページ」は「p3、p10」のように重複なしで1つのセルにまとめ（文字は fit で12ptから8ptまで縮める）、セルを押すと最初のページへ飛ぶ。未説明の行は全体を tint(RED,.85) にして「未説明」と赤で書く。

各ページは {図形リスト, ノート, タイトル, 元のスライド} として返してください。書けたら「できた」とだけ答えてください。
```

---

## 【プロンプト5】PPTX と HTML の書き出し

```
render.py の最後の部分です。

■ write_pptx(pages, path)（python-pptx）
- スライドサイズ 13.333×7.5 インチ、白紙レイアウト（slide_layouts[6]）。先に全ページ分のスライドを作り、そのあと図形を描く（リンク先のスライドが必要なため）。
- box: round=角丸四角（角の丸み=min(0.5, 0.15/短い辺)）、rect=四角、ellipse=楕円、diamond=ひし形、none=四角で塗りも枠も無し。影は消す（shadow.inherit=False）。文字枠は折り返しあり・上下中央・左右の余白0.06インチ。行ごとに段落を作り、揃えを設定する。
- フォント: 各 run に名前・サイズ・太字・色を設定し、さらに rPr の a:ea と a:cs にも同じ書体名を入れる（日本語のフォント指定のため）。絵文字の行は Segoe UI Emoji、それ以外は Meiryo UI。
- link があれば shape.click_action.target_slide にそのスライドを入れる。
- line: 直線コネクタ。head なら ln 要素に a:tailEnd type="triangle" を足す。
- ノート欄に notes を入れる。

■ write_html(pages, spec, path)
- 1つの HTML ファイルで完結させる（外部の読み込みなし）。1インチ=96px、ページは1280×720の section。
- 図形は図形リストの順に重ねる。box は絶対配置の div（flex で縦に並べて中央揃え、文字サイズは pt×4/3 px）。round は角丸12px、ellipse は丸、diamond は clip-path でひし形。line は全面サイズの svg に line 要素と矢印の marker。
- link のある div は data-link、item のある div は data-item を持つ。
- 画面に合わせて縮小する（scale=min(画面幅/1420, 画面高/770)）。一度に1ページだけ表示。
- 操作: ← → / スペース / PageUp・PageDown で前後、Home・End、M で全体マップ、左右に大きな矢印ボタン、URL の #3 で3ページ目を開く。下に操作の説明を小さく表示。
- data-link を押すとそのページへ。data-item を押すと、同じ要素の箱を青枠で強調し、ページ下部に黒い吹き出しで「ラベル　detail」と、その下に関連する事実（「F1: 事実の文（出典）」）を出す。✕、Esc、余白のクリックで閉じる。
- 印刷すると全ページが1ページずつ出るようにする（@media print）。

■ main
引数: spec, --out（既定 explainer）, --format（both/pptx/html、既定 both）, --allow-gaps。
normalize → check → 警告を表示 → 未説明の fact があり --allow-gaps でなければエラーに加える → エラーがあれば一覧を出して終了コード1。
python-pptx が無い（ImportError）なら注意を出して HTML だけ作る。
最後に「OK: 15 ページ、事実 17/17 件を説明 → x.pptx、x.html」と表示。

ここまでで render.py を完成させ、文法エラーが無いか確認してください（python -m py_compile）。結果だけ教えてください。
```

---

## 【プロンプト6】テストと ZIP

```
次のテスト用 spec.json で render.py を実行し、PPTX と HTML を作ってください。

{"title":"経費精算のしくみ（テスト）","docs":[{"id":"D1","name":"規程.pdf"}],
"facts":[{"id":"F1","text":"申請は発生日から30日以内","src":"D1 p2"},{"id":"F2","text":"5万円以上は部長、未満は課長が承認","src":"D1 p4"},{"id":"F3","text":"経理部が確認し毎月25日に入金","src":"D1 p5"},{"id":"F4","text":"宿泊上限は12000円、日当は3000円","src":"D1 p7"},{"id":"F5","text":"法人カードは立替不要","src":"D1 p8"},{"id":"F6","text":"2026年4月に期限を60日から30日に短縮","src":"D1 改定"},{"id":"F7","text":"操作の問い合わせは情報システム部（内線1234）","src":"D1 p9"}],
"sections":[{"id":"S1","label":"流れ"},{"id":"S2","label":"ルール"}],
"slides":[
{"id":"a","section":"S1","type":"flow","title":"申請から入金まで","takeaway":"入金は毎月25日","items":[{"label":"申請","icon":"📝","detail":"30日以内","facts":["F1"]},{"label":"承認","icon":"✅","facts":["F2"]},{"label":"入金","icon":"💴","facts":["F3"]}]},
{"id":"b","section":"S1","type":"decision","title":"誰が承認するか","items":[{"label":"金額は？","icon":"💴","facts":["F2"]},{"label":"部長","when":"5万円以上","facts":["F2"]},{"label":"課長","when":"5万円未満","facts":["F2"]}]},
{"id":"c","section":"S1","type":"swimlane","title":"誰が何をするか","lanes":[{"label":"申請者","icon":"🙋"},{"label":"経理部","icon":"🏦"}],"items":[{"label":"申請","lane":"申請者","facts":["F1"]},{"label":"確認","lane":"経理部","facts":["F3"]},{"label":"入金","lane":"経理部","facts":["F3"]}]},
{"id":"d","section":"S1","type":"timeline","title":"期限","items":[{"label":"発生","value":"0日目","facts":["F1"]},{"label":"申請期限","value":"30日以内","facts":["F1"]}]},
{"id":"e","section":"S2","type":"bars","title":"上限額","items":[{"label":"宿泊","value":12000,"unit":"円","facts":["F4"]},{"label":"日当","value":3000,"unit":"円","facts":["F4"]}]},
{"id":"f","section":"S2","type":"compare","title":"払い方","rows":["立替"],"items":[{"label":"法人カード","points":["不要"],"facts":["F5"]},{"label":"立替払い","points":["必要"],"facts":["F5"]}]},
{"id":"g","section":"S2","type":"beforeafter","title":"4月の変更","rows":["申請期限"],"items":[{"label":"変更前","points":["60日以内"],"facts":["F6"]},{"label":"4月〜","points":["30日以内"],"facts":["F6"]}]},
{"id":"h","section":"S2","type":"table","title":"窓口","columns":["内容","窓口","内線"],"items":[{"cells":["操作","情報システム部","1234"],"facts":["F7"]},{"cells":["入金","経理部","5678"],"facts":["F3"]}]},
{"id":"i","section":"S2","type":"matrix","title":"判断","x_axis":"金額 小→大","y_axis":"緊急 低→高","items":[{"label":"通常","facts":["F2"]},{"label":"事前申請","facts":["F2"]},{"label":"通常","facts":["F2"]},{"label":"部長承認","facts":["F2"]}]},
{"id":"j","section":"S2","type":"cards","title":"覚える数字","items":[{"label":"期限","value":"30日","facts":["F1"]},{"label":"部長承認","value":"5万円〜","facts":["F2"]}]},
{"id":"k","section":"S2","type":"tree","title":"関係者","items":[{"label":"規程","facts":["F2"]},{"label":"申請者","facts":["F1"]},{"label":"経理部","facts":["F3"]}]},
{"id":"l","section":"S1","type":"cycle","title":"差し戻し","items":[{"label":"申請","facts":["F1"]},{"label":"差し戻し","facts":["F2"]},{"label":"再申請","facts":["F1"]}]}]}

確かめること:
1.「OK: 14 ページ、事実 7/7 件を説明」と出る。
2. F7 を全ての item から消すとエラーで止まる（確認したら元に戻す）。
3. 可能なら各スライドを画像にして、文字のはみ出し・重なり・矢印のずれが無いか見る。
問題があれば直してください。

最後に、SKILL.md・references/spec-format.md・references/example-spec.json（このテスト用 spec）・scripts/render.py を、SKILL.md が一番上に来る形で visual-knowledge-explainer.zip にまとめ、ZIP とテストの PPTX・HTML のダウンロードリンクをください。
```
