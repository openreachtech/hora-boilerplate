<!-- 日本語版: [skill-matching.ja.md](./skill-matching.ja.md) — 片方を直したら、同じコミットでもう片方も直してください -->

# How a gate reaches the skill it delegates to

*[日本語](./skill-matching.ja.md)*

[`skills.md`](./skills.md) says why Hora Kit holds no procedure and how the skills reach the session. This document is about the other half of that boundary: how a gate reaches a skill without ever writing its name down.

---

## No hora file names one of these skills

Not [`checkpoints.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-build/references/checkpoints.md), not [`stages.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora-spec/references/stages.md), not an agent definition, not this page. **A skill's name belongs to the package, which is free to change it** — and a written-down name is the one kind of copy that fails silently.

```
the package renames a skill
       │
       ▼
Hora Kit    "delegate to <the name it used to have>"
       ↑
  matches nothing. The gate runs without its convention,
  and reports that it passed
```

**A stale procedure at least disagrees with the real thing the moment somebody reads both. A stale name disagrees with nothing.** It simply stops resolving — and every mechanism Hora Kit has for reporting a missing skill then turns a skipped convention into a one-line footnote under a passing run. That is the worst possible place for a failure to be quiet.

So the match is made at run time, against what is actually equipped:

| | |
|---|---|
| **a hora file** | **states the work** — "the CSS conventions this project uses", "how a background job is written" |
| **an equipped skill** | **states what it covers**, in its own `description:`, which the package updates along with the skill |
| **the main session** | **matches the two, and records what it picked** |

`checkpoints.md` and `stages.md` are still the authorities — on **what work each gate delegates**, never on which skill covers it.

### The match is the main session's, and it gets recorded

The main session is handed the equipped skills' descriptions as part of its own context, so it is the one place where the match can be made *and written down*. It records what it picked:

```markdown
- [x] 15. UI  <!-- skills: <every name matched>; digests: <package version> -->
                                                       ← .hora/tasks/<version>/<feature-id>.md
| review | <the names matched> | 2 findings |           ← .hora/acceptance/<version>/...
```

**An agent never picks its own.** It would pick differently on a rerun, and nothing downstream could say which set the first run actually used. Recording the choice is also what makes a package rename visible: last run matched five skills for a checkpoint, this one matched four.

### What reaches the agent is a digest, not the skill

**A matched skill runs to thousands of lines, and it stays resident for every turn the agent reading it takes.** A checkpoint's cost is close to that resident size multiplied by its turn count, so what `/hora-build` hands an implementer is `.hora/digests/<skill-name>.md` — the same conventions in short form, written by [`hora-digester`](https://github.com/openreachtech/hora-core/blob/main/kit/agents/hora-digester.md) the first time a matched skill has no digest at the installed package version. That is also why the record above names the version the digests came from, beside the names themselves.

**A digest is a copy, and it is the one copy the rule [`skills.md`](./skills.md) opens with admits.** What makes a copy dangerous is that it goes stale in silence. A digest carries the package version it was derived from in its own header, so it is read only while that version is installed — and a package update leaves every digest to be rewritten before any of them is read again. It reduces what an agent holds resident, and it decides nothing.

**When the two disagree, the skill's own text is what settles it.** A digest names the file it came from, and the agent opens that file the moment a question stays open — where the digest is thin, where it points there, or where the work is not obviously the thing it describes. So a convention a digest states too briefly costs one read; it is not a convention lost.

**Nothing whose skill *is* the criteria is read this way.** The security audit at checkpoint 8 and the acceptance review invoke their skills whole, because an agent writing code has a moment where the short form announces its own gap and an audit does not: the missing check is the one nobody thinks to ask about. **A summarized check list is a shorter check list, and it reports a pass.** ([`structure.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora/references/structure.md), "How the match is made")

### The prefix is the one part of a name worth reading

| Prefix | Domain | Applies to |
|---|---|---|
| `hor-` | `backend` | the backend repository |
| `hof-` | `frontend` | a frontend repository |
| `hoc-` | `core` | either |
| `hos-` | `support` | neither surface — the work that surrounds the code |

Each domain is a package of its own — `hora-skills-ort-core`, `hora-skills-ort-renchan`, `hora-skills-ort-furo`, `hora-skills-ort-support` — so **a repository selects domains by selecting packages.** A project with no frontend leaves `-ort-furo` out of its devDependencies and out of `hora:init`; there is no option to pass and nothing to declare in package.json. Each package installs only its own payload and removes only what its own record names, so leaving one out later takes its skills with it and touches none of the others.

**`hoc-` is the `core` domain, not the `hora-core` command.** Both names are in play here and they name different things: `hora-core` installs `@openreachtech/hora`, which distributes no `hoc-` skill at all — every `hoc-` skill comes from `hora-skills-ort-core`.

So which surface a skill serves is visible before anything else. **Everything after the prefix is a label, not a classification** — one skill covers operation clients in the frontend app and another covers SDL for the backend server, and their names differ by no more than a word. **The description is the only thing that says which is which**, and matching on what a name sounds like is how the wrong one gets invoked.

This is also why `.gitignore` and the lint ignore the copies as whole directories ([`skills.md`](./skills.md#how-the-skills-reach-the-session)) rather than by `hor-*`/`hof-*`/`hoc-*` patterns: a denylist that stops matching says nothing when it stops.

---

## Where to go next

| | |
|---|---|
| why Hora Kit holds no procedure, and how the skills are equipped | [`skills.md`](./skills.md) |
| the match, stated as a rule | [`structure.md`](https://github.com/openreachtech/hora-core/blob/main/kit/skills/hora/references/structure.md), "How the match is made" and "No hora file ever names one of those skills" |
