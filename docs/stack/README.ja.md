<!-- English: [README.md](./README.md)。片方を直したら、同じコミットでもう片方も直してください -->

# スタックの上書き

*[English](./README.md)*

**スタック・ハンドブックは origin パッケージが持ち、このディレクトリには案件がそれと違う点だけを置きます。** `@openreachtech/hora-skills-ort-renchan` と `@openreachtech/hora-skills-ort-furo` は、それぞれのページを `dist/stack/` に持っています。`hora-core resolve` はそのページ、このディレクトリ、`hora.stack.json` を読み、結果を `.hora/stack/resolved.json` に書きます。hora スキルはすべてこのファイルを読みます。何も変えない案件では、ここにはこのファイルだけが残ります。

**ここに残したものは、何も言わずにパッケージより優先されます。** 古い boilerplate から写したページは、パッケージが直した後も古い文面のまま効き続けます。パッケージと同じことしか書いていないページは、すべて削除してください。

## ここに置くページ

**`docs/stack/` の下のファイルは、パッケージの同じパスのページをファイル単位で置き換えます。** 置き換えはページ全体で、混ぜ合わせることはありません。

- `origins/<origin>.md`：その origin のテンプレートの出どころ、埋める値と置くファイル、届いた後に読むもの、環境に要るもの（jest の `--worker-memory` の値を含む）。置き換えるのはその origin のページだけです。
- `middleware.md`：既定のミドルウェアとバージョン、外してはならないもの。
- `artifacts.md`：API 操作の種類ごとに、実装の各層で何が生まれるか。

**`middleware.md` と `artifacts.md` は、すべての origin のページを一度に置き換えます。** 各 origin パッケージが同じパスに自分のページを持つからです。`node_modules/@openreachtech/hora-skills-ort-renchan/dist/stack/middleware.md` のようなパッケージのページから写し、その写しを直してください。写しの相対リンクはパッケージ内で隣にあったページを指すので、写しの中で直してください。

`.hora/stack/resolved.json` の各 origin の `pages` が、採用されたファイルを示します。そこに `docs/stack/` の下のパスがあれば、このディレクトリのページが効いています。

## origin 表の行

**この `README.md` の中で、最初の列見出しが `Origin` の表の行は、その origin の宣言をセル単位で上書きします。** `hora-core resolve` が読むのはこのファイルで最初に現れるその表だけで、`README.ja.md` は読みません。表のどの行も、見出しと区切りの行を含めて `|` で始めてください。`|` で始まらない行は表の一部として読まれません。このガイドはあえてその表を持たず、すべての origin がパッケージの宣言どおりに決まります。

- `Origin`：`renchan` や `furo` のような origin 名。
- `Role`：`backend`、`frontend`、`fullstack` のうちちょうど1つを書いたとき、宣言された役割を置き換えます。
- `Boilerplate`：`owner/repository` 形式の名前を書いたとき、テンプレートのリポジトリを置き換え、宣言されたタグの範囲は残します。`none` で始まるセルはテンプレートを取り除き、`/hora-setup` はその行に既存のリポジトリを取り込みます。

**インストールされたどのパッケージも宣言していない名前の行も origin になりますが、テンプレートも既定のプロトコルも持ちません。** `/hora-setup` はその行に既存のリポジトリを取り込むので、仕様書のリポジトリ構成でその行に `Directory` を書く必要があります。ここに `origins/<origin>.md` も必要です。origin のページがない origin では `/hora-setup` が止まるからです。

## `hora.stack.json`

**このファイルは任意です。** 無ければ、インストールされた origin がすべて選ばれ、レイアウトは `multi-repo`、既定のプロトコルは backend の origin のものになります。renchan と furo がインストールされていれば `graphql@1` になるので、この boilerplate から作った案件にはファイルは要りません。

ファイルが要るのは次の3つの場合です。

- backend の origin を2つ以上インストールしている。`resolve` が止まり、どれを使うかを尋ねるため
- インストールしたより少ない origin を選ぶ
- backend の既定のプロトコルを消費しない frontend がある。すべての frontend が消費する `defaultProtocol` をファイルが書くまで `resolve` が止まるため

ファイルはこのリポジトリのルートに置き、6つのキーをすべて持ちます。次の例は renchan を backend に、furo の frontend を1つ選びます。

```json
{
  "schemaVersion": 1,
  "topology": "spa",
  "backend": "renchan",
  "frontends": ["furo"],
  "defaultProtocol": "graphql@1",
  "layout": "multi-repo"
}
```

`resolve` は、キーが欠けているとき、名前がインストールされた origin でないとき、`defaultProtocol` を backend が提供しない、または frontend が消費しないときに止まります。各フィールドは hora-core の [`stack-formats.ja.md`](https://github.com/openreachtech/hora-core/blob/main/docs/stack-formats.ja.md) に、スキーマは `node_modules/@openreachtech/hora/docs/schemas/hora-stack.schema.json` にあります。

## Django と Next.js のパックに替える

**renchan と furo の代わりに Django の backend と Next.js の frontend を使う案件は、2つの origin パックを入れ替えます。** 必要なのは、スタックのページを持つ最初のリリースである `@openreachtech/hora-skills-ort-django` 0.1.1 以降と、`@openreachtech/hora-skills-ort-nextjs` 0.1.0 以降です。どちらも `horaKit` に `>=1.1.0 <2.0.0` を宣言し、`action-call@1` と `rest@1` を提供または消費し、既定は `action-call@1` です。

**何かをインストールしたり resolve したりする前に、まず `hora.stack.json` を書きます。** renchan や furo を挙げたままのファイルは、そのパックを外した時点で `resolve` を `renchan is not an installed origin` で止めます。ルートに次のファイルを置き、既にあるファイルは置き換えてください。

```json
{
  "schemaVersion": 1,
  "topology": "spa",
  "backend": "django",
  "frontends": ["nextjs"],
  "defaultProtocol": "action-call@1",
  "layout": "multi-repo"
}
```

そのうえで、古いパックのコマンドが残っているうちにそのスキルを取り除き、パッケージを入れ替えてから、新しいパックを配備します。

```sh
npx --no hora-skills-ort-renchan uninstall
npx --no hora-skills-ort-furo uninstall
npm uninstall @openreachtech/hora-skills-ort-renchan @openreachtech/hora-skills-ort-furo
npm install --save-dev @openreachtech/hora-skills-ort-django@^0.1.1 @openreachtech/hora-skills-ort-nextjs@^0.1.0
npm run hora:init
```

**パッケージを名指しするコマンドは `postinstall` を走らせません。** そのため最後の行まで何も resolve されず、その時点ではファイルとパックが一致しています。`hora:init` はパックを名前で見つけるので、スクリプトは直さなくて済みます。`.hora/stack/resolved.json` が backend に `django`、frontend に `nextjs` を挙げていることを確かめてください。

**この2つの origin だけがインストールされていれば、ファイルが無くても `resolve` は同じスタックを選びます。** Django の既定のプロトコルを Next.js が消費するからです。ファイルは、後で別の origin パックを入れたときにもその選択を保ち、以前の設定が残したファイルを置き換えます。
