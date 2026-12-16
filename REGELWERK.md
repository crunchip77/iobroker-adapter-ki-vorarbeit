# Regelwerk — wo welche Anweisung liegt

**Keine ioBroker-Policy.** Bei Widerspruch gilt [iobroker.dev](https://www.iobroker.dev/), [ioBroker.repositories](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) und der [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide).

---

## Nach der Suche: drei Wege

| Empfehlung | Du willst … | Anweisung hier |
|------------|-------------|----------------|
| **NUTZEN** | vorhandenen Adapter installieren | [SKILL-KURZ.md](SKILL-KURZ.md) / lange Skills — kein neues Repo |
| **MITMACHEN** | im **bestehenden** Adapter-Repo weiterbauen (Feature/Bug, Fork/PR) | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) |
| **NEU** | neues Gerät/API, neues `ioBroker.*`-Repo | [AGENTS.md](AGENTS.md) · [SKILL-KURZ.md](SKILL-KURZ.md) · lange Skills |

„Mitmachen“ in der Suche heißt: **dasselbe Projekt**, nicht „irgendwie bei ioBroker helfen“.

---

## Schichten (Chat → Repo → offiziell)

| Schicht | Datei | Wofür |
|---------|--------|--------|
| Chat (kopieren) | [SKILL-KURZ.md](SKILL-KURZ.md) | Eine Seite für jede KI |
| Ausführlich | [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) / [skill-ai-adapter-development.md](skill-ai-adapter-development.md) | Vollständiger Skill DE/EN |
| Agent im Projekt | [AGENTS.md](AGENTS.md) | Tools, die `AGENTS.md` / `CLAUDE.md` im Repo lesen — Schwerpunkt **neuer** Adapter |
| PR am bestehenden Repo | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) | Fremdes oder eigenes **bestehendes** Adapter-Repo, Pull Request |
| Offiziell | Portal, Guide, repositories-README | Maßgeblich für Aufnahme und Review |
| Creator-Entwurf (Core) | [ioBroker.example TypeScriptReact/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) | Liefert künftig mit überarbeitetem create-adapter — **Entwurf**, Forum [#24](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut/24) |

**Ziel (Forum / Maintainer):** [ioBroker.example/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (Forum [#86080](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut), PRs #144–#149 **merged**, [Post 1367940](https://forum.iobroker.net/post/1367940) → create-adapter). Planungs-[AGENTS.md](AGENTS.md) = **deutsche Kurzfassung**; bei Widerspruch gilt example + live-Doku.

**Forum-Hinweis:** Nackter Dateiname `AGENTS.md` kann zu [agents.md](https://agents.md/) verlinken — im Forum volle GitHub-URL oder `` `AGENTS.md` `` (#28).

**PR an fremde/bestehende Adapter** ([pr-bestehende-adapter.md](pr-bestehende-adapter.md)) bleibt **separat**: [create-adapter](https://github.com/ioBroker/create-adapter) erzeugt nur **neue** Adapter-Repos — nicht Forks, Issues oder PRs an bestehende Projekte. Die offizielle Creator-[AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) (Entwurf) gehört dazu; PR-Mithelfen eher Skills, [DrozmotiX Copilot-Instructions](https://github.com/DrozmotiX/ioBroker-Copilot-Instructions) oder repo-eigene Dateien.

---

## Entwürfe für offizielle Kanäle

| Thema | Hier |
|--------|------|
| AdapterRequests (Suche + Claim) | [github/ISSUE_TEMPLATE-adapter_requests.yml](github/ISSUE_TEMPLATE-adapter_requests.yml) |
| Latest-PR (Transparenz) | [github/PULL_REQUEST_TEMPLATE-latest-repo.md](github/PULL_REQUEST_TEMPLATE-latest-repo.md) |
| Roadmap | [PLANUNG.md](PLANUNG.md) |