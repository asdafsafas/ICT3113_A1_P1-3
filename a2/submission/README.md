# ICT3113 Assignment 2 — submission package (Group 03 / P1-3)

Upload the four files below to xSiTe. Due 2359, Friday 27 November 2026.

| File | What it is | Brief requirement | Copied from |
|---|---|---|---|
| `Group03_A2.pptx` | The 8-slide deck | Deliverables: "One PowerPoint file of at most 8 slides… File name: GroupNum_A2.pptx" | `a2/presentation/Group03_A2.pptx` |
| `Group03_A2_prediction-record.md` | Predictions frozen before any A2 benchmark | Supporting file: "the prediction record (Step 3)" | `a2/planning/a2-prediction-record.md` |
| `Group03_A2_escalation-rule.md` | The cascade rule and its two settings, written so another team could reproduce it | Supporting file: "the written escalation rule (Step 2)" | `a2/design/escalation-rule.md` |
| `Group03_A2_speed-workload-rows.md` | The 200 committed row numbers (rows 3200–3400), the 42 used per run, the three S rows and the three warm-up rows, with the length mix | Supporting file: "the list of row numbers used as the speed-test workload" | `a2/design/speed-workload/README.md` |

Each copy is byte-identical to the file it came from; the repository copies are the canonical ones.

## Repository

<https://github.com/asdafsafas/ICT3113_A1_P1-3> — the deck links to it on slide 1, and every figure
on slides 4 to 7 cites a file in it. All 24 cited paths resolve on `main`.

Where the evidence lives:

```
a2/design/limits.md                 the accuracy limits and how they were derived
a2/design/golden-split/             odd rows = tuning, even rows = test (committed first)
a2/results/accuracy/                per-configuration accuracy, per category, confusion matrices
a2/results/speed/                   the nine raw .jtl files, per-run JSON, service logs,
                                    docker stats and SUMMARY.md
a2/results/s-measure/S.json         the three timings S was taken from
a2/results/memory-check/            ollama ps evidence that both models stay resident
```

The commit history shows the prediction record and escalation rule were committed at 11:42 SGT on
17 November 2026, with the first A2 benchmark at 11:43 SGT, under the tag `a2-prediction-freeze`.

## Headline result

`qwen2.5:7b` alone is the recommendation. Both cascades met the accuracy limits (82.5% against a
73.5% floor, every category inside its 15-point limit), but neither sustained the fixed arrival
rate of 8.5626 tickets/min: they left 63 and 68 of 126 requests unfinished, while 7B alone
completed 126 of 126 at a mean p50 of 4.31 s.
