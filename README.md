# ioBroker: bevor die KI einen Adapter baut

**Entwurf zur Diskussion** (Telegram / Maintainer). Keine offizielle ioBroker-Policy.

Ziel: Nutzer und KI **erreichen, bevor** Code und der Antrag auf die offizielle Adapterliste entstehen — damit nicht der zwölfte Adapter für dasselbe Gerät gebaut wird.

Live-Regeln bleiben:

- [iobroker.dev](https://www.iobroker.dev/)
- [ioBroker.repositories README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md)
- [REVIEW_CHECKLIST.md](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md)
- [AI Developer Guide (Jey-Cee)](https://github.com/Jey-Cee/iobroker-ai-developer-guide)

---

## Was zuerst tun? (Priorität)

| Aufwand | Maßnahme | Warum | In diesem Repo |
|--------|----------|--------|----------------|
| **Klein, schnell** | Skill/Prompt in jede KI (plus später eine Seite auf iobroker.dev) | Sitzt dort, wo Nutzer **heute** starten — nicht im Forum | `skill-ai-adapter-*.md` |
| **Mittel** | Adapter Creator: Suche + Pflichtfragen **vor** dem Gerüst | Fängt CLI/Web und KIs, die `npx @iobroker/create-adapter` vorschlagen | noch **nicht** gebaut (Creator/Portal) |
| **Mittel** | Latest-PR-Template: Suche + ähnlicher Adapter + AdapterRequests-Link | Harte Schleuse beim Antrag; Duplikate werden **heute nicht automatisch** abgelehnt | `github/PULL_REQUEST_TEMPLATE-latest-repo.md` |
| **Dauerhaft** | AdapterRequests als Claim (Kommentar „ich baue das“) vor „Add to latest“ | Transparenz; dieselbe Hürde wie die Zeile darüber, nur früher | `github/ISSUE_TEMPLATE-adapter_requests.yml` |

Zeile 3 und 4 sind **eine** Prozesskette (Request beanspruchen → im Latest-PR verlinken), kein Entweder-oder.

Forum allein trägt das nicht. Als Kanal nur: Link hierher.

---

## Inhalt dieses Repos

| Datei | Wozu |
|-------|------|
| [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) | Skill/Systemprompt, **Deutsch** |
| [skill-ai-adapter-development.md](skill-ai-adapter-development.md) | dasselbe, **Englisch** (Copilot, AGENTS.md, Custom-GPT) |
| [github/ISSUE_TEMPLATE-adapter_requests.yml](github/ISSUE_TEMPLATE-adapter_requests.yml) | Vorschlag für `ioBroker/AdapterRequests` |
| [github/PULL_REQUEST_TEMPLATE-latest-repo.md](github/PULL_REQUEST_TEMPLATE-latest-repo.md) | Vorschlag für Latest-PR (`ioBroker.repositories`) |
| [github/PULL_REQUEST_TEMPLATE-stable-repo.md](github/PULL_REQUEST_TEMPLATE-stable-repo.md) | optional Stable |
| [HINWEIS-MAINTAINER.md](HINWEIS-MAINTAINER.md) | Einbau, ohne bestehende Checklisten zu ersetzen |

Werkzeugneutral: kein Cursor-only-Setup.

---

## Skill in 30 Sekunden

1. **Suchen** (Adapterliste, npm, GitHub, AdapterRequests, Forum) — **bevor** Dateien angelegt werden.  
2. **Nutzen** oder **am bestehenden Adapter mitmachen**, wenn etwas Passendes da ist.  
3. Nur wenn wirklich neu: AdapterRequests **beanspruchen**, dann Gerüst **nur** mit dem [Adapter Creator](https://www.iobroker.dev/create-adapter).  
4. jsonConfig, gültige Roles, `adapter.setTimeout`, unload/Compact Mode, englisches README, [Adapter Check](https://www.iobroker.dev/adapter-check), dann Latest über iobroker.dev.

Fertiger Absatz zum Einfügen in jede KI: Abschnitt 10 in den Skill-Dateien.

---

## Telegram-Kurztext (kopierbar)

```
Vorschlag: KI-Nutzer sollen *vor* dem ersten Adapter-Code suchen, ob es den Adapter schon gibt, und lieber mitmachen als neu bauen.

Entwurf (Skill + GitHub-Templates, nicht offiziell):
https://github.com/crunchip77/iobroker-adapter-ki-vorarbeit

Priorität: 1) Skill/Prompt wo die KI startet  2) Creator-Suche vor dem Gerüst  3) Latest-PR ohne Duplikat-Check nicht „grün“  4) AdapterRequests als Claim.

Grundlage: iobroker.dev + https://github.com/Jey-Cee/iobroker-ai-developer-guide
```
