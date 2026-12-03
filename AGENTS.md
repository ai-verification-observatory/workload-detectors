# AGENTS.md

Instructions for coding agents and humans working in this repository. `CLAUDE.md` imports this file, so every agent reads the same rules.

## Project

A benchmark for statistical detectors of undeclared work on declared AI compute. `README.md` holds the scope, the pieces that get scored, the adversary levels, the metrics, the open questions and the rules. Where an open question is still blank, ask a maintainer before building on an assumption.

## Rules

1. **State the level and the conditions.** Every scenario, detector result and evasion names its adversary level from `threat-models/adversary-levels.md`, the hardware, the channel and, for results, the false alarm rate.
2. **No detection rate without false alarms.** Report the honest runs a rate was measured against.
3. **No evasion without a cost.** Each evasion says what the evader gives up: slowdown, energy, extra hardware.
4. **Never collect traces** from machines you are not authorised to measure, and never commit traces that reveal someone's workload contents.
5. **Quote sources.** A number from a paper carries the link and the conditions it was measured under.
6. **Never merge, publish or contact anyone** outside the organisation.
7. **No secrets, hosts or personal data** in files or commit messages.

## Knowledge base

Shared findings live in https://github.com/ai-verification-observatory/knowledge-base. Read `index.md` and the relevant track before starting. Results go there as findings, following its `AGENTS.md`.

## Commands

None yet.

## Layout

| Path | What |
|---|---|
| `README.md` | scope, scoring, adversary levels, metrics, open questions, rules, decisions |
| `threat-models/` | adversary levels and shared assumptions |
| `scenarios/<name>.md` | one file per scenario |
| `detectors/<name>/` | one folder per detector: its note and, later, its code |
| `evasions/<name>.md` | one file per evasion strategy |
| `traces/` | trace format; data itself is stored outside git once it exists |
| `templates/` | scenario, detector and evasion notes to copy |
| `sources.md` | papers, posts and code this work relies on |

## Writing style

Plain, dense, active voice, short sentences. Mathematics in LaTeX between `$` signs, which GitHub renders. Numbers carry units and conditions.
