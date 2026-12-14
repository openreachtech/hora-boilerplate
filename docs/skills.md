<!-- 日本語版: [skills.ja.md](./skills.ja.md) — 片方を直したら、同じコミットでもう片方も直してください -->

# The skills Hora Kit runs on

*[日本語](./skills.ja.md)*

Hora Kit holds the order and the gates. **Every procedure, and every pass/fail criterion, comes from somewhere else** — the skill packages: the four `hora-skills-ort-*` packages, one per domain ([`hora-skills-ort-core`](https://github.com/openreachtech/hora-skills-ort-core), [`hora-skills-ort-renchan`](https://github.com/openreachtech/hora-skills-ort-renchan), [`hora-skills-ort-furo`](https://github.com/openreachtech/hora-skills-ort-furo) and [`hora-skills-ort-support`](https://github.com/openreachtech/hora-skills-ort-support)), and the protocol pack [`hora-skills-protocols`](https://github.com/openreachtech/hora-skills-protocols), which `-ort-renchan` and `-ort-furo` list as a peer.

This document is about that boundary: why it exists, how the skills reach the session, how they are referred to, and what happens when one is missing.

---

## Contents

- [Why Hora Kit holds no procedure](#why-hora-kit-holds-no-procedure)
- [How the skills reach the session](#how-the-skills-reach-the-session)
- [No hora file names one of these skills](#no-hora-file-names-one-of-these-skills)
- [What the packages cover](#what-the-packages-cover)
- [The ones Hora Kit leans on hardest](#the-ones-hora-kit-leans-on-hardest)
- [When nothing covers the work](#when-nothing-covers-the-work)
- [Where to go next](#where-to-go-next)

---

## Why Hora Kit holds no procedure

Two documents describing the same convention will disagree. **The question is only when, and whether anybody notices.**

```
hora-skills-ort-* "a stub resolver lives under server/graphql/resolvers/<audience>/stub/"
                       │
                       │  the package is updated. The path changes.
                       ▼
Hora Kit          "a stub resolver lives under server/graphql/resolvers/<audience>/stub/"
                       ↑
                  still there, still confident, now wrong
```

**The copy does not announce that it went stale.** It reads exactly as authoritative as it did the day it was written, and an agent following it produces work that is confidently in the wrong place.

So Hora Kit's rule is absolute:

> **Never write a procedure, a convention or a pass/fail criterion into a hora skill when a skill in the `hora-skills-ort-*` packages already holds it. State the work and delegate it.**

This is the same reasoning `/hora-setup` already applies to the boilerplates: **read the real thing; do not bake in what it currently says.** The package is the real thing here.

### What that leaves each side owning

| | Owns | Example |
|---|---|---|
| **Hora Kit** | when something happens, and what must be true before the next thing may | *"Checkpoint 4 passes when a schema-accurate stub exists for every operation this feature adds"* |
| **the `hora-skills-ort-*` packages** | how to do it, and what counts as done properly | *"a stub lives under `stub/{queries,mutations}/`, mirrors the schema, holds no DB access, and shares its class name with the real resolver"* |

**The two sentences do not overlap.** That is the test: if a line in Hora Kit could be checked against the package and found to disagree, it does not belong in Hora Kit.

---

## How the skills reach the session

Claude Code discovers skills only in the session's own `.claude/skills/`. A package's skills live under `node_modules/`, which is not that path — so without a copying step, **everything the packages ship stays invisible.**

`npm install` runs the copy, through this repository's own `postinstall`:

```json
"hora:init": "sh scripts/hora-init.sh",
"postinstall": "npm run hora:init"
```

`scripts/hora-init.sh` runs `hora-core install` first, then `<package> install` for every `@openreachtech/hora-skills-*` it finds under `node_modules/`, then every `@openreachtech/hora-addon-*` in two passes (`install --only skills` for each, then `install --only wings` for each), then places any skill under `kit/skills/`, and ends with `hora-core resolve`. **An add-on's wings wait until every skill is in place**, because a wing may extend a skill another add-on installs. **The packages are found by name, not listed**, so a package added to devDependencies is equipped by the next `npm install` with nothing else to edit. A package whose command is not named after it stops the script, rather than being passed over unequipped.

```
node_modules/@openreachtech/hora/dist/agents/<agent>.md   ─>  .claude/agents/<agent>.md
node_modules/@openreachtech/hora/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-core/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-renchan/dist/skills/<skill>/  ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-furo/dist/skills/<skill>/     ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-ort-support/dist/skills/<skill>/  ─>  .claude/skills/<skill>/
node_modules/@openreachtech/hora-skills-protocols/dist/skills/<skill>/    ─>  .claude/skills/<skill>/
                          straight copy, no renaming, no rewriting
```

- Six packages, two payloads, one destination. `@openreachtech/hora` carries the hora skills and the agents — `/hora` itself is one of them — the four `hora-skills-ort-*` packages carry the procedures they delegate to, one package per domain, and `hora-skills-protocols` carries the skills of the protocols a backend and a frontend agree on. They land side by side in one flat `.claude/skills/`, which is what the `hoc-`/`hor-`/`hof-`/`hos-`/`hopr-` prefix is for
- **`npm install` alone is enough**, and a plain `npm install` with no arguments re-runs the hook, so an updated package follows along. Naming a package on the command line does not, so `npm run hora:init` re-equips on demand
- **Each command is repeatable.** It removes what its own previous run installed — recorded in `.hora/equip-core.json` for `hora-core`, and in `.hora/<package name>.json` for each skill package — along with anything named after an entry it distributes, before copying fresh. A skill a package renamed or dropped does not linger as a match candidate. A skill of your own under `.claude/skills/` is removed too when it carries the name of one a package distributes, which is why a project's own skills are kept at `kit/skills/` and placed last (below)
- **It does not wait for any repository to be cloned.** The four `hora-skills-ort-*` packages are this repository's own devDependencies, and npm installs `hora-skills-protocols` beside them as their peer, so all of them are ready as soon as `npm install` has run here
- **The repository is never a member of an npm workspace.** `hora:init` equips the packages under this repository's own `node_modules/@openreachtech/`, while `hora-core resolve` also finds a package hoisted to a parent `node_modules`. A workspace install that hoists the skills packages to the workspace root therefore leaves `resolve` stopping with `is installed but not equipped`. The hora repository stays a repository of its own, installed by its own `npm install`
- **The copies are gitignored, and excluded from the root lint.** Both do it by ignoring the whole of `.claude/agents/` and `.claude/skills/` rather than by a name pattern, for the reason [`skill-matching.md`](./skill-matching.md#the-prefix-is-the-one-part-of-a-name-worth-reading) gives, and neither names anything back in. A skill the project writes itself is kept at `kit/skills/`, and the hook places a copy of it here like any other. They are regenerated, not authored here

Those are equipped. One more package is read where it lies: **`@openreachtech/hora-ecosystem`** — also a devDependency here — the catalog of in-house packages that checkpoint 5 checks before anything is written new. It is never equipped anywhere: it is read in place under `node_modules/`, and its layout is its own to change ([`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md), checkpoint 5).

---

## No hora file names one of these skills

**A skill's name belongs to the package, which is free to change it**, so no hora file writes one down. A gate states the work, an equipped skill states what it covers in its own `description:`, and the main session matches the two at run time and records what it picked. How the match is made, what reaches an agent, and why the prefix is the one part of a name worth reading are in [`skill-matching.md`](./skill-matching.md).

---

## What the packages cover

**This is an orientation, not an inventory.** The authoritative list is whatever `.claude/skills/` holds after equipping:

```bash
ls .claude/skills/
```

And the authoritative statement of **what work** each checkpoint delegates is [`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md); for a spec stage it is [`stages.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-spec/references/stages.md). **Neither is repeated here, deliberately** — a second copy of either would be exactly the drift this whole document is about.

### `hor-` — backend (renchan)

| Area | Covers |
|---|---|
| **Database** | logical schema design, migrations, models, seeders, named subqueries |
| **GraphQL** | SDL and per-audience schemas, the server engine, query / mutation / subscription resolvers, input validators, the shared resolver container, **stub resolvers** |
| **REST** | the RESTful renderer architecture |
| **Execution placement** | deciding whether work belongs in the request path, in a post-worker, or in a background job — then implementing it |
| **Types and constants** | `.d.ts` declaration files, and the constant convention |
| **Integration** | external HTTP/REST API clients |
| **Design patterns** | the strategy trio that replaces an `else-if` chain |
| **AI features** | agent structure and loops, multi-LLM providers, light RAG, prompt document stores |
| **Security** | a read-only, repo-wide audit that produces findings and fixes nothing |
| **Testing** | where a test goes, how its run order is guaranteed, and the local E2E container stack |

### `hof-` — frontend (Furo / Nuxt)

| Area | Covers |
|---|---|
| **Framework** | Nuxt/Furo structure, environment variables, context patterns, utility modules as classes |
| **Components** | a family covering buttons, dialogs, tables, selects, tabs, toasts, steppers, editors and more — plus what must **not** be built |
| **Style** | CSS conventions, layers, units, custom properties, property order, `z-index`, margins, animation |
| **API clients** | GraphQL operations and generated types; the RESTful client trio |
| **Error handling** | mapping backend error codes to user-facing messages |
| **UI/UX** | the project context file, generating UI that is correct by construction, and auditing existing output |
| **Acceptance** | **the acceptance review**, and the durable end-to-end scenario specification |

### `hoc-` — core (either surface)

| Area | Covers |
|---|---|
| **Coding conventions** | classes, members, declarations, modules, naming, scope, statements, async, errors, comments, JSDoc, contracts |
| **Requirements** | turning a rough request into a verifiable requirement document |
| **Progress** | keeping an in-flight implementation's state visible and truthful |
| **Testing** | writing Jest tests, and driving a suite to green **without weakening it** |
| **Git** | commit conventions |
| **Documentation** | READMEs, docs, licenses, and updating skills themselves |

### `hos-` — support (around the code)

| Area | Covers |
|---|---|
| **Explanation** | rewriting an answer an AI already gave into plain language with diagrams, for a reader who did not follow the thread |
| **User manuals** | walking a running environment feature by feature, and writing the HTML manual its users read, bound to the product version |
| **Skills** | turning a settled conversation into a skill, and handing its naming and layout to the skill-writing convention |

---

## The ones Hora Kit leans on hardest

Four checkpoints are built around a single piece of the package. **They are listed by the work, not by a name** — the rule above applies to this page too.

| The work | Checkpoint | Why it shapes the design |
|---|---|---|
| **writing a stub API** | **4** | it is why the frontend gate does not wait for the real API. The stub shares a class name and interface with the real resolver, so checkpoint 16 is a change of endpoint, not a rewrite |
| **the security audit** | **8** | read-only by design, which is why that checkpoint runs in a **verifier** agent. Finding and fixing are separate acts |
| **building the local end-to-end environment** | **17** | acceptance is impossible without it, which is why it is a checkpoint of its own rather than a step inside 18 |
| **the acceptance review** | **18** | it holds every criterion acceptance passes or fails on. `/hora-accept` contributes scope, order and a record — nothing else |

Three more are close behind: **requirement definition** backs checkpoint 1, **the shared UI/UX project context** produces the file that both the UI generator and the UI auditor read, and **test execution** is the reason a failing suite is never "fixed" by loosening a test.

---

## When nothing covers the work

Matching against descriptions removes the rename problem, not the *dropped* one. A gate may state work that nothing equipped covers — the package removed that skill, narrowed it, or never had it.

**Say so, and continue without it. Do not substitute a guess.**

| | Why |
|---|---|
| work nothing covers | **report it by the work, not by a name.** A checkpoint that ran without its convention produced work nobody has checked against anything |
| improvising the missing procedure | **no.** That is the copy problem again, written fresh and with less care than the original |
| picking the nearest-sounding skill | **no.** That is what matching on descriptions exists to prevent. A near miss is worse than a gap, because it reports a pass |
| `/hora-accept` | records the gap in the run's own record. **A run with a step missing is not a pass with a footnote** — it is a partial run, and the record has to say so |

**A shrinking match count is the signal to watch.** Because every run records what it matched, a checkpoint that used to match five skills and now matches three says so in a diff — which is the thing a written-down name could never do.

---

## Where to go next

| | |
|---|---|
| the authoritative statement of what work each checkpoint delegates | [`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md) |
| how a gate reaches a skill without naming it | [`skill-matching.md`](./skill-matching.md) |
| the boundary, stated as a rule | [`structure.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora/references/structure.md), "The division of labor" and "No hora file ever names one of those skills" |
| why the design is shaped this way | [`architecture.md`](./architecture.md) |
| what each command does | [`commands.md`](https://github.com/openreachtech/hora-core/blob/main/docs/commands.md) in `hora-core` |
