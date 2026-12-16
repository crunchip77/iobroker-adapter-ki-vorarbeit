# ioBroker-Adapterentwicklung — KI-Skill (werkzeugneutral, **Phase A**)

Für **Chat ohne geöffnetes Adapter-Repo**: Suche → Creator → dann **nicht** dieser Skill, sondern die **`AGENTS.md` im Projekt** (Phase B). Als Systemprompt, Custom-GPT, … — **nicht** an einen Editor gebunden.

| Phase | Maßgeblich |
|-------|----------------|
| **A** — vor/nach Suche, **ohne** Repo | dieser Skill · [SKILL-KURZ.md](SKILL-KURZ.md) · [AGENTS.md](AGENTS.md) (Kurz DE) |
| **B** — im `ioBroker.*`-Repo nach Creator | [ioBroker.example/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (create-adapter, merged Forum [#86080](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut)) |

**Zusätzlich im Planungs-Repo:** [REGELWERK.md](REGELWERK.md) · [pr-bestehende-adapter.md](pr-bestehende-adapter.md) (PR am **bestehenden** Adapter — steht **nicht** in der Creator-`AGENTS.md`).

**Live-Regeln gewinnen** (Portal, repositories-README). Bei Widerspruch zu Phase B: **Projekt-`AGENTS.md`**.

- Developer Portal (Start): https://www.iobroker.dev/
- Adapter Creator (Web): https://adapter-creator.iobroker.in/ (Docs) · https://www.iobroker.dev/create-adapter (Portal — kann zeitweise hängen; dann andere URL oder `npx`)
- Adapter Check (Portal, Login): https://www.iobroker.dev/adapter-check
- Adapter Check (öffentlicher Helfer): https://adapter-check.iobroker.in/
- Repo-Anforderungen + Coding-Practices: https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md
- Review-Checkliste: https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md
- KI-Leitfaden: https://github.com/Jey-Cee/iobroker-ai-developer-guide
- Docs, Idee → Adapter: https://www.iobroker.com/docs/dev/adapterdev.md
- Docs, Veröffentlichen: https://www.iobroker.com/docs/dev/adapterpublish.md
- Docs, Best Practices: https://www.iobroker.com/docs/dev/bestpractices.md

---

## 0. Stopp. Keine Adapter-Dateien schreiben.

Will der Nutzer einen **neuen** Adapter (eigenes Repo, neuer npm-Name) oder „dasselbe Gerät nochmal“: **kein** Gerüst, keine `io-package.json`, kein neues GitHub-Repo, bis **Schritt 1** fertig ist und **nutzen / mitmachen / neu** feststeht.

Einen **bestehenden** Adapter forken, um dort mitzumachen, ist nach der Suche **erwünscht** — das ist kein neuer Adapter.

Ein halbfertiger Adapter mit Mitstreiter ist mehr wert als der zwölfte Anlauf auf dasselbe Gerät.

---

## 1. Zuerst suchen (Pflicht)

Suchen mit **Gerätename, Hersteller, Protokoll, Cloud-Dienst und Synonymen**.

| Wo | Wozu |
|----|------|
| Offizielle Adapterliste (UI) | https://www.iobroker.com/adapters |
| Latest-Liste maschinenlesbar | https://raw.githubusercontent.com/ioBroker/ioBroker.repositories/master/sources-dist.json — Keys = Adapterkürzel; je Eintrag `meta`-URL auf `io-package.json` (Titel/Beschreibung) zum Abgleichen, nicht nur Trainingswissen |
| npm | `iobroker.<name>` und Keywords auf https://www.npmjs.com/ |
| GitHub | `ioBroker.<name>`, [ioBroker](https://github.com/ioBroker), [iobroker-community-adapters](https://github.com/iobroker-community-adapters) |
| Adapter Requests | https://github.com/ioBroker/AdapterRequests/issues — offen **und** geschlossen |
| Forum | https://forum.iobroker.net/ — Entwicklung: https://forum.iobroker.net/category/8/entwicklung |
| Community-Maintainerliste | https://github.com/iobroker-community-adapters/info — Maintainer `-` heißt oft: Hilfe gesucht |

Falls die Umgebung eine **ioBroker-MCP-/Repository-Suche** hat, nutzen. Adapter-IDs nicht erfinden.

### Diesen Block ausgeben, bevor Code kommt

```
Suchergebnis
- Gerät / API:
- Vorhandene Adapter (Name, npm, GitHub, Funktionsumfang):
- AdapterRequests-Issues:
- Forum / sonstige Threads:
- Empfehlung: NUTZEN | MITMACHEN / erweitern | NEU
- Begründung:
```

**NUTZEN** — Installation aus dem Admin erklären. Keinen neuen Adapter erzeugen.

**MITMACHEN / erweitern** — Issues/PRs am **bestehenden** Repo. Fehlende Funktion dort bauen. Keinen Parallel-Adapter. PR-Ablauf (Lint, Maintainer, kein Version-Bump ohne Absprache): [pr-bestehende-adapter.md](pr-bestehende-adapter.md) in diesem Planungs-Repo.

**NEU** — nur wenn kein brauchbarer Adapter da ist **und** Erweiterung unrealistisch ist (tote API, anderes Protokoll, aufgegeben ohne Lizenzweg, …). Dann Schritt 2.

Besteht der Nutzer auf einem Duplikat: einmal warnen (Verwirrung für Nutzer, Pflegeaufwand, Nachfragen im Latest-Review). Duplikate sind **heute nicht automatisch abgelehnt**. Trotzdem nicht scaffolden, bis bestätigt.

---

## 2. Wenn NEU: Idee beanspruchen, dann Gerüst

1. AdapterRequests nochmal prüfen. Issue vorhanden: klar kommentieren, dass du entwickelst, und den späteren Repo-Link nachreichen. Zuweisung durch Maintainer folgt oft, ist aber **kein** Stopp vor dem Creator ([so ist AdapterRequests gedacht](https://github.com/ioBroker/AdapterRequests)).
2. Keins vorhanden: Request mit Herstellerlinks, API-Doku und Suchergebnis anlegen. Daumen hoch.  
   https://github.com/ioBroker/AdapterRequests
3. Dem Nutzer sagen: **Antrag auf die offizielle Liste erst**, wenn der Adapter existiert, den Checker besteht und auf npm liegt. Das Request-Issue ist kein Latest-PR.

Fragen: [Entwicklerforum](https://forum.iobroker.net/category/8/entwicklung) oder Telegram/Discord laut https://www.iobroker.dev/ — nicht als Issue an fremden Adaptern.

Starters-Telegram (Portal): https://t.me/+gsX-e8k4mLtmZjZk

---

## 3. Gerüst nur mit dem offiziellen Creator

**Nicht** den ganzen Adapterbaum vom Modell erzeugen. **Nicht** `package.json` / `io-package.json` von einem anderen (oder installierten) Adapter kopieren (`common.installedFrom` u. a.).

**Sondern:**

```bash
npx @iobroker/create-adapter@latest
```

oder Web: https://adapter-creator.iobroker.in/ bzw. https://www.iobroker.dev/create-adapter (Portal nicht immer erreichbar)  
CLI: https://github.com/ioBroker/create-adapter  
Template: https://github.com/ioBroker/ioBroker.template

Üblich: Node.js ≥ 18, npm ≥ 9; Pfad **ohne Leerzeichen**.

**Creator-Realität:** `npx @iobroker/create-adapter@latest` bevorzugen. Web-UI und Vorlagen können Nacharbeit brauchen; Issues/PRs im [create-adapter](https://github.com/ioBroker/create-adapter)-Repo sind bekannt — trotzdem kein KI-Gerüst als Ersatz.

Danach: **ab hier Projekt-`AGENTS.md` lesen** (Phase B). Die KI darf **Geräte-Logik, Parser, Tests, Doku** schreiben — keine zweite Projektstruktur erfinden.

Optional Copilot-Vorlage (Community): https://github.com/DrozmotiX/ioBroker-Copilot-Instructions

---

## 4. Häufige KI-Fehler (Kurz — Details in Projekt-`AGENTS.md`)

Quellen: [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide), [repositories README](https://github.com/ioBroker/ioBroker.repositories#development-and-coding-best-practices), vollständige Liste in der **mitgelieferten** `AGENTS.md`.

| Nicht | Sondern |
|-------|---------|
| Gerüst/`io-package` von der KI oder kopiert | nur Creator (§3); danach Repo-`AGENTS.md` |
| `admin/index_m.html` als neue UI | jsonConfig + i18n (**admin3**) |
| Überall `role: "state"` | gültige [State Roles](https://www.iobroker.com/docs/dev/stateroles.md) |
| `setObject` bei jedem Start | `setObjectNotExistsAsync` / `extendObjectAsync` |
| Enum `common.states` tauschen ohne Reset | erst `extendObjectAsync` mit `states: null`, dann neue Liste |
| `ack` ignorieren | Werte `ack=true`, Befehle `ack=false` |
| Global `setTimeout` | `adapter.setTimeout` / `setInterval`, in `unload` alles clearen |
| `process.exit()` | `adapter.terminate()` |
| README/Dev-Doku vermischen | Entwickler-Doku **`DEVELOPMENT.md`**; README englisch, **kein** Install via GitHub/tgz/git-npm — Nutzer: Admin oder `iob add` |
| `docs/en`, `docs/de` ignorieren | vorhandene Repo-Doku nutzen |
| DE Code/Kommentare im Adapter-Repo | Englisch (Kommentare, Commits, Logs, README) |
| i18n nur EN+DE | **11** Sprachen; `admin/i18n/<lang>.json` (Creator); `npm run translate` **oder** alle Sprachen selbst — am Ende kein Rest-Englisch |
| `bind` für Remote-IP | Listener: `bind`/`v6bind`; Ziel: `ip` |
| amend/rebase/force-push | nur mit ausdrücklicher Nutzerfreigabe |
| ESLint erfinden | `@iobroker/eslint-config`, `npm run lint` |

Weiter: [adapterref](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapterref.md), [jsonConfig](https://www.iobroker.com/docs/dev/adapterjsonconfig.md), `info.connection` für Verbindungsanzeige.

---

## 5. Entwickeln und testen

- Lokal: [dev-server](https://www.iobroker.com/docs/dev/devserver.md) — nicht die Produktiv-Wohnung.
- Tests: https://www.iobroker.com/docs/dev/adaptertesting.md — Actions **grün**, bevor Nutzer oder npm.
- Übersetzungen: wie Projekt-`AGENTS.md` (11 Sprachen, `admin/i18n/<lang>.json` oder React-Pfad); Weblate bei Bedarf.
- Type Detector: Tool auf https://www.iobroker.dev/ (Login).

---

## 6. Bevor Latest beantragt wird

Review-Checkliste im Portal (https://www.iobroker.dev/ — „Review Checklist“) und https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md durcharbeiten.

Adapter Check, alle Funde beheben:

- https://www.iobroker.dev/adapter-check (Login)
- https://adapter-check.iobroker.in/

CLI: `npx @iobroker/repochecker <github-repo-url> [branch]`

Maßgeblich: [repositories README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) und [Veröffentlichen](https://www.iobroker.com/docs/dev/adapterpublish.md). Kurz:

- GitHub `ioBroker.<name>` (großes **B**); `package.json`-`name` klein `iobroker.<name>`; GitHub-**Topics**.
- README englisch (Was, Gerät, Config); `## Changelog` / `## License` am Ende; Install nur Verweis **Admin** / `iob add` — siehe Projekt-`AGENTS.md`. https://www.iobroker.com/docs/dev/adapterdocs.md
- Lizenz in io-package **und** Datei `LICENSE`.
- `common.type`, `connectionType`, `dataSource`, `authors`; `author` in package.json.
- npm veröffentlicht; **`npm owner add bluefox iobroker.<name>`** (Einladung muss angenommen werden — bei Ablauf neu senden).
- GitHub Actions: mindestens Paket + Integration (Install/Start).
- Compact Mode getestet; unload vollständig.
- `common.news` nur für Versionen, die auf npm existieren.
- Keine `io-package.json` von einer **installierten** Instanz kopieren.

**npm** über das Creator-Release-Skript (`npm run release patch|minor|major`). Trusted Publishing: https://www.iobroker.com/docs/dev/adapternpm.md — npm-Versionen sind endgültig.

Video (DE, aus dem README): https://www.youtube.com/watch?v=7N8fsJcAdlE

---

## 7. Aufnahme in die offiziellen Listen

**Bevorzugt (Portal):** https://www.iobroker.dev/ → GitHub-Login → Adapter öffnen → Manage → **ADD TO LATEST**

**Alternative:** Fork https://github.com/ioBroker/ioBroker.repositories , `npm i`, dann:

```bash
npm run addToLatest -- --name <adaptername> --type <kategorie>
```

`sources-dist.json` **nicht** von Hand editieren. Im PR: AdapterRequests-Issue und warum kein Duplikat.

**Stable** erst nach Latest, [Forum-Testerthread](https://forum.iobroker.net/category/91/tester) mit Feedback und Discovery, wenn das Gerät findbar ist: https://github.com/ioBroker/ioBroker.discovery/blob/master/DEVELOPMENT.md

```bash
npm run addToStable -- --name <adaptername> --version <version>
```

Kommerzielle Adapter: Regeln im repositories-README — info@iobroker.net.

---

## 8. Was die KI darf und was nicht

**Erlaubt:** Protokoll-/Client-Logik, Parser, jsonConfig, Tests, englisches README, Checker-Fixes, PR-Text.

**Verboten bis Schritt 1:** neue Repo-Struktur, zweiter Adapter für dieselbe API, „sauberer Rewrite“ eines lebenden Adapters.

**Immer verboten:** nur Admin2 bei einem **neuen** Adapter; Fake-CI; Secrets im Git; `process.exit`; Adapter Check überspringen.

---

## 9. Portal

Aktuelle Karten: https://www.iobroker.dev/ (Creator, Adapter Check, Review-Checkliste, Weblate, Type Detector, Forum/Telegram-Links). Doku: https://www.iobroker.com/docs/dev/

---

## 10. Absatz zum Einfügen in jede KI (Phase A)

Kürzer für Alltag: [SKILL-KURZ.md](SKILL-KURZ.md). Nach dem Creator gilt die **Projekt-`AGENTS.md`**.

```
Du hilfst bei einem ioBroker-Adapter. https://www.iobroker.dev/ und https://github.com/Jey-Cee/iobroker-ai-developer-guide .
VOR Adapter-Dateien: suchen (sources-dist, npm, GitHub, AdapterRequests, Forum) — NUTZEN, MITMACHEN oder NEU.
Kein Gerüst ohne Bestätigung. Gerüst nur: npx @iobroker/create-adapter@latest.
Danach die AGENTS.md im Repo befolgen (offizielle Vorlage: ioBroker.example). PR an bestehende Adapter: Fork, kleine PRs.
Keine package/io-package kopieren. Latest erst nach Adapter Check und npm.
```
