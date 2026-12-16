# Planung — Anlaufstelle (dieses Repo)

**Zweck:** Ideen sammeln und Texte/Entwürfe versionsicher ablegen — **ohne** von hier aus offizielle ioBroker-Repos zu verändern.

PRs/Issues an `ioBroker/*`, `AdapterRequests`, `dev-portal`, `create-adapter` oder den AI-Guide übernimmt **wer zuständig ist**, wenn es soweit ist. Bis dahin: Diskussion und Entwürfe **hier** (Issues/PRs an diesem Repo oder direkt in den Dateien).

**Forum:** [Bevor die KI einen Adapter baut](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut) — Rückmeldungen dort fließen in diese Planung ein.

---

## Leitlinie (von Anfang an)

1. **KI / Prompt:** Regeln dort, wo viele starten → Skills + `SKILL-KURZ.md` (Ergänzung zum [AI-Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide), kein Ersatz).
2. **Creator:** Wer über `npx @iobroker/create-adapter`, [adapter-creator.iobroker.in](https://adapter-creator.iobroker.in/) oder [iobroker.dev/create-adapter](https://www.iobroker.dev/create-adapter) (Portal zeitweise instabil) startet, soll **Spuren im Repo** und **Regeln im Projekt** haben — nicht nur einen externen Forentext.
3. **Prüfung:** Regelkonformität **automatisierbar** (Checker/Tests), nicht nur „lies die Doku“.
4. **Latest:** Transparenz beim Antrag (gesucht? [AdapterRequests](https://github.com/ioBroker/AdapterRequests/issues)? kein blindes Parallel-Projekt) → Template-Entwürfe unter `github/`.

Model-Anbieter (OpenAI/Anthropic) = **zusätzlich**; Alltagshebel: Portal, Creator, Aufnahmeprozess.

---

## Status der Bausteine

| Baustein | Stand in diesem Repo | Noch offen / Zielort |
|----------|----------------------|----------------------|
| KI-Skill lang (DE/EN) | vorhanden; inkl. `sources-dist.json`; beide Creator-URLs + Hinweis Portal | — |
| [SKILL-KURZ.md](SKILL-KURZ.md) | vorhanden | — |
| GitHub-Template-Entwürfe | unter `github/` | Merge durch Maintainer in AdapterRequests / ioBroker.repositories |
| Creator: Suche vor Gerüst | Idee (README) | **create-adapter** / dev-portal: Datenquellen, UX, Pflichtfragen |
| Creator: **AGENTS.md** im Output | **[AGENTS.md](AGENTS.md)** hier + Input für Core | **In Arbeit (Core):** [ioBroker.example/TypeScriptReact/AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) → create-adapter; Entwurf, gemeinsam schärfen (#24) |
| Repochecker / Regel-Tests im Projekt | Skill: manuell + CI; `npx @iobroker/repochecker` | **create-adapter oder Adapter-Template:** Repochecker in `npm test` / CI **optional**, mit abschaltbaren Checks (z. B. noch kein GitHub-Remote, keine Actions, kein jsdelivr) — damit die KI lokal iterieren kann; Ausgaben sind für Auto-Fix nutzbar (OliverIO) |
| Latest-PR: AdapterRequests + „kein Duplikat“ | Entwurf `github/PULL_REQUEST_TEMPLATE-latest-repo.md` | offizielles Template; **kein** automatisches Ablehnen von Duplikaten heute |
| PR an bestehende Adapter | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) | **Nicht** Aufgabe von create-adapter — bewusst separat (#18, #20–#23) |
| Regelwerk-Übersicht (Schichten) | [REGELWERK.md](REGELWERK.md) | — |
| Liste „Adapter suchen Mitstreiter“ | Verweis in PR-Doku | [community-adapters/info](https://github.com/iobroker-community-adapters/info) |

---

## Aus dem Forum verankert ([#86080](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut))

| Beitrag | Kernaussage | Im Repo |
|---------|-------------|---------|
| #4–6 OliverIO / Mopper | AGENTS im Creator, Repochecker im Test (abschaltbar) | [AGENTS.md](AGENTS.md) als Vorlage; Repochecker nur in Skills/PLANUNG |
| #9 Bluefox | `sources-dist.json`, Creator-URLs | Skills ✓ |
| #11 Bluefox | AGENTS in `create-adapter` templates/, PR will angeschaut | [REGELWERK.md](REGELWERK.md); offiziell create-adapter |
| #12–13 mcm1957 | Creator/Template-Nacharbeit, Pflege | Skills: `npx` bevorzugen, ehrlicher Hinweis |
| #15 crunchip | AGENTS im Planungs-Repo (Vorschlag) | [AGENTS.md](AGENTS.md) ✓ |
| #17 Jey Cee | „Regelwerk“ für Creator **und** direkte KI | [REGELWERK.md](REGELWERK.md) |
| #18 Shadowhunter23 | PR an **bestehende** Adapter, nicht nur Neu | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) |
| #20–#22 | WIP-Changelog, Fork-CI, Issues; ticaki: Release/Git-Regeln | pr-bestehende-adapter.md ✓ |
| #21 ticaki | Ausführliche Maintainer-AGENTS vs. Kurz-PR-Doku | nur allgemeine Punkte im Repo; Rest als Vorbild |
| #24 Bluefox | create-adapter überarbeitet; example-AGENTS als Entwurf, SPOF später Core | Verlinkt in [REGELWERK.md](REGELWERK.md); Planungs-Repo als möglicher Input |
| #26–#30 | Vergleich Planungs-/example-AGENTS; EN Kommentare, 11 Sprachen; PRs example | [AGENTS.md](AGENTS.md) angeglichen |
| #27–#28 mcm1957 | Lesbare Links; Forum verlinkt `AGENTS.md` → agents.md — Code/Backticks | URLs in README/REGELWERK |
| #29 OliverIO | `npm run translate` unzuverlässig | AGENTS: translate + KI-Nachkontrolle (#31 Bluefox) |
| #31 Bluefox | PRs → example, create-adapter | [example #144–#149](https://github.com/ioBroker/ioBroker.example/pulls?q=is%3Apr+author%3Acrunchip77+is%3Amerged) **merged** |
| mcm1957 (Nachzug) | `docs/`, `DEVELOPMENT.md`, Install Admin/`iob add` | in #149 / example-AGENTS |
| Bluefox (Forum) | Übernahme create-adapter | [Post 1367940](https://forum.iobroker.net/post/1367940) |

- **Hinweise allein** (Forum, isolierter Guide) greifen oft nicht — Einstieg ist der Chat.
- **Primärer Hebel:** Regeln **mit** dem Creator ins Repo legen (`AGENTS.md` / `CLAUDE.md`).
- **Sekundär:** Tests/Checker, mit denen die KI (und Menschen) sehen, ob es passt — Repochecker feingranular einbinden (Entwurf).
- **Dieses Repo:** Texte und Template-**Entwürfe**; Umsetzung in `ioBroker/create-adapter`, Portal, offizielle Templates.

---

## Nächste sinnvolle Schritte **nur in diesem Repo**

- Kurz-`AGENTS.md` / Skills an example-[AGENTS.md](https://github.com/ioBroker/ioBroker.example/blob/master/TypeScriptReact/AGENTS.md) halten (PRs #144–#149 sind drin).
- Optional: `beispiele/` mit 1–2 anonymen „Suche → mitmachen“-Fällen.
- Forum #86080 lesen; **keine** weiteren example-PRs nötig, bis neue Maintainer-Rückfragen.

---

## Bewusst **nicht** Aufgabe dieses Repos

- Telegram als Feedback-Kanal betreiben
- Offizielle PRs im Namen der Community eröffnen
- Issues an dev-portal/create-adapter ohne Rückendeckung