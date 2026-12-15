# ioBroker adapter development — AI skill (tool-agnostic)

Use this text as a system prompt, Copilot instruction, AGENTS.md, custom GPT, or project instruction. It is **not** tied to one editor or vendor.

**In this repository (not chat-only):** [REGELWERK.md](REGELWERK.md) · [AGENTS.md](AGENTS.md) (short; new adapter) · [example AGENTS](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (creator draft) · [pr-bestehende-adapter.md](pr-bestehende-adapter.md) (PR). Copy-paste: [SKILL-KURZ.md](SKILL-KURZ.md).

**Live rules win.** If this skill disagrees with the portals below, follow the live page.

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

After the creator finishes, you may implement **device logic, parsing, tests, README wording**. You still must not invent a second project structure.

Optional Copilot template (community): https://github.com/DrozmotiX/ioBroker-Copilot-Instructions

---

## 4. What the model gets wrong — do this instead

Source: [AI developer guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide) and [repositories README — coding best practices](https://github.com/ioBroker/ioBroker.repositories#development-and-coding-best-practices).

| Do not | Do |
|--------|-----|
| `admin/index_m.html` as the only new UI | jsonConfig (`admin/jsonConfig.json` / `.json5`), i18n files. New adapters need an **admin3** dialog; Admin2 is optional. |
| `role: "state"` on everything | Valid [state roles](https://github.com/ioBroker/ioBroker/blob/master/doc/STATE_ROLES.md) — [docs](https://www.iobroker.com/docs/dev/stateroles.md). Type detector: https://github.com/ioBroker/ioBroker.type-detector (portal tool on iobroker.dev, login). |
| States nested under states | `device` / `channel` / `folder` → `state` on the last level. Create **every** parent object. IDs: preferably `A-Za-z0-9-_`, no spaces/special chars. Schema: https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md |
| Node `setTimeout` / `setInterval` | `adapter.setTimeout` / `adapter.setInterval` and matching clear. **Clear all** timers, connections, ports, servers in `unload`. Compact mode: start → run → stop → nothing left → start again. |
| `process.exit()` | `adapter.terminate()` |
| Passwords in logs or plain native | `encryptedNative` + `protectedNative`; js-controller / admin dependencies as in the README. Never log secrets, not even at debug. |
| `setObject` by default | `setObjectNotExists` or `extendObject` (history/custom settings). |
| Ignore `ack` | Final values `ack=true`; commands `ack=false`. |
| German README or German-only logs | README **English only**. Logs English unless copied 1:1 from an external API. Extra languages: `doc/<lang>/` + `common.docs`. |
| Hard-coded UI strings in jsonConfig | i18n structure; translator https://translator.iobroker.in/ ; Weblate https://weblate.iobroker.net/ |
| Invented tests / missing CI | Keep creator workflow `test-and-release.yml` (package + integration). Extra tests are fine. |
| `schedule` / cron libs to poll a cloud API | `setTimeout` chaining; randomize if many users would hit the same second. Do not pile requests if the previous call is still running. |
| Own files under `/opt/iobroker` | ioBroker file storage. |
| Access via the database | `@iobroker/adapter-core` only. |
| `bind` as name for a **remote** device IP | Own server: `port`, `bind` / `v6bind`. Remote host: `ip`, not `bind`. |
| vis-2 widget named arbitrarily | `vis-2-widget-xxxx`. |
| Words `ioBroker` or `Adapter` in `common.title` | Short English title; translations in `titleLang` (languages, not German „Länge“). |
| Unused `www`, `widgets`, `docs`, `admin/tab_m.html` | Delete if unused. No `adminTab` unless discussed with core (@Apollon77). |
| ESLint from memory | `@iobroker/eslint-config`. |

Adapter reference: https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapterref.md  
Security: https://www.iobroker.com/docs/dev/adaptersecurity.md  
Logging: https://www.iobroker.com/docs/dev/logging.md  
JSON-Config: https://www.iobroker.com/docs/dev/adapterjsonconfig.md  
Example README / structure: https://github.com/foxriver76/ioBroker.denon

If there is an external connection, implement `info.connection` (object in io-package) so Admin can show green / yellow / red.

---

## 5. Develop and test

- Local: [dev-server](https://www.iobroker.com/docs/dev/devserver.md) — not the production house installation.
- Tests: https://www.iobroker.com/docs/dev/adaptertesting.md — GitHub Actions must be **green** before users or npm.
- Translations: new strings in **English**; all **11** ioBroker languages in `admin/i18n/` — `npm run translate`, then check other languages for leftover English and translate manually if needed (translate script is not always reliable); Weblate (https://github.com/ioBrokerTranslator/doc).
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
- README: English, what it does, **link to device/manufacturer**, usable setup, `## Changelog`, `## License` last. No `npm install` / GitHub-install instructions. Docs details: https://www.iobroker.com/docs/dev/adapterdocs.md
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

## 9. Links from https://www.iobroker.dev/ (portal home)

Keep this list next to the live homepage; labels match the portal.

| Portal item | URL / note |
|-------------|------------|
| Documentation | https://www.iobroker.com/docs/ (dev chapter: adapterdev, best practices, publish) |
| Best Practices | Portal card → https://www.iobroker.com/docs/dev/bestpractices.md |
| Review Checklist | Portal card → also https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md |
| Developer forum | https://forum.iobroker.net/category/8/entwicklung |
| Tester feedback | https://forum.iobroker.net/category/91/tester |
| Telegram (Development Starters) | linked from the portal; invite https://t.me/+gsX-e8k4mLtmZjZk |
| Telegram (Development EN/DE) | linked from the portal |
| Discord | linked from the portal |
| Adapter Creator | https://adapter-creator.iobroker.in/ · https://www.iobroker.dev/create-adapter (portal can be flaky) |
| Adapter Check | https://www.iobroker.dev/adapter-check |
| Weblate | https://weblate.iobroker.net/ |
| Type Detector | portal tool (login) + https://github.com/ioBroker/ioBroker.type-detector |

---

## 10. One paragraph the human can paste to any AI

```
You are helping with an ioBroker adapter. Follow https://github.com/Jey-Cee/iobroker-ai-developer-guide
and https://www.iobroker.dev/ . Before writing any adapter files: search the official adapter list,
npm, GitHub ioBroker.*, AdapterRequests, and the forum. Prefer using or extending an existing adapter.
If we truly need a new one, we file/claim an AdapterRequests issue first, then scaffold only with
npx @iobroker/create-adapter@latest (or web creators above). jsonConfig, valid state roles,
adapter.setTimeout, unload/compact mode, English README, Adapter Check, then latest via iobroker.dev.
Do not copy another adapter’s package files. Live repository README wins if anything conflicts.
```
