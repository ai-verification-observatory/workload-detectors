# Adversary levels

**Status: draft.** Every scenario and evasion in this repository is stated against one of these levels. Change them only by a decision in `README.md`. The levels match those in [redteam-pouw](https://github.com/ai-verification-observatory/redteam-pouw/blob/main/threat-models/adversary-levels.md), so results can be compared across repositories.

The operator declares a workload on known compute and wants to run undeclared work as well (for example, training while declaring inference) without a detector noticing. The verifier sees only the signal channels the scenario gives it.

## A0: automated

Software on the machine, with no human at run time.

- Chooses kernels, batch sizes, precision and the timing of the hidden work.
- Interleaves hidden work with the declared workload on the same chips.
- Cannot change hardware, firmware or sensors.

A0 evasions can be built and run by agents end to end.

## A1: operator

A0, plus a human in the loop.

- Shapes the declared workload to leave room or cover for hidden work.
- Schedules hidden work across nodes and across time.
- Prepares experiments in advance on matching hardware to learn what the detector sees.
- Knows the detector's design, though not its random choices.

## A2: physical

A1, plus physical access to the hardware.

- Adds hardware the verifier does not know about.
- Tampers with, replays or spoofs sensor readings and telemetry.
- Changes firmware, including the software that reports counters.

## Shared assumptions

- The declared workload is known to the verifier, as a description it can model or re-execute.
- Unless a scenario says otherwise, the verifier controls its own sensors and the operator controls everything else.
