# AGENTS.md — ioBroker-Adapterbau

> Kompakte Agent-Anweisung für dieses Planungs-Repo und für `ioBroker.*`-Projekte.  
> Ergänzt [SKILL-KURZ.md](SKILL-KURZ.md) und die langen Skills — ersetzt sie nicht.  
> **Neue Adapter aus dem Creator:** maßgeblich [ioBroker.example TypeScriptReact/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (u. a. Forum [#86080](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut), example-PRs #144–#149, create-adapter). Diese Datei = **Kurzfassung DE**.  
> Bei Widerspruch: **live** [iobroker.dev](https://www.iobroker.dev/), [Repositories-README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md), [AI-Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide).

---

## Wann du diese Datei meinst

- **Neuer** Adapter (eigenes Repo nach Creator) oder Arbeit an diesem Planungs-Repo
- **Pull Request an ein bestehendes** Adapter-Repo (Feature/Bug) → [pr-bestehende-adapter.md](pr-bestehende-adapter.md) und [REGELWERK.md](REGELWERK.md)

---

## 0. Bevor du Dateien anlegst (Pflicht bei **neuem** Adapter)

**Kein** neues Repo/`io-package.json`, bis gesucht und entschieden: **nutzen | mitmachen | wirklich neu**.  
Fork eines **bestehenden** Adapters zum Mithelfen ist ok.

**Suchen** (wie in der offiziellen example-`AGENTS.md`):

- UI: https://www.iobroker.com/adapters  
- [`sources-dist.json`](https://raw.githubusercontent.com/ioBroker/ioBroker.repositories/master/sources-dist.json) (`meta` / `io-package.json`)  
- npm `iobroker.*`, GitHub ioBroker-Org + [Community Adapters](https://github.com/iobroker-community-adapters)  
- [AdapterRequests](https://github.com/ioBroker/AdapterRequests/issues) (offen **und** geschlossen), Forum

**Kurz ausgeben:**

```
Suchergebnis — Gerät/API:
Vorhandene Adapter:
Empfehlung: NUTZEN | MITMACHEN | NEU — weil:
```

- **NUTZEN:** bestehender Adapter reicht — kein neues Projekt.  
- **MITMACHEN:** Fork am bestehenden Repo — kein zweiter Adapter fürs gleiche Gerät ohne Nutzer-OK.  
- **NEU:** erst nach Suche + Nutzer-Zustimmung.

**Kein** `io-package.json`, GitHub-Repo oder volles Gerüst, bis **NUTZEN | MITMACHEN | NEU** bestätigt ist.

Nur bei **NEU:** AdapterRequests — vorhandenes Issue **kommentieren** („ich entwickle“, später Repo-Link) oder **neues** Issue anlegen. Maintainer-Zuweisung ist **kein** Pflicht-Stopp vor dem Creator (Antrag auf Latest erst wenn Adapter auf npm ist).

Parallelen Adapter zu bestehender Lösung: einmal warnen (Duplikat-Verwirrung); heute **kein** Auto-Ablehnen bei Latest — trotzdem ohne Nutzer-Bestätigung nicht scaffolden.

**Empfehlung MITMACHEN:** im **vorhandenen** Repo weiterarbeiten — Details für PRs: [pr-bestehende-adapter.md](pr-bestehende-adapter.md). **Nur bei NEU:** mit §1 (Creator) weitermachen.

---

## 1. Projektstart (Gerüst)

- **Nicht** komplettes Adapter-Projekt von der KI erzeugen lassen.  
- **Nicht** `package.json` / `io-package.json` von anderem oder **installiertem** Adapter kopieren (`installedFrom` usw.).  
- **Sondern:** `npx @iobroker/create-adapter@latest` (Pfad ohne Leerzeichen) oder Web:
  - https://adapter-creator.iobroker.in/
  - https://www.iobroker.dev/create-adapter (Portal kann hängen → andere URL oder `npx`)

Danach erst Geräte-Logik, Tests, README — keine zweite Projektstruktur erfinden.

**Planung im Chat (Nutzer-Workflow):** Zuerst kompakter Architektur-Plan (States/Rollen, jsonConfig-Felder, `onReady`/Polling/`onUnload`) — erst nach Freigabe Code in kleinen Häppchen.

---

## 2. Stack & Code (Standards + typische KI-Fehler)

| Thema | So |
|--------|-----|
| Basis | `@iobroker/adapter-core`, `async`/`await`, keine Callbacks |
| Admin | **admin3** = `admin/jsonConfig.json` (+ i18n); Pflicht bei **neuen** Adaptern laut [repositories-README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md). **Keine** neue `index_m.html` / Materialize |
| i18n | `admin/i18n/<lang>.json` (Creator/jsonConfig); neue Texte **englisch**; **11** Sprachen; `npm run translate` **oder** alle Sprachen selbst übersetzen — am Ende jede Sprache vollständig, kein Rest-Englisch; `translate` ist nicht immer vollständig (danach nachprüfen); kein `words.js` |
| Objekte | `device` / `channel` / `folder` → `state` auf letzter Ebene; **alle** Eltern anlegen; IDs `A-Za-z0-9-_` |
| Rollen | Gültige [State Roles](https://www.iobroker.com/docs/dev/stateroles.md) — nicht überall `role: "state"` |
| Timer | `this.setTimeout` / `this.setInterval`; in **`onUnload`** alles räumen (**Compact Mode** testen) |
| Ende | Kein `process.exit()` — `this.terminate()` (adapter-core) |
| States | `setObjectNotExists` / `extendObject` (in Code: `*Async`) statt blind `setObject`; **`common.states` ersetzen:** erst `extendObjectAsync` mit `states: null`, dann neue Liste; **ack** beachten (`true` = Wert, `false` = Befehl) |
| Secrets | `encryptedNative` + `protectedNative`; nie Passwörter ins Log |
| Verbindung | Bei Verbindung zu Fremdsystem: `connectionType` in `common` (falls passend) + `info.connection`-State (im io-package/`objects` wie Creator) und Wert **laufend** setzen (`setConnectionState` bzw. State) — Admin grün/gelb/rot |
| Config-Namen | Eigener Server: `port`, `bind` / `v6bind`; **Ziel-IP:** `ip`, nicht `bind` |
| Dateien | Eigene Dateien über ioBroker-Dateispeicher, nicht `/opt/iobroker` selbst bauen |
| Sprache im Repo | Code, **Kommentare**, Commits, README, Logs **englisch** (Review/Wartung; Forum #26/#27) |
| Doku | Vorhandene `docs/en`, `docs/de`, … nutzen; **Entwickler**-Doku in `DEVELOPMENT.md`, nicht README |
| README | Englisch (Was, Geräte, Config, States); **kein** Install über GitHub/tgz/git-npm — Nutzer: Admin oder `iob add <adapter>`; Changelog/License am Ende |
| TypeScript | Strikte Typen, kein unnötiges `any`; JS mit JSDoc; ESLint mit `@iobroker/eslint-config` |
| Fehler | `try`/`catch`, `this.log.error`/`warn` mit **kurzem Kontext** |
| Git | **Kein** amend/rebase/force-push ohne **ausdrückliche** Nutzerfreigabe (ticaki / example-Vorlage) |
| Diff | **Minimal** — funktionierenden Bestand außerhalb der Aufgabe nicht umschreiben |

Scripts/Deps/`package.json`-Scripts am **bestehenden Repo** ausrichten; Mocha-`test`-Scripts nicht umbauen.

---

## 3. Test, Release, Latest

- GitHub Actions (Paket + Integration) **grün** vor Veröffentlichung  
- Lint vor Release: `npm run lint` — ESLint-Regeln siehe **§2** (TypeScript / `@iobroker/eslint-config`)  
- Release: `@alcalzone/release-script`, Changelog `### **WORK IN PROGRESS**`, `common.news` nur für Versionen auf npm — **nur der Mensch** startet das Release-Skript (KI nicht, kein Dry-Run)  
- Eigene Releases: `@iobroker/testing` ≥ **6.3.4**, ggf. `@iobroker/legacy-testing` **4.0.7**  
- Adapter Check: https://www.iobroker.dev/adapter-check · https://adapter-check.iobroker.in/ · `npx @iobroker/repochecker <repo>`  
- npm: `npm owner add bluefox iobroker.<name>`  
- Latest: iobroker.dev → Manage → **ADD TO LATEST** (oder PR `ioBroker.repositories`)  
- **Fremde** Community-Adapter: keine Maintainer-PRs ohne deren üblichen Weg (Fork, kleines Thema, kein Version-Bump ohne Absprache) — siehe [pr-bestehende-adapter.md](pr-bestehende-adapter.md)

---

## 4. Chat-Stil (Agent)

- Kurz, direkt, keine langen Einleitungen  
- Nur relevante Code-Ausschnitte; keine kompletten Dateien ohne Wunsch  
- Pfad-Links und `startLine:endLine:path` bei Bestandscode

---

## 5. Referenzen (nicht alles auswendig)

| Was | Wo |
|-----|-----|
| Übersicht Pfade | [REGELWERK.md](REGELWERK.md) |
| PR bestehendes Repo | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) |
| Öffentlicher Skill-Kurztext | `SKILL-KURZ.md` in diesem Ordner (GitHub-Repo) |
| Ausführlich DE/EN | `skill-ai-adapter-entwicklung.md` / `skill-ai-adapter-development.md` |
| Chat-Starter (lokal) | `iobroker-dev/.cursor/prompts.md` am Entwicklungs-PC |
| Cursor Rules (lokal) | `~/.cursor/rules/` + `iobroker-dev/.cursor/rules/` |
| Review | [REVIEW_CHECKLIST.md](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md) |
| Offizielle Creator-AGENTS (Entwurf) | [ioBroker.example/TypeScriptReact/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) |