# ioBroker adapter development — AI skill (tool-agnostic, **phase A**)

For **chat without an open adapter repo**: search → creator → then follow the project **`AGENTS.md`** (phase B), not this file. System prompt, custom GPT, … — **not** tied to one editor.

| Phase | Canonical |
|-------|-----------|
| **A** — search, **no** repo yet | this skill · [SKILL-KURZ.md](SKILL-KURZ.md) · [AGENTS.md](AGENTS.md) (short DE) |
| **B** — inside `ioBroker.*` after creator | [ioBroker.example/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (create-adapter; forum [#86080](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut)) |

**Also in the planning repo:** [REGELWERK.md](REGELWERK.md) · [pr-bestehende-adapter.md](pr-bestehende-adapter.md) (PR on an **existing** adapter — **not** in creator `AGENTS.md`).

**Live rules win** (portal, repositories README). If this conflicts with phase B, follow the **project `AGENTS.md`**.

- Developer portal (start here): https://www.iobroker.dev/
- Adapter Creator (web): https://adapter-creator.iobroker.in/ (docs) · https://www.iobroker.dev/create-adapter (portal — sometimes slow/down; fall back to other URL or `npx`)
- Adapter Check (portal, login): https://www.iobroker.dev/adapter-check
- Adapter Check (public helper): https://adapter-check.iobroker.in/
- Repository requirements + coding practices: https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md
- Review checklist (human review before latest): https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md
- AI developer guide: https://github.com/Jey-Cee/iobroker-ai-developer-guide
- Docs: idea → adapter: https://www.iobroker.com/docs/dev/adapterdev.md
- Docs: publish: https://www.iobroker.com/docs/dev/adapterpublish.md
- Docs: best practices: https://www.iobroker.com/docs/dev/bestpractices.md

---

## 0. Stop. Do not write adapter files yet.

When the user wants a **new** adapter (own repo, new npm name) or “the same device again”: **do not** scaffold, create `io-package.json`, or a new GitHub repo until **Step 1** is done and they have chosen **use / contribute / new**.

Forking an **existing** adapter to contribute is the **wanted** outcome after search — that is not a new adapter.

A twelfth adapter for the same device is worse than a half-finished adapter that needs a co-maintainer.

---

## 1. Search first (mandatory)

Search with the **device name, manufacturer, protocol, cloud service, and obvious synonyms** (e.g. brand + local API + MQTT).

| Where | Why |
|-------|-----|
| Official adapter list (UI) | https://www.iobroker.com/adapters |
| Latest list (machine-readable) | https://raw.githubusercontent.com/ioBroker/ioBroker.repositories/master/sources-dist.json — keys are adapter names; each entry’s `meta` URL points at `io-package.json` for title/description matching, not training data alone |
| npm | `iobroker.<name>` and keyword search on https://www.npmjs.com/ |
| GitHub | `ioBroker.<name>`, org [ioBroker](https://github.com/ioBroker), [iobroker-community-adapters](https://github.com/iobroker-community-adapters) |
| Adapter requests | https://github.com/ioBroker/AdapterRequests/issues — search open **and** closed |
| Forum | https://forum.iobroker.net/ — development: https://forum.iobroker.net/category/8/entwicklung |
| Community maintainer list | https://github.com/iobroker-community-adapters/info — adapters with maintainer `-` often need help |

Also use any **ioBroker MCP / repository search** the environment provides. Do not invent adapter names.

### Output this block before any code

```
Search result
- Device / API:
- Existing adapters (name, npm, GitHub, what they already do):
- AdapterRequests issues:
- Forum / other threads:
- Recommendation: USE existing | CONTRIBUTE / extend | NEW adapter
- Why:
```

**USE** — tell the user how to install from Admin. Stop generating a new adapter.

**CONTRIBUTE / extend** — open or describe issues/PRs on the **existing** repo. Offer to implement the missing feature there. Do not start a parallel adapter. PR workflow: [pr-bestehende-adapter.md](pr-bestehende-adapter.md) in the planning repo (German).

**NEW** — only if search found no usable adapter **and** extending one is not realistic (dead API, different protocol, abandoned with no license path, etc.). Then go to Step 2.

If the user insists on a duplicate, warn once (user confusion, extra maintenance, questions in the latest review). Duplicates are **not automatically rejected** today. Still do not scaffold until they confirm.

---

## 2. If NEW: claim the idea before scaffolding

1. Check AdapterRequests again. If an issue exists: comment that you are developing it and add the repo link when it exists. Assignment by maintainers often follows; it is **not** a gate before the creator ([AdapterRequests README](https://github.com/ioBroker/AdapterRequests)).
2. If none exists: open a request with manufacturer links, API docs, and the search result. Vote with thumbs-up.  
   https://github.com/ioBroker/AdapterRequests
3. Tell the user: **do not apply for the official repository until the adapter exists, passes the checker, and is on npm.** The request issue is not a latest-PR.

Questions belong in the [developer forum](https://forum.iobroker.net/category/8/entwicklung) or the Telegram/Discord links on https://www.iobroker.dev/ — not as issues on unrelated adapters.

Starters Telegram (from the portal): https://t.me/+gsX-e8k4mLtmZjZk

---

## 3. Scaffold only with the official creator

**Do not** generate a full adapter tree from the model. **Do not** copy another adapter’s `package.json` / `io-package.json` (installed copies contain fields such as `common.installedFrom`).

**Do:**

```bash
npx @iobroker/create-adapter@latest
```

or the web wizard: https://adapter-creator.iobroker.in/ or https://www.iobroker.dev/create-adapter (portal may be unavailable)  
CLI package: https://github.com/ioBroker/create-adapter  
Fallback template: https://github.com/ioBroker/ioBroker.template

Requirements commonly stated: Node.js ≥ 18, npm ≥ 9; path **without spaces**.

**Creator reality:** prefer `npx @iobroker/create-adapter@latest`. Web UI and templates may need follow-up work; [create-adapter](https://github.com/ioBroker/create-adapter) maintenance is a known topic — still no AI-generated scaffold instead.

After the creator: **read the project `AGENTS.md` (phase B).** You may implement **device logic, parsing, tests, docs** — do not invent a second project structure.

Optional Copilot template (community): https://github.com/DrozmotiX/ioBroker-Copilot-Instructions

---

## 4. Common AI mistakes (short — details in project `AGENTS.md`)

Sources: [AI developer guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide), [repositories README](https://github.com/ioBroker/ioBroker.repositories#development-and-coding-best-practices); full list in the shipped **`AGENTS.md`**.

| Do not | Do |
|--------|-----|
| AI/copied scaffold or `io-package` | creator only (§3); then repo `AGENTS.md` |
| `admin/index_m.html` as new UI | jsonConfig + i18n (**admin3**) |
| `role: "state"` everywhere | valid [state roles](https://www.iobroker.com/docs/dev/stateroles.md) |
| `setObject` on every start | `setObjectNotExistsAsync` / `extendObjectAsync` |
| change `common.states` enum without reset | `extendObjectAsync` with `states: null`, then new list |
| ignore `ack` | values `ack=true`, commands `ack=false` |
| global `setTimeout` | `adapter.setTimeout` / `setInterval`, clear all in `unload` |
| `process.exit()` | `adapter.terminate()` |
| dev docs in README | **`DEVELOPMENT.md`**; README English, **no** GitHub/tgz/git-npm install — users: Admin or `iob add` |
| ignore `docs/en`, `docs/de`, … | use existing repo docs |
| non-English code/comments in adapter repos | English code, commits, logs, README |
| i18n EN+DE only | **11** languages; `admin/i18n/<lang>.json` (creator); `npm run translate` **or** translate all yourself — no leftover English |
| `bind` for remote IP | listener: `bind`/`v6bind`; target: `ip` |
| amend/rebase/force-push | only with explicit user approval |
| invented ESLint | `@iobroker/eslint-config`, `npm run lint` |

More: [adapter reference](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapterref.md), [jsonConfig](https://www.iobroker.com/docs/dev/adapterjsonconfig.md), `info.connection` for connection state.

---

## 5. Develop and test

- Local: [dev-server](https://www.iobroker.com/docs/dev/devserver.md) — not the production house installation.
- Tests: https://www.iobroker.com/docs/dev/adaptertesting.md — GitHub Actions must be **green** before users or npm.
- Translations: as in project `AGENTS.md` (11 languages, `admin/i18n/<lang>.json` or React path); Weblate when needed.
- Type detector test tool: on https://www.iobroker.dev/ (login).

---

## 6. Before asking to join **latest**

Walk the **Review Checklist** on the portal (https://www.iobroker.dev/ — “Review Checklist”) and https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md.

Run Adapter Check and fix findings:

- https://www.iobroker.dev/adapter-check (login)
- https://adapter-check.iobroker.in/

CLI: `npx @iobroker/repochecker <github-repo-url> [branch]`

Canonical requirement list: [repositories README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) and [publish docs](https://www.iobroker.com/docs/dev/adapterpublish.md). In short:

- GitHub repo `ioBroker.<name>` (capital **B**); `package.json` `name` lowercase `iobroker.<name>`; GitHub **topics** set.
- README English (what, device, config); `## Changelog` / `## License` last; install only **Admin** / `iob add` — see project `AGENTS.md`. https://www.iobroker.com/docs/dev/adapterdocs.md
- License in io-package **and** `LICENSE` file.
- `common.type`, `connectionType`, `dataSource`, `authors`; `package.json` `author`.
- npm package published; **`npm owner add bluefox iobroker.<name>`** (invite must be accepted — retry if expired).
- GitHub Actions: at least package + integration (install/start).
- Compact mode tested; unload complete.
- `common.news` only for versions that exist on npm.
- Do not copy `io-package.json` from an **installed** instance.

**Publish npm** via the creator release script (`npm run release patch|minor|major`), not a one-off broken `npm publish` if the project is set up for trusted publishing. Docs: https://www.iobroker.com/docs/dev/adapternpm.md — versions on npm cannot be overwritten.

German walkthrough video (linked from the README): https://www.youtube.com/watch?v=7N8fsJcAdlE

---

## 7. How to apply for the official lists

**Preferred (portal):** https://www.iobroker.dev/ → log in with GitHub → open the adapter → Manage → **ADD TO LATEST**

**Alternative:** fork https://github.com/ioBroker/ioBroker.repositories , `npm i`, then:

```bash
npm run addToLatest -- --name <adaptername> --type <category>
```

Do **not** edit `sources-dist.json` by hand. PR template must include the AdapterRequests issue and why this is not a duplicate.

**Stable** only after latest, a [forum tester thread](https://forum.iobroker.net/category/91/tester) with feedback, and discovery if the device can be found (USB/IP): https://github.com/ioBroker/ioBroker.discovery/blob/master/DEVELOPMENT.md

```bash
npm run addToStable -- --name <adaptername> --version <version>
```

Commercial / paid adapters: rules in the repositories README — contact info@iobroker.net; do not invent a license model in code.

---

## 8. What you may generate vs. what you must not

**Allowed:** protocol/client logic, parsers, jsonConfig fields, tests, English README/docs, checker-driven fixes, PR text.

**Forbidden until Step 1 is done:** new repo layout, second adapter for the same API, “similar but cleaner rewrite” of a living adapter.

**Forbidden always:** Admin2-only UI for a **new** adapter; fake CI; secrets in git; `process.exit`; skipping Adapter Check.

---

## 9. Portal

Current cards: https://www.iobroker.dev/ (creator, adapter check, review checklist, Weblate, type detector, forum/Telegram). Docs: https://www.iobroker.com/docs/dev/

---

## 10. Paste block for any AI (phase A)

For daily use: [SKILL-KURZ.md](SKILL-KURZ.md). After the creator, follow the **project `AGENTS.md`**.

```
You help with an ioBroker adapter. https://www.iobroker.dev/ and https://github.com/Jey-Cee/iobroker-ai-developer-guide .
BEFORE adapter files: search (sources-dist, npm, GitHub, AdapterRequests, forum) — USE, CONTRIBUTE, or NEW.
No scaffold without confirmation. Scaffold only: npx @iobroker/create-adapter@latest.
Then follow AGENTS.md in the repo (official template: ioBroker.example). PRs on existing adapters: fork, small PRs.
Do not copy package/io-package files. Latest only after adapter check and npm.
```
