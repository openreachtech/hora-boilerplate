<!-- English: [renchan.md](./renchan.md) — 片方を直したら、同じコミットでもう片方も直してください -->

# Origin `renchan` — backend リポジトリ

*[English](./renchan.md)*

宣言された origin が `renchan` の行についてリポジトリを作り初期化するために、`/hora-setup` が知る必要のあること。git の扱いそのもの — 最新タグの取得、履歴の破棄、リポジトリがどのブランチで始まるか — は kit 自身のもので、ここには書き直しません。

## どこから来るか

```
https://github.com/openreachtech/renchan-boilerplate.git
```

**最新タグを取得する。`main` の HEAD は決して取らない。** バージョンが管理の単位なので、リリースされた状態を取ります:

```bash
git ls-remote --tags --sort=-v:refname \
  https://github.com/openreachtech/renchan-boilerplate.git | head -5
```

boilerplate は `package.json` の `version` を `0.0.0` のままにし、本当のバージョンを git タグで管理しています。`release.yml` は導出したバージョンを、`package.json` に対してではなく、push 済みのタグに対して検査します。**バージョンを運ぶのはタグです。**

**取得するのはタグの木で、クローンは決してしない。** クローンは boilerplate の履歴を `.git` に入れて持ち込み、それを後で消さなければならなくなります。タグの archive は同じ木を運び、`.git` は持ちません:

```bash
curl -fsSL https://codeload.github.com/openreachtech/renchan-boilerplate/tar.gz/refs/tags/<tag> \
  | tar -xz --strip-components 1 -C <dir>
```

archive は最上位に `<repository>-<tag>/` というディレクトリを 1 つ持ち、`--strip-components 1` がそれを外します。**中身は、そのタグをクローンしたときの木と同じです。** ただし、boilerplate が `.gitattributes` でファイルに `export-ignore` を付けていれば、そのファイルは archive から外れます。

**リポジトリは公開されている**ので、認証情報なしで取得できます。private の boilerplate は、代わりにセッション自身の GitHub のログインで取得し、同じ木になります:

```bash
gh api repos/<owner>/<repository>/tarball/<tag> | tar -xz --strip-components 1 -C <dir>
```

すでに存在するディレクトリは、どんな経緯であれ、取得済みとして扱われます。

### スタックの概観

実物の木を読む前の目安 — 規約の記述では**ありません**:

