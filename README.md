# 公募のAIルール一覧

「この賞は、AIを使って応募してよいのか」。日本の公募・賞100件の要項を読み、答えを4つの区分にそろえたデータです。

検索ページ：https://sousaku-note.github.io/koubo-ai/

## なぜ作ったか

AIを使って出せる公募を探したとき、規定の書き方も載っている場所も賞ごとに違い、要項を1つずつ読む必要がありました。
同じ主催者でも賞ごとに扱いが違うので、会社名からは推測できません。たとえばKADOKAWAの賞は、4つの区分すべてに分かれています。

| 区分 | 意味 |
|---|---|
| 使ってよい | AIの利用を受け付けると書いてある、または使用を前提に申告だけを求めている |
| 補助だけ可 | 補助的な利用に触れ、その範囲で申告などを求めている |
| 禁止 | AIの使用、AIを使った作品、またはAIが作った画像や文章を受け付けないと書いてある |
| 記載なし | AIを使ってよいかの定めが要項のページに見当たらない（許可を意味しない）。使ったかどうかを答えさせるだけのものも含む |

区分のほかに、応募者がすぐ動けるように「申告が必要か」「どこに書くか」「制作の記録が要るか」も項目にしています。

規定は年ごとに動きます。前回までの要項が残っていた15の賞、37回分も読んだところ、9つの賞でAIの扱いが変わっていました。うち8つは「記載なし」から定めができた賞です。

## 使い方

| したいこと | 使うもの |
|---|---|
| 応募できる賞を探す | `index.html`（検索ページ） |
| 表計算ソフトで開く | `koubo-ai.csv` |
| プログラムやほかのデータと組み合わせる | `koubo-ai.ttl`、`koubo-ai.jsonld` |
| ブラウザでSPARQLを試す | `sparql.html` |
| 検索の仕組み（Oxigraph 0.4.11、MITライセンス。別の作者のソフト） | `oxigraph/` |
| 主催者として、AIの定めを要項に書く | `shusai.html`（要項に貼る文と、機械で読める形を作る） |

公募1件ごとにURLがあります（例：https://sousaku-note.github.io/koubo-ai/item/a001 ）。開くと人が読めるページが出て、中に同じ内容のJSON-LDが入っています。

## データの形

- `k:Award`（回をまたいで続く賞）← `k:Koubo`（募集1回分）
- `k:Award` ← `k:RuleSnapshot`（前回までの要項から読み取った扱い。15の賞、37回分）
- 区分はSKOSの概念。用語の説明は `vocab.html`

つなげている外のデータ：

- ウィキデータ：賞と主催者
- 国立国会図書館 Web NDL Authorities：主催者38件
- DBpedia Japanese：賞と主催者
- AIルール台帳（平沼英翔、CC BY 4.0、https://hidetohiranuma.github.io/ai-rules-lod/ ）：同じ公募5件と、区分どうしの対応。先に公開されていた同じ題材のデータで、両方を合わせて使えるようにしました

## 検索の例

AIを使ってよい公募を、締切が近い順に出す（SPARQL）。

```sparql
PREFIX k: <https://sousaku-note.github.io/koubo-ai/vocab#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?name ?deadline ?place WHERE {
  ?k a k:Koubo ; rdfs:label ?name ; k:rule k:allowed ; k:deadline ?deadline .
  OPTIONAL { ?k k:disclosurePlace ?place }
} ORDER BY ?deadline
```

`sparql.html` では、ウィキデータにある「賞の始まった年」と組み合わせる例も動かせます。

## 更新

月に1回、締切とAIの規定を見直します。元の表は1つのCSVで、作り直しは1つの手順で済みます。過去の回の行は消さずに残し、規定の移り変わりを追えるようにします。

## 注意

- 区分は作成者の読み取りです。応募の前に、必ず要項の原文を確認してください。
- 「確認方法」が「公式」でない行は、主催者の原文をまだ確かめていません。
- 100件は選んで集めたもので、すべての公募の割合を表すものではありません。
- 調査と作成にAI（Claude）を使いました。

## 利用条件

CC BY 4.0（https://creativecommons.org/licenses/by/4.0/deed.ja ）。「sousaku-note」と書けば、自由に使えます。
