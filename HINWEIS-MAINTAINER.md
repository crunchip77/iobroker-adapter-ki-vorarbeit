# Hinweis für Maintainer (Entwurf zur Diskussion)

Diese Dateien sind **Vorschläge**. Sie ersetzen keine Live-Doku. Bei Widerspruch gelten:

1. [ioBroker Developer Portal](https://www.iobroker.dev/)
2. [ioBroker.repositories README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md)
3. [REVIEW_CHECKLIST.md](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md)
4. [ioBroker AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide)

## Dateien

| Datei | Vorgesehener Einsatz |
|-------|----------------------|
| `skill-ai-adapter-development.md` | Systemprompt / Copilot / AGENTS.md / Custom-GPT (englisch) |
| `skill-ai-adapter-entwicklung.md` | dasselbe auf Deutsch (Forum, Telegram, Guide) |
| `github/ISSUE_TEMPLATE-adapter_requests.yml` | Ersatz oder Merge in `ioBroker/AdapterRequests` `.github/ISSUE_TEMPLATE/adapter_requests.yml` |
| `github/PULL_REQUEST_TEMPLATE-latest-repo.md` | Ersatz oder Merge in `ioBroker/ioBroker.repositories` `.github/PULL_REQUEST_TEMPLATE/latest-repo.md` |
| `github/PULL_REQUEST_TEMPLATE-stable-repo.md` | optional, kleiner Nachzug für Stable |

## Einbau (Vorschlag)

- Skill: oben auf [iobroker.dev](https://www.iobroker.dev/), im [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide) und als erster Absatz der Adapter-Docs („Von der Idee zum Adapter“).
- Templates: bestehende Checklisten **behalten**, Blöcke „Existing adapters / AdapterRequests“ **ergänzen**.
- Tools: Cursor, Copilot, ChatGPT, Claude, Gemini — **kein** herstellerspezifisches Setup.

## Absicht

Doppelte und halb fertige Adapter vermeiden, **bevor** Code und Latest-Antrag entstehen. Mitmachen an bestehendem Code ist der bevorzugte Weg.