| | 主な依存 |
|---|---|
| backend | express / graphql-http / graphql-ws / @graphql-tools/* / sequelize / mariadb / ioredis / pm2 |

**ミドルウェアを使うのは backend だけです。** 横で動くものは [`../middleware.md`](../middleware.md) を見てください。

## frontend が前提にしていること

**backend は、すべての operation で `multipart/form-data` を受け付けます。** furo の frontend は、ファイルを添えるかどうかにかかわらず、どの request もこの形で送ります（[`furo.md`](./furo.ja.md) の「backend への届き方」）。そのため multipart の parser は、upload を受ける operation が 1 つもなくても使われています。backend だけを読む監査には呼び出し元が見えませんが、外すと frontend からの request はすべて `415` になります。

## 何を埋めるか

### `package.json` — `name` と `description`

boilerplate は `"name": "TODO: fulfill here ❌️"` の状態で届きます。

```json
{
  "name": "<myproject>-backend",
  "description": "<spec から書き起こした 1 行の説明>"
}
```

**`"version": "0.0.0"` と `"private": true` はそのまま残します。** バージョンはタグが運び、`private` は誤 publish を防ぎます。

### `package.json` の `repository`・`homepage`・`bugs`

boilerplate は、この 3 つが `renchan-boilerplate` 自身を指した状態で届きます。そのままにすると、たどった人は boilerplate のリポジトリとその issue に行き着きます。

```json
{
  "repository": {
    "type": "git",
    "url": "git+https://github.com/<owner>/<repository>.git"
  },
  "homepage": "https://github.com/<owner>/<repository>#readme",
  "bugs": {
    "url": "https://github.com/<owner>/<repository>/issues"
  }
}
```

**`<owner>` は hora リポジトリの `origin` リモートが示すもの、`<repository>` はリポジトリ構成に書かれた行の名前です。** `git init` したばかりの行には、読むべき自分のリモートがありません。hora リポジトリに GitHub 上の `origin` が無いときは、代わりにフィールドを取り除きます。boilerplate を指すリンクは、どちらにしても誤りだからです。

**置き換えるのは、まだ `renchan-boilerplate` を指しているフィールドだけです。** ほかを指すフィールドは既に埋められたものなので残します。そのため後の実行は、3 つのどれも boilerplate を指さなくなった時点で、ここを通過します。

### `CLAUDE.md` の公開リポジトリ向けの節

boilerplate の `CLAUDE.md` は `## Names that must not appear` で始まります。この節は、リポジトリのどこにも会社・顧客・個人・製品の名前を書くことを禁じています。boilerplate 自身のリポジトリが公開されているからです。そこから作られるプロジェクトはたいてい非公開で、そこでこの節に従うエージェントは、spec が使う名前を中立的な言い回しに置き換えてしまいます。

**プロジェクトが公開でない限り、この節を取り除きます。** 節は見出しと、リポジトリが公開されているという記述で見分けます。ファイル内の位置では見分けません。`# CLAUDE.md` の見出しのほかにこの節しか無ければファイルごと消し、そうでなければ節だけを取り除きます。プロジェクトが公開かどうかは `/hora-setup` が確かめ、何をしたかも `/hora-setup` が記録します。

### `.env.development`

boilerplate の `.env.development` は**キーのみ・値は空**で届きます。値は `docker-compose.development.yml`(下記)と CI(`test-with-mariadb.yml`)に一致させます:

```
DATABASE_NAME=development
DATABASE_USERNAME=user
DATABASE_PASSWORD=password
DATABASE_DIALECT=mysql
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
```

**これらの値は MariaDB のものです。** 別のデータベースを挙げる spec は、[データベースの切り替え](#spec-が別のデータベースを指すとき)の手順に従ってこれらを変えます。

**実物の boilerplate が持ってくるキーに従うこと — 上記は目安です。** 同じ実行が compose ファイルと `.env.development` の両方を書くので、両者は構造的に一致が保証されます。

### spec が別のデータベースを指すとき

**spec の手動確認表が、MariaDB 以外を主データストアとして挙げるときに適用する。** 表が MariaDB を挙げる、または何も挙げない場合、上の値はそのまま残ります。後の実行は、`sequelize/config.cjs` の `live` が指す `dialect` と表のデータベースを比べ、既に一致している行は素通りします。

| データベース | `dialect` | ドライバーのパッケージ | CI のサービスイメージ | 既定ポート | ヘルスチェック |
| :-- | :-- | :-- | :-- | :-- | :-- |
| MariaDB | `mariadb` | `mariadb` | `mariadb:<version>` | 3306 | `mysqladmin ping` |
| MySQL | `mysql` | `mysql2` | `mysql:<version>` | 3306 | `mysqladmin ping` |
| PostgreSQL | `postgres` | `pg`, `pg-hstore` | `postgres:<version>` | 5432 | `pg_isready` |

`<version>` は表に書かれたサーバーのバージョンです。**この表に無いデータベースは stop-and-ask** で、dialect を推測しません。

**切り替えは 5 つの部分から成り**、すべて step 7 のほかの作業と同じ values コミットに書き込みます:

1. 新しい行のドライバーのパッケージを `npm install` する。
2. `config.cjs` を新しい dialect に向ける。`live` は認証情報をファイルに持つので、その `dialect` と `port` をファイルで変えます。`staging` と `production` は `DATABASE_DIALECT` と `DATABASE_PORT` を読むので、ファイルはそのままに、`.env.development` とプロセス環境を与えるものの側で値を変えます。
3. `test-with-mariadb.yml` のデータベースサービスを置き換える。`image:`、そのイメージがユーザー・パスワード・データベースに読む変数(`POSTGRES_*` または `MYSQL_*`)、公開ポート、`--health-cmd`、データベースを待って作成するステップです。required status check は job の `name:` で照合されるので `name:` は残し、ファイル名はデータベースに合わせて `test-with-postgres.yml` のように変えます。
4. `docker-compose.development.yml` と上の `.env.development` の値を同じ行に書き直す。イメージのバージョン、ポート、認証情報は CI のものと揃えます。
5. `config.cjs` のどのエントリも旧ドライバーの dialect を指さなくなった場合に限り、旧ドライバーを `npm uninstall` する。

**`development` は SQLite のまま。** boilerplate はこのエントリを意図的にファイルにしており、`db:refresh` もそれに依存するので、切り替えの対象は `live`、`staging`、`production`、CI です。development でサーバー型データベースを使いたいプロジェクトは、`development` エントリを `staging` と同じ形にし、`DATABASE_*` を `.env.development` から読ませます。`npm run db:teardown` は、そのエントリが既に使うドライバーで、上の表のどのサーバー型 dialect も Sequelize 経由で破棄します。

### どの env ファイルをコミットするか

**`.env.development` は、これらの値を入れたままコミットします。** env ファイルは 1 本の線の両側に分かれます — `/hor-security-audit` が持つのと同じ線を、同じ言葉で書きます:

| 側 | ファイル | コミット |
|---|---|---|
| **本番関連** | `.env`、`.env.production`、`.env.prod`、`.env.staging` | しない。`.env.staging` は客先に共有することがあるので、本番に準じる |
| **ローカル** | それ以外の環境ごとのファイル — `.env.development`、`.env.live`、`.env.live-local`、`.env.test` など | する。入れてよいのはローカルにしか届かない値だけ: `127.0.0.1` か `localhost` の接続先、仮の認証情報、CI やテスト用の DB の接続情報 |

**外部のホスト、実在する staging や本番の接続先、鍵の形をした値（API キー、token）は、ローカルの env ファイルに決して入れません。** 下の compose が仮の認証情報を持つのも同じ理由です: 公開するポートはすべて `127.0.0.1` なので、届くのはこのマシンだけです。

## 何を置くか

**boilerplate は起動スクリプト(`db:setup` / `db:seed:dev` / `db:refresh` / `dev`)を同梱していますが、docker / compose ファイルはありません — 足りないのはミドルウェアです。** 2 つのファイルを backend リポジトリ自身、その `.env.development` の隣に置きます。親には置きません: backend は独立したリポジトリで、誰かが単体でクローンし、親なしで作業するからです。

**すでに存在するファイルは決して上書きしない。** Hora Kit に採用されたリポジトリは、そのプロジェクトに調整された docker 一式を持っていることがとても多い。そのまま残し、どのプロファイルを提供しているかを読み、spec の手動確認表との差分を報告します。

### `docker.sh`

```bash
#!/bin/bash

# Bring the local middleware up or down for manual verification.
#
#   ./docker.sh start
#   ./docker.sh stop

COMPOSE_FILE='docker-compose.development.yml'
ENV_FILE='.env.development'

case "$1" in
  start)
    docker compose -f "$COMPOSE_FILE" --env-file "$ENV_FILE" up -d --wait
    ;;
  stop)
    docker compose -f "$COMPOSE_FILE" --env-file "$ENV_FILE" down
    ;;
  *)
    echo 'Usage: ./docker.sh start|stop' >&2
    exit 1
    ;;
esac
```

動詞は `start` / `stop` で、Docker の `up` / `down` ではありません。`--wait` はヘルスチェックを待つので、直後の `db:refresh` が起動途中で失敗しません。

**`--env-file` は明示的に `.env.development` を指します。** Compose の既定は `.env` を読みますが、`.env` は本番以外で触りません。

`compose.yaml` という名前にはしません。**名前がツールを名乗ってはいけない** — 既存のファイルはどれも自分の名を名乗っています(`eslint.config.js` / `jest.config.js` / `pm2.config.cjs`)。npm script でもありません: `.sh` は `npm install` の前でも動きます。

### `docker-compose.development.yml` — 全部入り・既定はオフ(`profiles`)

必要なものが**すでに書かれている**状態にして、イメージ名・バージョン・環境変数を二度と調べ直さなくて済むようにします。**コメントアウトではなく `profiles`** を使います。

| | コメントアウト | `profiles` |
|---|---|---|
| YAML として検証される | ❌ | ✅ `docker compose config` が通る |
| 有効化 | ファイルを編集 | 環境変数かフラグ |
| 実行がすべきこと | 行を探してコメントを外す | `.env.development` に 1 行 |

```
既定(プロファイルなし)   mariadb / redis
profiles                  elasticsearch / kafka / qdrant / minio
```

**Redis は Job 規約が乗るキューの必須依存**([`../middleware.md`](../middleware.md))なので、Job のあるプロジェクトは落とせません。

**値は直接書き込む。`.env` を参照しない。** `.env` は gitignore されており、クローン直後には存在しないことが保証されているので、参照した値は空になります。ホストは localhost に、ポートは固定します。

**すべてのポートを `127.0.0.1` で公開する。** `'3306:3306'` はマシンの全インターフェースに bind するので、パスワードが `password` のデータベースが、ラップトップの繋がったネットワーク — カフェやコワーキングの LAN — から到達可能になります。`'127.0.0.1:3306:3306'` はこのマシンにだけ届き、アプリケーションもツーリングも CI もどのみち loopback で接続します。プロファイルで有効化するすべてのサービスにも同じことが言えます。

```yaml
services:
  mariadb:
    image: mariadb:10.5.12          # CI と同じバージョン
    ports:
      - '127.0.0.1:3306:3306'   # loopback のみ: 全インターフェースには決してしない
    environment:
      MYSQL_USER: user
      MYSQL_PASSWORD: password
      MYSQL_DATABASE: development   # ファイル名と NODE_ENV に一致。CI の実物とは混ざらない
      MYSQL_ROOT_PASSWORD: password
```

spec の手動確認セクションに書かれたバージョン、つまり CI の `test-with-mariadb.yml` と一致するものを使います。**ローカルで通って CI で落ちる事態を避けます。**

### `.env.development` の `COMPOSE_PROFILES`

どのプロファイルを有効にするかは spec の手動確認セクションから決めます。

```
COMPOSE_PROFILES=minio
```

オブジェクトストレージを使う → `minio` を有効化。検索基盤が「今回は導入しない」→ `elasticsearch` はオフのまま。

**`.env` には決して書かない。** `docker compose config` を実行して `COMPOSE_PROFILES` が効いていることを確認し、結果を報告します。効かない場合は、`docker.sh` をプロファイルを引数に取る形へ変えます。

### `npm install`

値を埋め終わったリポジトリで実行します。

**`@openreachtech/hora-ecosystem` はこのリポジトリの `package.json` には入れません。** 親の devDependencies に 1 エントリあれば十分 — どちら側を実装していてもカタログは親から読めます。このリポジトリは独立した git リポジトリで、単体のチェックアウトに親の `node_modules` はありません: **カタログは開発のための参照資料であって、プロダクトの依存ではありません。**

## 届いたら何を読むか

木そのものが権威です — このハンドブックのどの記述も木を上書きしません。`CLAUDE.md` があればまずそれを読みます。その上で、最低限、次を掴みます:

```
ディレクトリ構成          何がどこに置かれるか
サーバーの分かれ方        複数サーバーがどう分離されているか。エントリポイントと pm2 設定
命名規約                  クラス・ファイル・テーブルがどう名付けられるか
テストの書かれ方          配置、命名、ヘルパー、モックのスタイル
既存の GraphQL スキーマ   SDL がどう書かれているか
登録のされ方              ディレクトリ走査で自動か、追記する集約ファイルがあるか
既存のモデル定義          sequelize がどう使われ、マイグレーションとどう対応するか
npm scripts               test / lint / db コマンドの名前
ローカル E2E 環境         同梱されているか(`e2e/docker/` スタックと up/seed/clean スクリプト)
```

**「登録のされ方」は特に注意に値します。** 登録がディレクトリ走査で自動なら、実装は自分のファイルを置くだけでよく、集約ファイル問題は丸ごと消えます。追記が必要なら、複数のチェックポイントが同じ 1 箇所を触ることになります。**確認する価値が最も高い項目です。**

## jest の worker 1 つが使うメモリ

**worker 1 つあたりのメモリ: `2048` MB。** `/hora-fast` はこの値を `--worker-memory` として `run-heavy.mjs` に渡します。これは worker 1 つの常駐メモリの上限です。script はファイルを 1 つ終えた時点で heap がこの値の 4 分の 1 を超えた worker を作り直し、各 worker の heap をこの値の 1.25 倍で抑え、空きメモリから jest の親プロセス分の 4 分の 1 を引いてその上限で割り、worker の数を決めます。

**推測ではなく実測の値です。** 803 ファイルの backend の suite は、この値と 4 worker で通り、各 worker の常駐メモリは 1.4 GB 未満、実行全体でも 5.3 GB 未満に収まりました。作り直しがないと、worker は 4 GB を超えて `Jest worker ran out of memory` で落ちました。

## 上流にまだ無いもの

気づいたことは報告する。上流を書き換えることは決してしない。

| 無いもの | 代替 |
|---|---|
| `docker.sh` / `docker-compose.development.yml` | 上記のとおり、セットアップの実行が置く |

boilerplate は今では、正しい置き場所である自身のリポジトリに `CLAUDE.md` を持っています。**それでも実物の木を読むことは残ります。** 実物はどんな仮定よりも優先されるからです。
