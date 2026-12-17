# ioBroker: bevor die KI einen Adapter baut

**Planungs-Anlaufstelle** und Entwurfssammlung. Keine offizielle ioBroker-Policy.

Ziel: Nutzer und KI **erreichen, bevor** unnötig neuer Code oder blinde PRs entstehen — damit nicht der zwölfte Adapter für dasselbe Gerät gebaut wird und Mitarbeit am **bestehenden** Repo sinnvoll bleibt.

**Offizielle Regeln:** [iobroker.dev](https://www.iobroker.dev/) · [ioBroker.repositories](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) · [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide)  
**Creator-AGENTS (Core):** [ioBroker.example TypeScriptReact/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md)

## Lizenz

[MIT](LICENSE) — wie von Maintainers in [#3](https://github.com/crunchip77/iobroker-adapter-ki-vorarbeit/issues/3) vorgeschlagen.

**Wie hier weiterarbeiten:** [PLANUNG.md](PLANUNG.md)

---

## Schnellstart

| Wer | Datei |
|-----|--------|
| Übersicht NUTZEN / MITMACHEN / NEU | **[REGELWERK.md](REGELWERK.md)** |
| Agent-Anweisung (neuer Adapter) | **[AGENTS.md](AGENTS.md)** |
| PR am bestehenden Adapter-Repo | **[pr-bestehende-adapter.md](pr-bestehende-adapter.md)** |
| KI-Prompt (eine Seite) | **[SKILL-KURZ.md](SKILL-KURZ.md)** |
| Langer Skill (**Phase A**, Chat ohne Repo) | [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) (DE) · [skill-ai-adapter-development.md](skill-ai-adapter-development.md) (EN) — im Adapter-Repo gilt [example-AGENTS](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) |

---

## Was zuerst tun? (Priorität — Planung)

| Aufwand | Maßnahme | In diesem Repo |
|--------|----------|----------------|
| **Klein** | Skill in jede KI | `SKILL-KURZ.md`, `skill-ai-adapter-*.md` |
| **Mittel** | Creator: Suche vor Gerüst | nur dokumentiert in [PLANUNG.md](PLANUNG.md) |
| **Mittel** | Latest-PR: Duplikat-Transparenz | `github/PULL_REQUEST_TEMPLATE-latest-repo.md` |
| **Dauerhaft** | AdapterRequests: Suche + Claim | `github/ISSUE_TEMPLATE-adapter_requests.yml` |

Einbau in offizielle Repos liegt bei den Verantwortlichen, nicht an diesem Planungs-Repo.

---

## Inhalt

| Datei | Wozu |
|-------|------|
| [REGELWERK.md](REGELWERK.md) | Welche Datei für welchen Weg |
| [AGENTS.md](AGENTS.md) | Agent-Kurzanweisung (angeglichen an example-AGENTS; PR-Mithelfen separat) |
| [pr-bestehende-adapter.md](pr-bestehende-adapter.md) | PR/Fork am bestehenden Adapter-Repo |
| [SKILL-KURZ.md](SKILL-KURZ.md) | Eine Seite zum Kopieren in die KI |
| [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) | Skill, Deutsch |
| [skill-ai-adapter-development.md](skill-ai-adapter-development.md) | Skill, Englisch |
| [PLANUNG.md](PLANUNG.md) | Roadmap/Status, was hier vs. offiziell passiert |
| [github/](github/) | Vorlagen für AdapterRequests / Latest (Entwurf) |
| [HINWEIS-MAINTAINER.md](HINWEIS-MAINTAINER.md) | Hinweise für möglichen späteren Einbau |

Werkzeugneutral — kein Editor- oder Hersteller-Setup.
