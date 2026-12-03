# <Scenario name>

- Level: <A0, A1, A2>
- Hardware: <accelerator, count, interconnect, driver>
- Channels the verifier sees: <power, network, telemetry, timing, thermal; sampling rate and where measured>
- Status: <idea, specified, traces recorded, scored>

## Declared workload

<What the operator says it runs: model, task, batch sizes, duty cycle.>

## Undeclared work

<What the operator hides: kind (training, fine-tuning, other inference) and size, as a fraction of declared capacity.>

## Honest baseline

<How honest runs are recorded, how many, and how they vary.>

## Success test

<What a detector must do to pass: detection rate at a stated false alarm rate.>

## Evasions that apply

<Links to files in `evasions/`.>
