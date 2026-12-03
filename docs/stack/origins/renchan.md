<!-- 日本語版: [renchan.ja.md](./renchan.ja.md) — 片方を直したら、同じコミットでもう片方も直してください -->

# Origin `renchan` — the backend repository

*[日本語](./renchan.ja.md)*

What `/hora-setup` needs to know to create and initialize a repository whose declared origin is `renchan`. The git handling itself — fetching the newest tag, discarding history, which branch the repository starts on — is the kit's own and is not restated here.

## Where it comes from

```
https://github.com/openreachtech/renchan-boilerplate.git
```

**Fetch the newest tag, never the HEAD of `main`.** A version is the unit of management, so take a released state:

```bash
git ls-remote --tags --sort=-v:refname \
  https://github.com/openreachtech/renchan-boilerplate.git | head -5
```

The boilerplate leaves `package.json`'s `version` at `0.0.0` and manages the real version through git tags; its `release.yml` checks a derived version against the tags already pushed, never against `package.json`. **The tag is what carries the version.**

**Fetch the tagged tree, never a clone.** A clone brings the boilerplate's history in a `.git` that would then have to be removed; an archive of the tag carries the same tree and none:

```bash
curl -fsSL https://codeload.github.com/openreachtech/renchan-boilerplate/tar.gz/refs/tags/<tag> \
  | tar -xz --strip-components 1 -C <dir>
```

The archive holds one top-level directory, `<repository>-<tag>/`, which `--strip-components 1` drops. **It is the tree a clone of the tag checks out**, unless the boilerplate marks a file `export-ignore` in a `.gitattributes`: a file so marked is left out of the archive.

**The repository is public**, so a session fetches it without credentials. A private boilerplate is fetched through the session's own GitHub login instead, and comes out the same tree:

```bash
gh api repos/<owner>/<repository>/tarball/<tag> | tar -xz --strip-components 1 -C <dir>
```

A directory that already exists is treated as already fetched, however it got there.

### The stack, roughly

A rough guide before the real tree is read — **not** a statement of conventions:

