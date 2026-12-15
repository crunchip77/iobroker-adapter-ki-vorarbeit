# ioBroker-Adapterentwicklung — KI-Skill (werkzeugneutral)

Diesen Text als Systemprompt, Copilot-Instruction, AGENTS.md, Custom-GPT oder Projektanweisung verwenden. **Nicht** an einen Editor oder Hersteller gebunden.

**Im Repository (nicht nur Chat):** [REGELWERK.md](REGELWERK.md) · [AGENTS.md](AGENTS.md) (Kurz; neuer Adapter) · [example-AGENTS](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (Creator-Entwurf) · [pr-bestehende-adapter.md](pr-bestehende-adapter.md) (PR). Kopieren: [SKILL-KURZ.md](SKILL-KURZ.md).

**Live-Regeln gewinnen.** Widerspricht dieser Skill den Portalen, gilt die aktuelle Seite.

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

Danach darf die KI **Geräte-Logik, Parser, Tests, README-Text** schreiben — keine zweite Projektstruktur erfinden.

Optional Copilot-Vorlage (Community): https://github.com/DrozmotiX/ioBroker-Copilot-Instructions

---

## 4. Was Modelle falsch machen — so ist es richtig

Quellen: [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide) und [Coding Best Practices](https://github.com/ioBroker/ioBroker.repositories#development-and-coding-best-practices).

| Nicht | Sondern |
|-------|---------|
| Neue UI nur als `admin/index_m.html` | jsonConfig (`admin/jsonConfig.json` / `.json5`), i18n. Neue Adapter: **admin3**; Admin2 optional. |
| Überall `role: "state"` | Gültige [State Roles](https://github.com/ioBroker/ioBroker/blob/master/doc/STATE_ROLES.md) — [Doku](https://www.iobroker.com/docs/dev/stateroles.md). Type Detector: https://github.com/ioBroker/ioBroker.type-detector (Portal-Tool auf iobroker.dev, Login). |
| States unter States | `device` / `channel` / `folder` → `state` nur auf der letzten Ebene. **Jedes** Elternobjekt anlegen. IDs: bevorzugt `A-Za-z0-9-_`. Schema: https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md |
| Node-`setTimeout` / `setInterval` | `adapter.setTimeout` / `adapter.setInterval` und clear. In `unload` **alles** räumen. Compact Mode: Start → Lauf → Stopp → nichts übrig → Start. |
| `process.exit()` | `adapter.terminate()` |
| Passwörter im Log oder Klartext | `encryptedNative` + `protectedNative`. Keine Secrets loggen, auch nicht debug. |
| Standardmäßig `setObject` | `setObjectNotExists` oder `extendObject`. |
| `ack` ignorieren | Finale Werte `ack=true`; Kommandos `ack=false`. |
| Deutsches README / nur deutsche Logs | README **nur Englisch**. Logs Englisch, außer 1:1 von externer Quelle. Weitere Sprachen: `doc/<lang>/` + `common.docs`. |
| Texte hart in jsonConfig | i18n; https://translator.iobroker.in/ ; Weblate https://weblate.iobroker.net/ |
| CI weglassen oder erfinden | Creator-Workflow `test-and-release.yml` behalten (Paket + Integration). |
| `schedule`/Cron gegen Cloud-APIs | `setTimeout`-Kette; Last verteilt; keine parallelen Polls, solange der vorige Request läuft. |
| Dateien unter `/opt/iobroker` | ioBroker-Dateispeicher. |
| Direkter DB-Zugriff | nur `@iobroker/adapter-core`. |
| `bind` für **fremde** Geräte-IP | Eigener Server: `port`, `bind` / `v6bind`. Gegenstelle: `ip`, nicht `bind`. |
| vis-2-Widget beliebig benannt | `vis-2-widget-xxxx`. |
| `ioBroker` / `Adapter` in `common.title` | Kurzer englischer Title; Übersetzungen in `titleLang` (languages, nicht „Länge“). |
| Unbenutztes `www` / `widgets` / `docs` / `tab_m` | Löschen. `adminTab` nur nach Absprache mit Core (@Apollon77). |
| ESLint aus dem Gedächtnis | `@iobroker/eslint-config`. |

Adapter-Referenz: https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/adapterref.md  
Sicherheit: https://www.iobroker.com/docs/dev/adaptersecurity.md  
Logging: https://www.iobroker.com/docs/dev/logging.md  
JSON-Config: https://www.iobroker.com/docs/dev/adapterjsonconfig.md  
Beispiel: https://github.com/foxriver76/ioBroker.denon

Externe Verbindung: `info.connection` (Objekt in io-package), damit Admin grün/gelb/rot zeigen kann.

---

## 5. Entwickeln und testen

- Lokal: [dev-server](https://www.iobroker.com/docs/dev/devserver.md) — nicht die Produktiv-Wohnung.
- Tests: https://www.iobroker.com/docs/dev/adaptertesting.md — Actions **grün**, bevor Nutzer oder npm.
- Übersetzungen: neue Texte **englisch**; alle **11** Sprachen in `admin/i18n/` — `npm run translate`, danach prüfen ob noch Englisch in anderen Sprachen steht und ggf. selbst übersetzen (`npm run translate` ist nicht immer zuverlässig, Forum #29/#31); Weblate (https://github.com/ioBrokerTranslator/doc).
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
- README englisch, wozu der Adapter da ist, **Link zu Gerät/Hersteller**, nutzbare Anleitung, `## Changelog`, zuletzt `## License`. Keine npm-/GitHub-Install-Anleitung. https://www.iobroker.com/docs/dev/adapterdocs.md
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

## 9. Links von https://www.iobroker.dev/ (Startseite)

An der Live-Startseite spiegeln; Bezeichnungen wie im Portal.

| Portal-Eintrag | URL / Hinweis |
|----------------|---------------|
| Documentation | https://www.iobroker.com/docs/ |
| Best Practices | Portal-Karte → https://www.iobroker.com/docs/dev/bestpractices.md |
| Review Checklist | Portal-Karte → auch https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md |
| Developer Forum | https://forum.iobroker.net/category/8/entwicklung |
| Tester | https://forum.iobroker.net/category/91/tester |
| Telegram (Development Starters) | Portal; Invite https://t.me/+gsX-e8k4mLtmZjZk |
| Telegram (Development EN/DE) | Links auf dem Portal |
| Discord | Link auf dem Portal |
| Adapter Creator | https://adapter-creator.iobroker.in/ · https://www.iobroker.dev/create-adapter (Portal instabil möglich) |
| Adapter Check | https://www.iobroker.dev/adapter-check |
| Weblate | https://weblate.iobroker.net/ |
| Type Detector | Portal-Tool (Login) + https://github.com/ioBroker/ioBroker.type-detector |

---

## 10. Absatz zum Einfügen in jede KI

```
Du hilfst bei einem ioBroker-Adapter. Folge https://github.com/Jey-Cee/iobroker-ai-developer-guide
und https://www.iobroker.dev/ . Bevor du Adapter-Dateien schreibst: Adapterliste, npm, GitHub
ioBroker.*, AdapterRequests und Forum durchsuchen. Lieber vorhandenen Adapter nutzen oder erweitern.
Wenn wirklich neu: erst AdapterRequests-Issue anlegen/beanspruchen, Gerüst nur mit
npx @iobroker/create-adapter@latest (oder Web-Creator oben). jsonConfig, gültige Roles,
adapter.setTimeout, unload/Compact Mode, englisches README, Adapter Check, dann Latest über
iobroker.dev. Keine package-Dateien von anderen Adaptern kopieren. Live-README von
ioBroker.repositories hat Vorrang.
```
