---
name: New Adapter for latest repository
about: Add one or multiple new adapters to the latest repository
title: ''
labels: ''
assignees: ''
---

<!--
Proposed merge into
ioBroker/ioBroker.repositories .github/PULL_REQUEST_TEMPLATE/latest-repo.md
Existing checklist kept; uniqueness + portal links added.
-->

**Not a duplicate / claimed request**

- [ ] I searched the adapter list, npm, GitHub, and [AdapterRequests](https://github.com/ioBroker/AdapterRequests/issues) (open and closed)
- [ ] AdapterRequests issue (required for a **new** adapter): https://github.com/ioBroker/AdapterRequests/issues/____
- [ ] Similar existing adapters I considered, and why this is not an extension of them:

_(If this only lists an adapter that already lived elsewhere and is not a new project, say so and skip a new AdapterRequests issue.)_

**Checklist**

- [ ] The adapter is published to NPM?
- [ ] `iobroker` org / `bluefox` invited as npm owner (`npm owner add bluefox iobroker.<name>`)?
- [ ] Scaffolded with [Adapter Creator](https://www.iobroker.dev/create-adapter) / `npx @iobroker/create-adapter@latest` (not copied from another adapter or an installed instance)?
- [ ] Developer Best practices are known and considered (see https://github.com/ioBroker/ioBroker.repositories#development-and-coding-best-practices)
- [ ] All requirements to bring a new adapter into Latest repository are fulfilled (see https://github.com/ioBroker/ioBroker.repositories#requirements-for-adapter-to-get-added-to-the-latest-repository)
- [ ] Self-review against [REVIEW_CHECKLIST.md](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md) and the Review Checklist on https://www.iobroker.dev/
- [ ] The adapter was checked by https://www.iobroker.dev/adapter-check and/or https://adapter-check.iobroker.in/ and no warnings or errors are shown? (If travis is mentioned but testing is ok then ignore this please)
- [ ] GitHub Actions: package + integration tests green
- [ ] Compact mode tested (start / run / stop / nothing left running / start again)
- [ ] Please add a link to Forum testing thread, if existing.

**Links (fill in)**

- GitHub adapter repo:
- npm package:
- Adapter Check result:
- Forum thread (if any):
- AI guide followed (if AI was used): https://github.com/Jey-Cee/iobroker-ai-developer-guide

**What will happen after creating this request?**

* We will review your adapter and give you feedback, this can need some time
* After this we add the adapter to the latest repository
* Once you got feedback please also add request to add to Stable repository

Preferred application path: https://www.iobroker.dev/ → log in → adapter → Manage → **ADD TO LATEST** (this PR is the git alternative).

Thank you for your new adapter in ioBroker!