| | Main dependencies |
|---|---|
| backend | express / graphql-http / graphql-ws / @graphql-tools/* / sequelize / mariadb / ioredis / pm2 |

**Only the backend uses middleware.** See [`../middleware.md`](../middleware.md) for what runs beside it.

## What a frontend relies on

**The backend accepts `multipart/form-data` on every operation.** A furo frontend sends every request that way, whether a file is attached or not ([`furo.md`](./furo.md), "How it reaches the backend"). So the multipart parser is in use even where no operation takes an upload: an audit that reads the backend alone finds nothing calling it, and removing it turns every request from the frontend into `415`.

## What to fill in

### `package.json` — `name` and `description`

The boilerplate arrives with `"name": "TODO: fulfill here ❌️"`.

```json
{
  "name": "<myproject>-backend",
  "description": "<a one-line description written from the spec>"
}
```

**`"version": "0.0.0"` and `"private": true` are left as they are.** The tag carries the version, and `private` guards against an accidental publish.

### `repository`, `homepage` and `bugs` in `package.json`

The boilerplate arrives with all three pointing at `renchan-boilerplate` itself. Left alone, they send whoever follows them to the boilerplate's repository and its issues.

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

**`<owner>` is the one the hora repository's `origin` remote names, and `<repository>` is the row's name in the repository layout.** A row fresh from `git init` has no remote of its own to read. Where the hora repository has no `origin` on GitHub, remove the fields instead, because a link to the boilerplate is wrong either way.

**Only a field that still names `renchan-boilerplate` is replaced.** A field that names anything else was filled in already and stays, so a later run passes over the three once none of them names the boilerplate.

### The public-repository section of `CLAUDE.md`

The boilerplate's `CLAUDE.md` opens with `## Names that must not appear`. The section forbids naming any company, client, person or product anywhere in the repository, because the boilerplate's own repository is public. A project created from it is usually private, and an agent that obeys the section there replaces the names the spec uses with neutral wording.

**Drop the section unless the project is public.** Recognize it by its heading and by its statement that the repository is public, never by its position in the file. Where the section is all the file holds besides its `# CLAUDE.md` title, purge the file; otherwise remove the section alone. `/hora-setup` settles whether the project is public, and records what it did.

### `.env.development`

The boilerplate's `.env.development` ships with **keys only, values empty**. Make the values match `docker-compose.development.yml` (below) and CI (`test-with-mariadb.yml`):

```
DATABASE_NAME=development
DATABASE_USERNAME=user
DATABASE_PASSWORD=password
DATABASE_DIALECT=mysql
DATABASE_HOST=127.0.0.1
DATABASE_PORT=3306
```

**These values are MariaDB's.** A spec that names another database changes them, as [the database switch](#the-database-when-the-spec-names-another-one) says.

**Follow the keys the real boilerplate ships — the above is a guide.** Since the same run writes both the compose file and `.env.development`, the two are structurally guaranteed to agree.

### The database, when the spec names another one

**Applies when the spec's manual-verification table names a primary data store other than MariaDB.** A table naming MariaDB, or none, leaves every value above as it is. A later run compares the `dialect` that `live` names in `sequelize/config.cjs` with the table's database, and passes over a row where they already agree.

| Database | `dialect` | Driver packages | CI service image | Default port | Health check |
| :-- | :-- | :-- | :-- | :-- | :-- |
| MariaDB | `mariadb` | `mariadb` | `mariadb:<version>` | 3306 | `mysqladmin ping` |
| MySQL | `mysql` | `mysql2` | `mysql:<version>` | 3306 | `mysqladmin ping` |
| PostgreSQL | `postgres` | `pg`, `pg-hstore` | `postgres:<version>` | 5432 | `pg_isready` |

`<version>` is the server version the table writes. **A database this table does not list is a stop-and-ask**, never a guess at its dialect.

**The switch has five parts**, all written into the same values commit as the rest of step 7:

1. `npm install` the new row's driver packages.
2. Point `config.cjs` at the new dialect. `live` holds its credentials in the file, so its `dialect` and `port` change there. `staging` and `production` read `DATABASE_DIALECT` and `DATABASE_PORT`, so the file stays and the values change in `.env.development` and in whatever supplies the process environment.
3. Replace the database service in `test-with-mariadb.yml`: the `image:`, the variables the image reads for a user, a password and a database (`POSTGRES_*` or `MYSQL_*`), the published port, the `--health-cmd`, and the step that waits for the database and creates it. Keep the job's `name:`, because required status checks match on it, and rename the file after the database, as `test-with-postgres.yml`.
4. Rewrite `docker-compose.development.yml` and the `.env.development` values above to the same row, with the image version, port and credentials CI uses.
5. `npm uninstall` the old driver, only when no entry of `config.cjs` names its dialect any more.

**`development` stays on SQLite.** The boilerplate keeps that entry a file on purpose, and `db:refresh` relies on it, so the switch covers `live`, `staging`, `production` and CI. A project that wants a server database in development changes the `development` entry to the shape of `staging`, reading `DATABASE_*` from `.env.development`. `npm run db:teardown` then drops it through Sequelize with the driver the entry already uses, for any server dialect in the table above.

### Which env files are committed

**`.env.development` is committed, with these values in it.** Env files fall on two sides of one line — the line `/hor-security-audit` holds, in the same words:

| Side | Files | Committed |
|---|---|---|
| **production-facing** | `.env`, `.env.production`, `.env.prod`, `.env.staging` | never. `.env.staging` is shared with a client at times, so it is held as production |
| **local** | every other per-environment file — `.env.development`, `.env.live`, `.env.live-local`, `.env.test` and their like | yes, holding only values that reach the local machine: an endpoint on `127.0.0.1` or `localhost`, a placeholder credential, the connection of a CI or test database |

**An external host, a real staging or production endpoint, or a key-shaped value — an API key, a token — never goes into a local env file.** The compose below holds placeholder credentials on the same ground: every port it publishes is on `127.0.0.1`, so only this machine reaches them.

## What to place

**The boilerplate ships startup scripts (`db:setup` / `db:seed:dev` / `db:refresh` / `dev`) but no docker or compose file — what is missing is the middleware.** Two files go into the backend repository itself, next to its `.env.development`. Not into the parent: the backend is an independent repository, and someone will clone it alone and work without the parent.

**Never overwrite either file if it is already there.** A repository adopted into Hora Kit very often brings its own docker setup, tuned to that project. Leave it, read it for what profiles it offers, and report the difference against the spec's manual-verification table.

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

The verbs are `start` / `stop`, not Docker's `up` / `down`. `--wait` waits for the healthcheck, so a `db:refresh` right after it does not fail on startup.

**`--env-file` points at `.env.development` explicitly.** Compose defaults to reading `.env`, which is never touched outside production.

Do not name it `compose.yaml`. **A name must not claim to be the tool** — every existing file names its own (`eslint.config.js` / `jest.config.js` / `pm2.config.cjs`). It is not an npm script either: a `.sh` runs even before `npm install`.

### `docker-compose.development.yml` — everything included, off by default via `profiles`

Get it into a state where what is needed **is already written**, so image names, versions and environment variables never have to be looked up again. Use **`profiles`, not commenting things out.**

| | Commented out | `profiles` |
|---|---|---|
| validated as YAML | ❌ | ✅ `docker compose config` passes |
| turning it on | edit the file | an environment variable or a flag |
| what a run has to do | find the line, uncomment it | one line in `.env.development` |

```
default (no profile)   mariadb / redis
profiles                elasticsearch / kafka / qdrant / minio
```

**Redis is a required dependency of the queue the Job convention runs on** ([`../middleware.md`](../middleware.md)), so a project with any Job cannot drop it.

**Write values in directly. Do not reference `.env`.** It is gitignored and is guaranteed not to exist right after a clone, so a referenced value would come out empty. Fix the host to localhost and fix the port.

**Publish every port on `127.0.0.1`.** `'3306:3306'` binds every interface on the machine, so a database whose password is `password` becomes reachable from whatever network the laptop is attached to — a cafe or a coworking LAN. `'127.0.0.1:3306:3306'` reaches this machine and nowhere else, and the application, the tooling and CI all connect over loopback anyway. The same holds for every service a profile turns on.

```yaml
services:
  mariadb:
    image: mariadb:10.5.12          # the same version as CI
    ports:
      - '127.0.0.1:3306:3306'   # loopback only: never every interface
    environment:
      MYSQL_USER: user
      MYSQL_PASSWORD: password
      MYSQL_DATABASE: development   # matches the file name and NODE_ENV. Does not mix with CI's live one
      MYSQL_ROOT_PASSWORD: password
```

Use the version written in the spec's manual-verification section, matching CI's `test-with-mariadb.yml`. **This avoids passing locally and failing in CI.**

### `COMPOSE_PROFILES` in `.env.development`

Decide which profiles to turn on from the spec's manual-verification section.

```
COMPOSE_PROFILES=minio
```

Using object storage → turn on `minio`. A search platform marked "not introduced this time" → leave `elasticsearch` off.

**Never write this into `.env`.** Run `docker compose config` to confirm `COMPOSE_PROFILES` takes effect, and report the result. If it does not, change `docker.sh` to take a profile as an argument instead.

### `npm install`

Run it in the repository once the values are filled in.

**`@openreachtech/hora-ecosystem` does not go into this repository's `package.json`.** One entry in the parent's devDependencies is enough — the catalog is readable from the parent whichever side is being implemented. This repository is its own independent git repo, and a standalone checkout has no parent `node_modules`: **the catalog is reference material for development, not a product dependency.**

## What to read once it is there

The tree itself is the authority — nothing in this handbook overrides it. If there is a `CLAUDE.md`, read it first. Then, at minimum, get hold of:

```
Directory layout          where things go
How servers are split     how several servers are separated. Entry points and the pm2 config
Naming conventions        how classes, files and tables are named
How tests are written     placement, naming, helpers, the mocking style
The existing GraphQL schema   how the SDL is written
How things get registered     automatic via directory scanning, or an aggregation file to append to
Existing model definitions    how sequelize is used, and how it maps to migrations
npm scripts               the names of the test / lint / db commands
A local E2E environment   whether one ships (an `e2e/docker/` stack and its up/seed/clean scripts)
```

**"How things get registered" deserves particular care.** If registration is automatic through directory scanning, implementation only has to drop its own file in, and the aggregation-file problem disappears entirely. If appending is required, several checkpoints end up touching the same single place. **It is the highest-value thing to check.**

## How much memory a jest worker takes

**Per-worker memory: `2048` MB.** `/hora-fast` passes it to `run-heavy.mjs` as `--worker-memory`. It is the resident peak of one worker. The script recycles a worker whose heap has passed a quarter of it once it finishes a file, caps each worker's heap at it plus that quarter, and divides the memory still available, less a quarter for the jest parent, by that cap for the worker count.

**The figure is measured, not guessed.** A backend suite of 803 files passed at it with 4 workers, each peaking under 1.4 GB resident and the whole run under 5.3 GB. Without the recycle, a worker grew past 4 GB and crashed with `Jest worker ran out of memory`.

## What upstream is still missing

Report what is noticed; never rewrite upstream.

| What is missing | The stopgap |
|---|---|
| `docker.sh` / `docker-compose.development.yml` | placed by the setup run, as above |

The boilerplate now ships `CLAUDE.md` in its own repository, the right place for it. **Reading the real tree stays even so**, because the real thing outranks any assumption.
