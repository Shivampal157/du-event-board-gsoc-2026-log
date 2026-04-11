# Data Umbrella Event Board — GSoC 2026 log (after 31 March)

Mentor-friendly index of my **upstream** work on [`data-umbrella/du-event-board`](https://github.com/data-umbrella/du-event-board) **after the proposal deadline** (ongoing updates through bonding / coding period).

**Author:** [Shivampal157](https://github.com/Shivampal157)

---

## Why this repo exists

The proposal PDF is fixed at submit time, but GitHub keeps moving. This README is **one place** to see issues/PRs and short context—without opening every thread.

---

## 1. Schema & generator (YAML → JSON)

| Item | Link | Notes |
|------|------|--------|
| PR — validation + docs | Branch `prototype/validate-event-metadata` → open PR on upstream | Stricter `events.yaml` rules, optional fields documented, `EVENT_SCHEMA`-style checks, douki docstrings. Rebases on `main` while UI changed. |
| Follow-ups | Same PR / stacked commits | Resolved conflicts in `scripts/generate_events_json.py`; jsdom `window.scrollTo` mock in `src/test/setup.js`; douki docstring on `_validate_format` where the hook required it. |

---

## 2. Pytest for `generate_events_json`

| Item | Link | Notes |
|------|------|--------|
| Issue | [#164 — pytest coverage for generator validation](https://github.com/data-umbrella/du-event-board/issues/164) | Feature request (repo template). |
| PR | [#432 — pytest + CI](https://github.com/data-umbrella/du-event-board/pull/432) | `tests/`, `pytest` in `validate-events` + `conda.yaml`, CONTRIBUTING blurb; douki excludes `tests/`; Prettier on `CONTRIBUTING.md`; `scrollTo` mock so pre-commit Vitest stays quiet. |

*(If your PR number is not 432, edit the link above.)*

---

## 3. Quick diary (optional)

Use this block for **date-stamped** one-liners between releases:

| Date | Link | What changed | Status |
|------|------|----------------|--------|
| 2026-04 | *PR / issue* | *short* | open / merged |

---

## 4. Proposal materials

Full write-up and demo live in your **OSL / GSoC application**; this repo only tracks **post–31 March** GitHub activity on the Event Board.

---

*Last updated: April 2026*
