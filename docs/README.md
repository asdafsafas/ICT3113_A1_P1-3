# Project documentation

The repository is split by assignment. Each assignment folder holds its own brief, slide deck,
documents, planning records and evidence. The system both assignments ran on stays at the root.

| Doc | What it covers | Owner |
|---|---|---|
| [setup.md](setup.md) | Installing Docker, running the service and Ollama (Windows and Mac), CPU-only check, troubleshooting | Zong Han |

## Assignment 1 — [`a1/docs/`](../a1/docs/)

| Doc | What it covers | Owner |
|---|---|---|
| [team-plan.md](../a1/docs/team-plan.md) | Who does what, timeline, hand-offs | Everyone |
| [architecture.md](../a1/docs/architecture.md) | Components, endpoints, baseline design, request log format | Zong Han |
| [golden-set.md](../a1/docs/golden-set.md) | From label sheets to agreement statistic, resolutions and the frozen golden set | Zong Han |
| [models.md](../a1/docs/models.md) | Choosing, pinning and checking candidate models; prompt rules | Tze Han |
| [load-testing.md](../a1/docs/load-testing.md) | Two-machine JMeter setup, load-test playbook, stress test, run log, test environment | Ridwan |
| [accuracy-testing.md](../a1/docs/accuracy-testing.md) | Accuracy test playbook and reading the report | Zong Han |
| [actual-jmeter-test.md](../a1/docs/actual-jmeter-test.md) | Running the official JMeter suite | Ridwan |
| [adaptive-stress-test.md](../a1/docs/adaptive-stress-test.md) | Adaptive stress test procedure and results | Ridwan |
| [person3-jmeter-todo.md](../a1/docs/person3-jmeter-todo.md) | Checkbox-based execution plan for Person 3's JMeter, evidence and slide work | Ridwan |
| [pre-freeze-steps.md](../a1/docs/pre-freeze-steps.md) | What to do, in order, before the prediction freeze | Everyone |
| [ridwan-branch-pr-plan.md](../a1/docs/ridwan-branch-pr-plan.md) | Phased checklist for aligning, validating and merging Ridwan's branch | Ridwan |
| [assignment-1-chat-summary.md](../a1/docs/assignment-1-chat-summary.md) | Working notes from the Codex session | Ridwan |

Planning records: [workload model](../a1/planning/workload-model.md) and
[requirements](../a1/planning/requirements.md) (Zong Han), plus the team
[prediction record](../a1/planning/prediction-record.md). All three were frozen before the
official benchmarks.

## Assignment 2 — [`a2/docs/`](../a2/docs/)

| Doc | What it covers | Owner |
|---|---|---|
| [a2-playbook.md](../a2/docs/a2-playbook.md) | Cascade settings, memory check, accuracy, S, speed tests on the two Macs | Everyone |
| [a2-tze-han-runbook.md](../a2/docs/a2-tze-han-runbook.md) | SUT setup, memory check, accuracy runs and agent hand-offs | Tze Han |
| [a2-ridwan-runbook.md](../a2/docs/a2-ridwan-runbook.md) | Terminal JMeter, remote run control, evidence checks and summary | Ridwan |
| [a2-deck-review.md](../a2/docs/a2-deck-review.md) | Review of the A2 deck against the brief, and the fixes applied | Ridwan |

Design records: [escalation rule](../a2/design/escalation-rule.md),
[accuracy limits](../a2/design/limits.md), [tuning analysis](../a2/design/tuning-analysis.md),
the [golden-set split](../a2/design/golden-split/) and the
[speed-test workload](../a2/design/speed-workload/). The
[prediction record](../a2/planning/a2-prediction-record.md) was frozen before the first A2 benchmark.

## Repository layout

```
docker-compose.yml       system under test: triage service + Ollama (CPU only)
.env.example             settings (copy to .env): model, prompt, Ollama options
service/                 the triage service (FastAPI), its prompts and the cascade
labeler/                 golden-set labelling app (see main README)
models/                  candidates.txt (chosen tags), models.lock.json (pinned digests)
loadtest/                JMeter test plans (triage.jmx, triage_a2.jmx), properties, ticket data
logs/service/            service request logs (committed)
docs/                    this index and setup.md
scripts/                 helper scripts (Python, standard library only)
  pull_models.py           pull and pin candidate models → models/models.lock.json
  export_protocol.py       labeler/protocol.json → a1/golden/PROTOCOL.md
  agreement.py             Cohen's/Fleiss' kappa + resolution sheets from label files
  build_golden.py          resolved sheets → a1/golden/golden_set.csv
  export_loadtest_data.py  course data → loadtest/data/tickets.tsv (+ ticket lengths)
  accuracy_test.py         golden set through POST /tickets → accuracy report
  summarise_jtl.py         JMeter results → p50/p95/p99, throughput, errors across runs
  reconcile.py             check a JMeter run against the service log
  split_golden.py          golden set → a2/design/golden-split (odd = tuning, even = test)
  a2_limits.py             A1 runs + test split → a2/design/limits.{md,json}
  a2_workload.py           build and check the A2 speed workload
  a2_accuracy.py           a configuration through POST /tickets → A2 accuracy report
  run_a2_speed.py          the three-run A2 speed test and its summary

a1/                      Assignment 1
  brief/                   the assignment brief
  presentation/            Group03.pptx and the deck builder
  docs/                    the documents listed above
  planning/                workload model, requirements, prediction record
  golden/                  PROTOCOL.md, label sheets, resolution sheets, golden_set.csv
  evidence/                smoke runs and the recorded test environment
  results/                 accuracy/, load/ (.jtl), archive/, dry-run/ (local only)

a2/                      Assignment 2
  brief/                   the assignment brief
  presentation/            Group03_A2.pptx (the submission)
  docs/                    playbook, the two runbooks, the deck review
  planning/                the frozen A2 prediction record
  design/                  escalation rule, limits, tuning analysis, golden split, speed workload
  results/                 accuracy/, speed/, s-measure/, memory-check/
```

## What must be committed, and when

| Item | When | Why |
|---|---|---|
| Independent label sheets | As soon as each labelling group finishes | Brief: submitted as evidence of independent labelling |
| Golden set + prediction record + model pins + prompt | Together, **before the first benchmark**, tagged `freeze` | Brief: commit history proves they came before measurements |
| Every `.jtl`, accuracy result and `logs/service/` file | After every run you might report | Brief: every number must reconcile with kept logs |
| A2 escalation rule + prediction record | Before the first A2 benchmark, tagged `a2-prediction-freeze` | Brief: predictions must precede measurement |
