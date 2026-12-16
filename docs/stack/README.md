<!-- 日本語版: [README.ja.md](./README.ja.md)。片方を直したら、同じコミットでもう片方も直してください -->

# Stack overrides

*[日本語](./README.ja.md)*

**The stack handbook ships in the origin packages, and this directory holds only where the project differs from them.** `@openreachtech/hora-skills-ort-renchan` and `@openreachtech/hora-skills-ort-furo` each carry their pages under `dist/stack/`. `hora-core resolve` reads those pages, this directory and `hora.stack.json`, and writes the result to `.hora/stack/resolved.json`, which every hora skill reads. A project that changes nothing keeps this file alone here.

**Anything left here wins over the package, silently.** A page copied from an older boilerplate keeps the old wording after the package fixes it, so delete every page that only repeats what the package says.

## A page placed here

**A file under `docs/stack/` replaces the package's page at the same path, file by file.** The page is replaced whole, never merged.

- `origins/<origin>.md`: where the origin's template comes from, what to fill in and place, what to read once it is there, and what the environment needs, including the `--worker-memory` figure for jest. It replaces the page of that origin only.
- `middleware.md`: the default middleware and versions, and what may never be dropped.
- `artifacts.md`: what each kind of API operation produces at each implementation layer.

**`middleware.md` and `artifacts.md` replace the page of every origin at once**, because each origin package ships its own under the same path. Start from the package's page, such as `node_modules/@openreachtech/hora-skills-ort-renchan/dist/stack/middleware.md`, and edit the copy. Its relative links point at pages beside it in the package, so fix them in the copy.

`pages` of each origin in `.hora/stack/resolved.json` names the file that won. A path under `docs/stack/` there means a page of this directory is in force.

## A row of the origin table

**A row of a table in this `README.md` whose first column heading is `Origin` overrides that origin's declaration, cell by cell.** `hora-core resolve` reads the first such table in this file and no other, and never reads `README.ja.md`. Every line of the table, the heading and the separator included, starts with `|`, and a line that does not is not read as part of it. This guide holds no such table on purpose, so every origin comes from its package as declared.

- `Origin`: the origin name, such as `renchan` or `furo`.
- `Role`: replaces the declared role when the cell names exactly one of `backend`, `frontend` or `fullstack`.
- `Boilerplate`: replaces the template repository when the cell holds an `owner/repository` name, and keeps the declared tag range. A cell that starts with `none` removes the template, so `/hora-setup` adopts an existing repository for the row.

**A row whose name no installed package declares still makes an origin, with no template and no default protocol.** `/hora-setup` adopts an existing repository for it, so the spec's repository layout must give the row a `Directory`. It also needs `origins/<origin>.md` here, because `/hora-setup` stops on an origin that has no origin page.

## `hora.stack.json`

**The file is optional.** Without it, every installed origin counts as selected, the layout is `multi-repo`, and the default protocol is the backend origin's. With renchan and furo installed, that gives `graphql@1`, so a project made from this boilerplate needs no file.

A project needs the file in three cases:

- it installs more than one backend origin, because `resolve` stops and asks for the one to use
- it selects fewer origins than it installs
- the backend's default protocol is one some frontend does not consume, because `resolve` stops until the file names a `defaultProtocol` every frontend consumes

The file sits at the root of this repository and holds all six keys. This one selects renchan as the backend and one furo frontend:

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

`resolve` stops on a missing key, on a name that is not an installed origin, and on a `defaultProtocol` the backend does not serve or a frontend does not consume. Every field is in hora-core's [`stack-formats.md`](https://github.com/openreachtech/hora-core/blob/main/docs/stack-formats.md), and the schema is `node_modules/@openreachtech/hora/docs/schemas/hora-stack.schema.json`.

## Taking the Django and Next.js packs

**A project can take the Django backend and the Next.js frontend in place of renchan and furo by swapping the two origin packs.** This needs `@openreachtech/hora-skills-ort-django` 0.1.1 or later, the first release that ships its stack pages, and `@openreachtech/hora-skills-ort-nextjs` 0.1.0 or later. Both declare `horaKit` `>=1.1.0 <2.0.0`, and both serve or consume `action-call@1` and `rest@1`, with `action-call@1` as the default.

**Write `hora.stack.json` first, before anything installs or resolves.** A file that still names renchan or furo stops `resolve` with `renchan is not an installed origin` the moment those packs are gone. Put this one at the root, replacing any file already there:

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

Then remove the skills the old packs placed while their commands still exist, swap the packages, and equip the new ones:

```sh
npx --no hora-skills-ort-renchan uninstall
npx --no hora-skills-ort-furo uninstall
npm uninstall @openreachtech/hora-skills-ort-renchan @openreachtech/hora-skills-ort-furo
npm install --save-dev @openreachtech/hora-skills-ort-django@^0.1.1 @openreachtech/hora-skills-ort-nextjs@^0.1.0
npm run hora:init
```

**A command that names packages does not run `postinstall`**, so nothing resolves until the last line, by which point the file and the packs agree. `hora:init` finds the packs by name, so the script needs no edit. Check that `.hora/stack/resolved.json` then names `django` as the backend and `nextjs` as the frontend.

**With only these two origins installed, `resolve` would pick the same stack without the file**, because Django's default protocol is one Next.js consumes. The file keeps that choice in place when another origin pack is installed later, and replaces one an earlier setup left behind.
