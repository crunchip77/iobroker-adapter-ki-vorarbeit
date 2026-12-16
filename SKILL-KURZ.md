# ioBroker-Adapter — KI in einer Seite (Deutsch)

**Zum Kopieren in ChatGPT, Claude, Copilot, …**  
**Im Repository (nicht nur Chat):** [AGENTS.md](AGENTS.md) — kompakte Anweisung für Assistenten/IDEs, die eine Projekt-`AGENTS.md` auswerten (`CLAUDE.md` o. Ä. je nach Tool).  
Ausführlich: [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) · Offiziell: [iobroker.dev](https://www.iobroker.dev/) · [AI-Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide)

---

## Regel

**Kein neues Adapter-Projekt**, bis gesucht wurde und feststeht: **nutzen | mitmachen | wirklich neu**.  
Fork eines **bestehenden** Adapters zum Mithelfen ist erwünscht — PR-Ablauf: [pr-bestehende-adapter.md](pr-bestehende-adapter.md) · Übersicht: [REGELWERK.md](REGELWERK.md).

---

## 1. Suchen (Pflicht)

Adapterliste · **maschinenlesbar:** `sources-dist.json` (https://raw.githubusercontent.com/ioBroker/ioBroker.repositories/master/sources-dist.json) · npm · GitHub · [AdapterRequests](https://github.com/ioBroker/AdapterRequests/issues) · Forum

**Ausgabe vor dem ersten Code:**

```
Suchergebnis — Gerät/API:
Vorhandene Adapter:
Empfehlung: NUTZEN | MITMACHEN | NEU — weil:
```

---

## 2. Wenn NEU

AdapterRequests: kommentieren „ich entwickle“, später Repo-Link. Sonst Request anlegen.  
Gerüst **nur**: `npx @iobroker/create-adapter@latest` oder Web: https://adapter-creator.iobroker.in/ · https://www.iobroker.dev/create-adapter (Portal manchmal down → andere URL) — **nicht** Projekt von der KI erzeugen lassen, **nicht** fremde `package.json`/`io-package.json` kopieren.

---

## 3. Beim Code (KI-typische Fehler)

- Admin: **jsonConfig** + i18n, nicht nur `index_m.html`
- Rollen: gültige [State Roles](https://www.iobroker.com/docs/dev/stateroles.md), nicht überall `state`
- Timer: `adapter.setTimeout`/`setInterval`, in **`unload`** alles räumen (Compact Mode!)
- Kein `process.exit()` — `adapter.terminate()`
- README, Code, Kommentare, Commits, Logs: **englisch** · Dev-Doku: `DEVELOPMENT.md` · README: kein GitHub/tgz-Install (Nutzer: Admin / `iob add`) · i18n: EN, **11** Sprachen; `translate` oder selbst übersetzen, am Ende keine Rest-Englisch-Sprachen
- Passwörter: `encryptedNative`/`protectedNative`
- Basis: `@iobroker/adapter-core`

---

## 4. Vor „Latest“

[Adapter Check](https://www.iobroker.dev/adapter-check) / https://adapter-check.iobroker.in/ · npm · `npm owner add bluefox iobroker.<name>` · CI grün · [Repositories-README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md)

Latest bevorzugt: iobroker.dev → Manage → **ADD TO LATEST**

---

## Block zum Einfügen (ganzer Skill in Kurzform)

```
Du hilfst bei einem ioBroker-Adapter. Maßgeblich: https://www.iobroker.dev/ und https://github.com/Jey-Cee/iobroker-ai-developer-guide .

VOR allen Adapter-Dateien: Adapterliste, npm, GitHub ioBroker.*, AdapterRequests und Forum durchsuchen. Kurz ausgeben: NUTZEN, MITMACHEN am bestehenden Repo, oder NEU — mit Begründung. Fork zum Mithelfen ist ok; kein zweites Repo für dasselbe Gerät ohne Suche.

Nur bei NEU: AdapterRequests beanspruchen, dann ausschließlich npx @iobroker/create-adapter@latest (oder adapter-creator.iobroker.in / iobroker.dev/create-adapter). Kein KI-generiertes Gerüst, keine kopierten package-Dateien.

jsonConfig, gültige Roles, adapter.setTimeout, vollständiges unload, englischer Code/README/Commits, i18n 11 Sprachen (translate + Nachkontrolle), Adapter Check, dann Latest. Bei Widerspruch gilt das live ioBroker.repositories README.
```