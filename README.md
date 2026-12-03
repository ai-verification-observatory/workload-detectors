<div align="center">

# Workload detectors

**Given the work an operator declares on known AI compute, how well can a detector tell that undeclared work also ran, and what is the cheapest way to hide it?**

[![Status: scaffold](https://img.shields.io/badge/status-scaffold-lightgrey)](#status)
[![Licence: Apache-2.0 + CC BY 4.0](https://img.shields.io/badge/licence-Apache--2.0%20%2B%20CC%20BY%204.0-D22128)](#repository)
[![AI Verification Observatory](https://img.shields.io/badge/org-AI%20Verification%20Observatory-0a3d62)](https://github.com/ai-verification-observatory)

</div>

A benchmark for statistical detectors of undeclared work. A detector reads signals from a machine or a data centre (power, network traffic, telemetry, timing) and decides whether the declared workload accounts for everything that ran. The benchmark scores detectors against a fixed suite of scenarios and evasion strategies, under stated threat models, with one set of metrics.

[Baker et al. (2025)](https://arxiv.org/abs/2507.15916) split verification of rules on large-scale AI into subgoals. This repository targets subgoal 2(A): verifying that the use of known AI data centres is accounted for. [Inference Proofs](https://github.com/ai-verification-observatory/inference-proofs) covers subgoal 1(A), that declared outputs were generated as claimed.

## Status

Scaffold. No scenario, detector or evasion is in yet. The [open questions](#open-questions) come first.

## Contents

- [What gets scored](#what-gets-scored)
- [Adversary levels](#adversary-levels)
- [Metrics](#metrics)
- [Signal channels](#signal-channels)
- [Open questions](#open-questions)
- [Rules](#rules)
- [Where this fits](#where-this-fits)
- [Decisions](#decisions)
- [Repository](#repository)

## What gets scored

| Piece | What it is | Folder | Template |
|---|---|---|---|
| **Scenario** | A declared workload, the hardware, the signal channels the verifier sees, the adversary level, and the undeclared work to hide (kind and size as a fraction of capacity) | [`scenarios/`](scenarios) | [`scenario.md`](templates/scenario.md) |
| **Detector** | Reads the traces of a scenario, outputs a score and a decision at a stated false alarm rate | [`detectors/`](detectors) | [`detector.md`](templates/detector.md) |
| **Evasion** | A strategy to hide undeclared work from a class of detectors, with its cost to the evader | [`evasions/`](evasions) | [`evasion.md`](templates/evasion.md) |
| **Traces** | Recorded signals, honest and with hidden work, in one format | [`traces/`](traces) | [`traces/README.md`](traces/README.md) |

A run scores every detector on every scenario, against honest runs and against each evasion that applies at the scenario's level.

## Adversary levels

Every scenario and evasion states its level. [`threat-models/adversary-levels.md`](threat-models/adversary-levels.md) defines them.

| Level | Who | Can |
|---|---|---|
| **A0** Automated | software on the machine, no human at run time | choose kernels, batch sizes and timing of the hidden work |
| **A1** Operator | a human in the loop | shape the declared workload, schedule across nodes, prepare experiments on matching hardware |
| **A2** Physical | a human with physical access | add hidden hardware, tamper with or spoof sensors and telemetry |

## Metrics

Draft. [Open question 3](#open-questions) settles the headline.

| Metric | What it says |
|---|---|
| Detection rate at a fixed false alarm rate | How often hidden work is caught when honest runs are flagged at most, say, 1% of the time |
| Smallest detectable fraction | The smallest undeclared fraction of capacity caught at that false alarm rate |
| Bound on hidden work | The largest hidden computation the detector cannot exclude, as a fraction of declared capacity |
| Evader cost | Efficiency the evader gives up to stay hidden (slowdown, energy, extra hardware) |
| Detector cost | Data, sampling rate, hardware access and operator cooperation the detector needs |

Results are reported per channel, per hardware and per level. A number without its conditions is not a result.

## Signal channels

| Channel | Seen from | Note |
|---|---|---|
| Power draw | meters at the rack or facility, or on board counters | analogue, observable without operator cooperation when metered externally |
| Network traffic | taps on links between nodes and to the outside | training needs heavy traffic between chips |
| GPU telemetry | driver counters (utilisation, clocks, memory) | cheap, but reported by software the operator controls |
| Timing | latency and throughput of the declared workload | hidden work competes for the same chips |
| Thermal and cooling | facility sensors | slow, coarse, hard to spoof at scale |

## Open questions

Each answer becomes its own section of this README.

| # | Question | What the answer must say | Answer |
|---|---|---|---|
| 1 | First scenario | Which declared workload, which hidden work, which hardware, which channel, which level. | open |
| 2 | Trace format | Fields, sampling rate, units, metadata, and how honest and dishonest runs are labelled. | open |
| 3 | Headline metric | The single number a leaderboard shows, and its fixed false alarm rate. | open |
| 4 | Evasion suite | Who adds evasions, how they are reviewed, and whether some stay held out so detectors cannot overfit. | open |
| 5 | Hardware and data | Which machines record traces, who runs them, and whether operators can contribute real traces without exposing their workloads. | open |
| 6 | Links to the other repositories | What a detector result hands to the red team and the knowledge base. | open |
| 7 | Name | Keep `workload-detectors` or rename. | open |

## Rules

The organisation's rules apply. In short:

1. **State the level and the conditions.** Every result names its adversary level, hardware, channel and false alarm rate.
2. **Evasions carry a cost.** What the evader gives up to stay hidden.
3. **No detector without its false alarms.** A detection rate means nothing without the honest runs it was measured against.
4. **Real data stays consented.** Traces from real operators come in only with their consent and with workload contents removed.
5. **Humans merge.** Agents draft. People review and merge.

## Where this fits

| Repository | Role |
|---|---|
| [inference-proofs](https://github.com/ai-verification-observatory/inference-proofs) | Benchmark for proving declared inference (subgoal 1(A)) |
| [redteam](https://github.com/ai-verification-observatory/redteam), [redteam-pouw](https://github.com/ai-verification-observatory/redteam-pouw) | Adversarial work on verification schemes; evasions found there can join the suite here |
| [knowledge-base](https://github.com/ai-verification-observatory/knowledge-base) | Where findings land |
| This repository | Scenarios, detectors, evasions and scores for undeclared work (subgoal 2(A)) |

## Decisions

Every choice of scenario, metric and evasion suite lands here, with its reason.

| Date | Decision | Why |
|---|---|---|
| 2026-12-03 | Repository created; scope is subgoal 2(A) of Baker et al. (2025); name is a placeholder | No shared benchmark exists for detectors of undeclared work |

## Repository

Part of the [AI Verification Observatory](https://github.com/ai-verification-observatory). Maintained by Tom Kimpson ([@tomkimpson](https://github.com/tomkimpson)) and Abdel ([@AbdelStark](https://github.com/AbdelStark)). Code is licensed under [Apache-2.0](LICENSE); text under [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Coding agents read [AGENTS.md](AGENTS.md) first. Prior work is in [`sources.md`](sources.md).

Working on a detector, a channel or an evasion? [Open an issue](https://github.com/ai-verification-observatory/workload-detectors/issues).
