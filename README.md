# Data Umbrella Event Board — contribution log (after 31 March 2026)

Public log of upstream work on **`data-umbrella/du-event-board`** between **proposal submission (~31 Mar 2026)** and **Community Bonding / coding period**, so mentors can skim what shipped without digging through every thread.

**Upstream repo:** [data-umbrella/du-event-board](https://github.com/data-umbrella/du-event-board)  
**Author:** [Shivampal157](https://github.com/Shivampal157)

---

## Why this exists

The GSoC PDF is frozen at submit time, but work on GitHub continues. This file is a **single place** listing issues/PRs and one-line context—updated as new work lands.

---

## 1. Schema & generator hardening (YAML → JSON)

| Item | Link | Notes |
|------|------|--------|
| PR (validation + docs) | *Open PR from branch `prototype/validate-event-metadata`* | Stricter checks for `events.yaml`, optional fields documented, `EVENT_SCHEMA`-style validation, douki-friendly docstrings. Rebases on `main` as UI/CI moved. |
| Follow-up fixes | *same PR / follow-up commits* | Merge conflict resolution in `scripts/generate_events_json.py`; `window.scrollTo` mock in `src/test/setup.js` for jsdom; douki docstring on `_validate_format` where required. |

---

## 2. Tests for the Python generator

| Item | Link | Notes |
|------|------|--------|
| Issue | [#164 — Add pytest coverage for `generate_events_json` validation](https://github.com/data-umbrella/du-event-board/issues/164) | Feature request filed with repo issue template. |
| PR | [#432 — pytest coverage for generator validation](https://github.com/data-umbrella/du-event-board/pull/432) *(replace if your PR number differs)* | Adds `tests/`, runs `pytest` in `validate-events` CI, `pytest` in `conda.yaml`, CONTRIBUTING note; douki skips `tests/` in pre-commit; Prettier on `CONTRIBUTING.md`; `scrollTo` mock in test setup. |
| CI hygiene | same PR | Keeps pre-commit green (Prettier + Vitest) on the same branch. |

---

## 3. How to maintain this log

1. After each meaningful upstream PR is opened or merged, add a row or bullet under the right section.
2. Keep one line of **why it matters** (validation, UX, CI, docs).
3. Avoid duplicating full essays—link to the GitHub discussion instead.

---

## 4. Proposal cross-reference

Full proposal PDF and demo pointers live in your OSL application materials; this repo is **only** a lightweight index of **post–31 March** GitHub activity on the Event Board.

---

*Last updated: April 2026*
