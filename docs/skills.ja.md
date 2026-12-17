<!-- English: [skills.md](./skills.md) — 片方を直したら、同じコミットでもう片方も直してください -->

# Hora Kit が乗っているスキル群

*[English](./skills.md)*

Hora Kit が持っているのは順序と関所です。**手順と合否基準はすべて別の場所** — スキルパッケージにあります。ドメインごとに分かれた4つの `hora-skills-ort-*` パッケージ（[`hora-skills-ort-core`](https://github.com/openreachtech/hora-skills-ort-core)・[`hora-skills-ort-renchan`](https://github.com/openreachtech/hora-skills-ort-renchan)・[`hora-skills-ort-furo`](https://github.com/openreachtech/hora-skills-ort-furo)・[`hora-skills-ort-support`](https://github.com/openreachtech/hora-skills-ort-support)）と、`-ort-renchan` と `-ort-furo` が peer に挙げるプロトコルパック [`hora-skills-protocols`](https://github.com/openreachtech/hora-skills-protocols) です。

このドキュメントはその境界の話です。なぜ在るのか、スキルはどうやってセッションに届くのか、どう参照するのか、無かったときどうなるのか。

---

## 目次

- [なぜ Hora Kit は手順を持たないのか](#なぜ-hora-kit-は手順を持たないのか)
- [スキルがセッションに届くまで](#スキルがセッションに届くまで)
- [hora のファイルは、これらのスキル名を書きません](#hora-のファイルはこれらのスキル名を書きません)
- [これらのパッケージが覆っている範囲](#これらのパッケージが覆っている範囲)
- [Hora Kit が最も強く寄りかかっているもの](#hora-kit-が最も強く寄りかかっているもの)
- [その作業を扱うものが無いとき](#その作業を扱うものが無いとき)
- [次に読むもの](#次に読むもの)

---

## なぜ Hora Kit は手順を持たないのか

同じ規約を書いた文書が2つあれば、必ず食い違います。**問題は「いつ」と「誰かが気づくか」だけです。**

```
hora-skills-ort-* 「stub resolver は server/graphql/resolvers/<audience>/stub/ に置く」
                       │
                       │  パッケージが更新される。パスが変わる。
                       ▼
Hora Kit          「stub resolver は server/graphql/resolvers/<audience>/stub/ に置く」
                       ↑
                  そのまま、自信満々のまま、間違いになる
```

**写しは、自分が古くなったことを知らせません。** 書かれた日と寸分違わず権威ある文面のままで、それに従ったエージェントは**自信をもって間違った場所に**成果物を置きます。

したがって Hora Kit の規則は絶対です。

> **`hora-skills-ort-*` パッケージのスキルが既に持っている手順・規約・合否基準を、hora skill 側に書いてはならない。「何をする作業か」を書いて委譲すること。**

これは `/hora-setup` が boilerplate に対して既に採っている考え方と同じです：**実物を読め。今そう書いてあることを焼き込むな。** ここでの実物はパッケージです。

### それぞれが所有するもの

| | 所有するもの | 例 |
|---|---|---|
| **Hora Kit** | 何がいつ起きるか。次に進む前に何が真でなければならないか | *「関所4は、この機能が足す全操作にスキーマ準拠の stub が存在したら通過」* |
| **`hora-skills-ort-*` パッケージ** | どうやるか。何をもって「ちゃんとできた」か | *「stub は `stub/{queries,mutations}/` に置き、スキーマを写し、DB アクセスを持たず、実装 resolver とクラス名を共有する」* |

**2つの文は重なりません。** それが判定基準です — Hora Kit のある行が、パッケージと突き合わせて「食い違っている」と判定できてしまうなら、その行は Hora Kit にあるべきではありません。

---

## スキルがセッションに届くまで

Claude Code がスキルを見つけるのは、セッション自身の `.claude/skills/` だけです。パッケージのスキルは `node_modules/` にあり、そこはその場所ではありません。**コピーする手順が無ければ、パッケージが配るものは全部見えないままです。**

`npm install` が、このリポジトリ自身の `postinstall` を通してそのコピーを実行します。

```json
"hora:init": "sh scripts/hora-init.sh",
"postinstall": "npm run hora:init"
```

`scripts/hora-init.sh` は、まず `hora-core install` を走らせ、次に `node_modules/` の下で見つけたすべての `@openreachtech/hora-skills-*` について `<パッケージ名> install` を走らせます。そのあと、すべての `@openreachtech/hora-addon-*` を2段で装備します。各 add-on の `install --only skills` を先に、次に各 add-on の `install --only wings` です。次に `kit/skills/` の skill を置き、`hora-core resolve` で終えます。**add-on の wing は、すべての skill が揃うまで待ちます。** wing が、ほかの add-on の入れる skill を広げることがあるからです。**パッケージは列挙せず、名前で見つけます。** なので、devDependencies にパッケージを足せば、次の `npm install` で装備され、ほかに書き換えるものはありません。コマンドの名前がパッケージ名と違うパッケージがあれば、装備しないまま素通りさせずに、そこで止まります。

```
node_modules/@openreachtech/hora/dist/agents/<agent>.md   ─>  .claude/agents/<agent>.md
node_modules/@openreachtech/hora/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-core/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-renchan/dist/skills/<skill>/  ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-furo/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-support/dist/skills/<skill>/  ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-protocols/dist/skills/<skill>/    ─>  .claude/skills/<skill>/
                          そのままコピー。改名も書き換えもしない
```

- パッケージ6つ、ペイロード2種、行き先は1つ。 `@openreachtech/hora` が hora の skill と agent を運び（`/hora` 自身もその1つです）、4つの `hora-skills-ort-*` パッケージがそれらの委譲先である手順を、ドメインごとに1パッケージずつ運び、`hora-skills-protocols` がバックエンドとフロントエンドの間で取り決めるプロトコルのスキルを運びます。いずれも平坦な1つの `.claude/skills/` に並んで着地します。`hoc-`/`hor-`/`hof-`/`hos-`/`hopr-` の接頭辞はそのためにあります
- **`npm install` だけで足ります。** 引数なしの `npm install` はフックを再実行するので、更新されたパッケージも追随します。コマンドラインでパッケージを名指しした場合は再実行されないため、そのときは `npm run hora:init` で配り直します
- **各コマンドは再実行可能です。** 自分の前回の実行が入れたもの（`hora-core` は `.hora/equip-core.json`、スキルパッケージはそれぞれ `.hora/<パッケージ名>.json` に記録）と、自分が配る名前を持つものを先に削除してから、新しくコピーします。パッケージが改名・削除したスキルは残留しません。`.claude/skills/` に置いた自前のスキルも、パッケージが配るものと同じ名前なら削除されます。案件自身のスキルを `kit/skills/` に置き、最後に配置する（後述）のはそのためです
- **リポジトリの clone を待ちません。** 4つの `hora-skills-ort-*` パッケージはこのリポジトリ自身の devDependencies で、`hora-skills-protocols` はその peer として npm が隣に入れるので、ここで `npm install` が済んでいればどれも使えます
- **このリポジトリを npm workspace のメンバーにはしません。** `hora:init` が装備するのはこのリポジトリ自身の `node_modules/@openreachtech/` にあるパッケージですが、`hora-core resolve` は親の `node_modules` に巻き上げられたパッケージも見つけます。そのため、スキルパッケージを workspace のルートへ巻き上げる install をすると、`resolve` は `is installed but not equipped` で止まります。hora リポジトリは独立したリポジトリとして、自分の `npm install` で入れてください
- **コピーは gitignore 済みで、ルートの lint からも除外されています。** どちらも `.claude/agents/` と `.claude/skills/` の全体を無視する形で、名前パターンは使いません（理由は [`skill-matching.ja.md`](./skill-matching.ja.md#名前のうち読む価値があるのは接頭辞だけです)）。名指しで戻すものは1つもありません。案件が自分で書く skill は `kit/skills/` に置き、フックがそのコピーを他と同じようにここへ配置するからです。生成物であって、ここで書いたものではありません

配置されるのはこれらで、もう1つは置かれた場所のまま読まれます。 **`@openreachtech/hora-ecosystem`** — 同じくこのリポジトリの devDependency で、関所5が「新しく書く前に」確認する社内パッケージのカタログです。どこにも配置されず、`node_modules/` の中でそのまま読まれます。レイアウトはパッケージ自身が自由に変えるものです（[`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md) の関所5）。

---

## hora のファイルは、これらのスキル名を書きません

**スキル名はパッケージのものであり、パッケージはそれを自由に変えられます。** だから hora のファイルはスキル名を書き留めません。関所は作業を述べ、配備されたスキルは自分が何を扱うかを自身の `description:` で述べ、本体セッションが実行時にその2つを突き合わせて、選んだものを記録します。突き合わせの仕方、エージェントに何が届くのか、名前のうちなぜ接頭辞だけが読む価値を持つのかは [`skill-matching.ja.md`](./skill-matching.ja.md) にあります。

---

## これらのパッケージが覆っている範囲

**これは見取り図であって、目録ではありません。** 権威ある一覧は、配備後の `.claude/skills/` が持っているものです。

```bash
ls .claude/skills/
```

そして「関所 → 委譲するスキル」の権威ある対応は [`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md)、「仕様ステージ → 委譲するスキル」は [`stages.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-spec/references/stages.md) です。**どちらも意図的にここには再掲しません** — あの表の2つ目の写しは、まさにこのドキュメント全体が扱っている食い違いそのものになります。

### `hor-` — バックエンド（renchan）

| 領域 | 覆う範囲 |
|---|---|
| **データベース** | 論理設計、migration、model、seeder、名前付き subquery |
| **GraphQL** | SDL と audience ごとのスキーマ、サーバーエンジン、query / mutation / subscription resolver、入力バリデータ、共有の resolver コンテナ、**stub resolver** |
| **REST** | RESTful renderer のアーキテクチャ |
| **実行配置** | その処理がリクエスト経路か、post-worker か、バックグラウンドジョブかを決め、実装する |
| **型と定数** | `.d.ts` 宣言ファイルと、定数の規約 |
| **外部連携** | 外部 HTTP/REST API クライアント |
| **設計パターン** | `else-if` の連鎖を置き換える strategy の三点セット |
| **AI 機能** | エージェント構造とループ、複数 LLM プロバイダ、light RAG、プロンプト文書ストア |
| **セキュリティ** | リポジトリ全体の read-only 監査。指摘を出すだけで何も直さない |
| **テスト** | テストの置き場所、実行順の保証、ローカル E2E コンテナ群 |

### `hof-` — フロントエンド（Furo / Nuxt）

| 領域 | 覆う範囲 |
|---|---|
| **フレームワーク** | Nuxt/Furo の構造、環境変数、context パターン、クラスとしてのユーティリティモジュール |
| **コンポーネント** | ボタン、ダイアログ、テーブル、セレクト、タブ、トースト、ステッパー、エディタほか多数。加えて**作ってはいけないもの** |
| **スタイル** | CSS 規約、レイヤー、単位、カスタムプロパティ、プロパティ順、`z-index`、余白、アニメーション |
| **API クライアント** | GraphQL の操作と生成型。RESTful クライアントの三点セット |
| **エラー処理** | バックエンドのエラーコードを利用者向けメッセージに写像する |
| **UI/UX** | プロジェクト context ファイル、構造的に正しい UI の生成、既存出力の監査 |
| **検収** | **受入レビュー**と、恒久的な E2E シナリオ仕様 |

### `hoc-` — コア（どちらの面でも）

| 領域 | 覆う範囲 |
|---|---|
| **コーディング規約** | クラス、メンバー、宣言、モジュール、命名、スコープ、文、非同期、エラー、コメント、JSDoc、契約 |
| **要件定義** | 粗い依頼を、検証可能な要件定義書に変える |
| **進捗** | 実装中の状態を、見えるかつ正直に保つ |
| **テスト** | Jest の書き方と、**テストを弱めずに**スイートを緑にすること |
| **git** | コミット規約 |
| **ドキュメント** | README、ドキュメント、ライセンス、スキル自身の更新 |

### `hos-` — サポート（コードの周り）

| 領域 | 覆う範囲 |
|---|---|
| **説明** | AI が既に出した答えを、流れを追っていない読み手のために、図を交えた平易な言葉へ書き直す |
| **利用者マニュアル** | 稼働環境を機能ごとに辿り、利用者が読む HTML マニュアルを製品バージョンに紐づけて書き出す |
| **スキル化** | 決着した会話をスキルにし、その命名と配置はスキル作成の規約へ渡す |

---

## Hora Kit が最も強く寄りかかっているもの

4つの関所は、パッケージの特定の1点の周りに建っています。**名前ではなく作業で挙げます** — 上の規則はこのページにも適用されます。

| 作業 | 関所 | なぜ設計を形づくっているか |
|---|---|---|
| **stub API を書くこと** | **4** | フロントエンドゲートが本物の API を待たない理由。stub は実装 resolver とクラス名・interface を共有するので、関所16 は書き直しではなくエンドポイントの切り替えになる |
| **セキュリティ監査** | **8** | 設計上 read-only。だからこの関所は **verifier エージェント**で走る。見つけることと直すことは別の行為 |
| **ローカル E2E 環境の構築** | **17** | これ無しに検収は成立しない。だから 18 の中の一手順ではなく、独立した関所になっている |
| **受入レビュー** | **18** | 検収の合否基準はすべてここにある。`/hora-accept` が足すのは対象範囲・順序・記録だけ |

3つがそれに次ぎます。**要件定義**は関所1を支え、**共有 UI/UX コンテキスト**は UI 生成器と UI 監査の両方が読むファイルを作り、**テスト実行**は「落ちているスイート」がテストを緩めることで直されない理由です。

---

## その作業を扱うものが無いとき

description で突き合わせることは、改名の問題を消しますが、**削除**の問題は消しません。関所が述べた作業を、配備されたどのスキルも扱っていないことはあります — パッケージが削除した、範囲を狭めた、あるいは元から無かった。

**そう言って、それ無しで続けてください。推測で代用しないでください。**

| | 理由 |
|---|---|
| 誰も扱っていない作業 | **名前ではなく作業で報告する。** 規約無しで走った関所は、何とも突き合わせていない成果物を生んでいます |
| 欠けた手順をその場で作る | **駄目です。** それは写し問題を、元より雑に、新規に作り直す行為です |
| 語感が近いスキルで代用する | **駄目です。** description で突き合わせるのは、まさにそれを防ぐためです。惜しい取り違えは、欠落より悪い —「合格」を報告してしまうからです |
| `/hora-accept` | その実行の記録に欠落として残します。**手順が欠けた実行は「注釈付きの合格」ではありません** — 部分的な実行であり、記録がそう言わなければなりません |

**見るべき兆候は、マッチ数の減少です。** 毎回マッチしたものを記録しているので、以前は5つマッチしていた関所が3つになれば、それが差分として現れます。書き留められた名前には決してできなかったことです。

---

## 次に読むもの

| | |
|---|---|
| 各関所が何の作業を委譲するかの権威 | [`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md) |
| 関所がスキル名を書かずにスキルへたどり着く仕組み | [`skill-matching.ja.md`](./skill-matching.ja.md) |
| 境界の規則としての記述 | [`structure.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora/references/structure.md) の "The division of labor" と "No hora file ever names one of those skills" |
| なぜこの設計なのか | [`architecture.ja.md`](./architecture.ja.md) |
| 各コマンドが何をしているか | `hora-core` の [`commands.ja.md`](https://github.com/openreachtech/hora-core/blob/main/docs/commands.ja.md) |
