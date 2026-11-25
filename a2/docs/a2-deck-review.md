# A2 deck review — `a2/presentation/Group03_A2.pptx` vs the brief

Reviewed 25 Nov 2026 against `a2/brief/ICT3113_Assignment_2.pdf` and the committed evidence.
Working notes only; not a submission artifact.

## Status: all eight issues applied to the deck on 25 Nov 2026

| # | Issue | Where it landed |
|---|---|---|
| 1 | CPU and per-call compute evidence for the cascade collapse | new note strip under the slide 6 chart; slide 7 "why our forecast failed" rewritten |
| 2a | Three S timings and row numbers | slide 3, FIXED A2 LOAD panel |
| 2b | Docker RAM 9.70 GiB | slide 3, machine panel |
| 2c | Workload rows outside the golden set | slide 3, load-generator panel |
| 2d | Real A1 deltas (MAX_LOADED_MODELS 1->2, KEEP_ALIVE 24h->30m) | slide 3, WHAT CHANGED FROM A1 |
| 3 | Memory check reported (`ollama ps` sizes, 0 reloads) | slide 3, FAIRNESS CONTROLS |
| 4 | Three missing frozen predictions | slide 7 table, now 10 rows; footnote cites the freeze commit |
| 5 | Escalation-gap explanation and error-rate split | new note strip at the foot of slide 5 |
| 6 | Confusion-matrix pointer | new note strip at the foot of slide 4 |
| 7 | Full model tags and digests | slide 2, FULL RULE |
| 8 | "Built with Llama" attribution | slide 8 licence line |
| minor | `Errors` column renamed `Unfinished (no response)` | `a2/results/speed/SUMMARY.md` |
| minor | macOS 26.6 -> 26.6.2 | slide 3 |

### Follow-up fixes, same day

| Issue | What was wrong | Fix |
|---|---|---|
| Slide 6 chart plotted nothing | The hand-authored chart XML rendered only the limit line; the three configuration points never appeared | Chart rebuilt from scratch with canonical XY-scatter XML, keeping the deck's palette (navy circle, teal diamond, amber square, dashed red limit line), with per-point labels and a new embedded workbook |
| Slide 7 verdict colours | The three rows added earlier inherited the green RIGHT styling, so two WRONG verdicts were shown in green | Verdict cells recoloured from the table's own scheme (red B83A2E on F5DEDA for WRONG, green 2E7D4F on DCEBDD for RIGHT) and the body rows re-alternated |
| "Biggest category loss" had a mixed verdict | One row could not be colour-coded honestly (A wrong, B right) | Split into two rows, one per setting; the table is now 11 rows, 3 RIGHT and 7 WRONG |
| References were not clickable | Plain text, unlike the Assignment 1 deck | All seven references rewritten in the Assignment 1 IEEE style with real hyperlinks on six URLs; the repository URL on slide 1 is now a link too (white, underlined, so the cover design is unchanged) |

Verified by rendering each slide: 8 slides, one chart with all four series plotting, three tables,
all eight notes pages, seven working hyperlinks, nothing past a slide edge, no overlaps.
The original deck is unchanged in git history at commit `b3dab26` if anything needs reverting.

### Repository reorganised, 25 Nov 2026

The repo was split into `a1/` and `a2/`, each holding its own brief, presentation, docs, planning
records, design records and evidence; everything runnable (`service/`, `scripts/`, `loadtest/`,
`models/`, `labeler/`, `logs/`) stayed at the root because one system served both assignments.
Every path cited on the slides and in the speaker notes was updated to match, so all 24 cited
paths still resolve. The paths recorded *inside* run evidence (`.jtl`, `*_run.json`,
`*-audit.jsonl`, `service-*.jsonl`) were deliberately left as they were: they record what the runs
actually did at the time.

---


## Verdict

The deck is structurally compliant and the measurements reconcile with the raw data. Nothing
is fabricated and no figure is wrong. What is missing is (a) four small facts the brief
explicitly asks to be *written in the report*, and (b) the quantitative root-cause evidence
for the cascade's collapse, which is already in the repo but not on any slide.

## Verified correct — do not change

| Item | Checked against |
|---|---|
| 8 slides, filename `Group03_A2.pptx`, slide order matches the brief's table | deck |
| Overall limit 73.5% = 83.5% − 10; all 7 per-category limits = top − 15 pts | `a2/design/limits.json` |
| Split odd=tuning (98) / even=test (97), committed first (`a9d245b`) | `a2/design/golden-split/` |
| Rule + predictions committed 11:42 SGT, first benchmark 11:43 SGT; tag `a2-prediction-freeze` exists | `git log`, `git tag` |
| S = median(3.50, 2.79, 4.13) = 3.504 s; rate = 1/2S = 8.5626/min; run 300 s (min 5 min); timeout 300 s (≥10×S, ≥5 min); pause 360 s (timeout + 60 s) | `a2/results/s-measure/S.json` |
| 3 runs × 3 configs; identical 42-row set and schedule every run (log order differs only because saturated runs complete out of order) | `*_run.json` `rows_sent` |
| Pooled p95 13.26 / 280.01 / 276.07 s with n stated; no p99 | recomputed from the 9 `.jtl` files |
| Every slide 4–7 figure traces to raw data: completions, p50s, throughput, escalation fractions | `.jtl`, `service-*.jsonl`, `SUMMARY.md` |
| All three A1 candidates tested alone (A1 itself only had three) | `models/candidates.txt`, A1 deck |
| Failing singles correctly not speed-tested; cascade speed-tested anyway | brief Step 4 |
| Memory check done for both pairs; 0 reloads in all 9 runs | `a2/results/memory-check/` |
| Slide 6 chart: scatter, one point per config/setting, 73.5% limit line | `ppt/slides/charts/chart1.xml` |
| Test rate vs A1 client peak stated on the limitations slide | brief Step 4 |

## Issue 1 (biggest marks at risk) — the cascade's collapse is explained in words but not with numbers

Slide 7 says "both resident models competed for the same CPU. The backlog, rather than model
loading, dominated latency." That is the right mechanism, but no slide carries a single number
for it, so the deck cannot answer the obvious examiner question: *your own design model says
0.8 + 0.97 × 3.5 ≈ 4.2 s per ticket, which at one arrival every 7.0 s is ~60% utilisation — so
why 143 s?*

The answer is already in the committed logs:

**Ollama container CPU, 10 cores = 1000%** (`*_stats.csv`, load window 0–300 s vs drain):

| Config | CPU mean, load window | CPU mean, 360 s drain | Mem peak |
|---|---:|---:|---:|
| 7B alone (3 runs) | 419% / 455% / 487% | 1% | 5.44 GiB |
| Cascade A (3 runs) | 863% / 991% / 944% | 996–1015% | 6.88 GiB |
| Cascade B (3 runs) | 906% / 939% / 961% | 1008–1028% | 6.75 GiB |

**Per-call compute, excluding queue wait** (`ollama_prompt_eval_ms + ollama_eval_ms`, medians):

| Model | Isolated | Inside the cascade under load | Inflation |
|---|---:|---:|---:|
| `llama3.2:1b-instruct-q4_K_M` | 0.67 s (memory check) | 16.1 / 16.7 / 16.3 s | ~24× |
| `qwen2.5:7b` | 2.91–3.31 s (7B-alone runs) | 21.7 / 29.9 / 27.3 s | ~8× |

What this establishes, and what the deck currently leaves on the table:

1. 7B alone used under half the cores on average and fell to **1% CPU during the drain** — the
   queue genuinely cleared.
2. The cascades pinned **all 10 cores for the whole load window and the entire 360 s drain** —
   they were still saturated when the run was cut off.
3. The cost is not "two calls instead of one". Each call's *own compute* inflated 8–24×, because
   two resident runners each sized for the full core count contend. That is a positive-feedback
   collapse: contention slows each call, the backlog grows, more calls overlap, contention worsens.
4. Peak memory was 6.88 GiB of 9.70 GiB and reloads were 0, so **swapping and model thrashing are
   ruled out** — this was CPU, not RAM. That matters because the brief's hard cascade constraint
   is a memory one, and the team passed it; the machine failed on a different axis.

**Fix.** Add a three-line block to slide 6 (it has room under the chart) or replace the current
sentence on slide 7:

> Why the cascade lost: Ollama CPU averaged 419–487% of 10 cores for 7B alone and fell to 1% in
> the drain; for both cascades it averaged 863–991% and stayed above 996% through the whole 360 s
> drain. Per-call compute alone (excluding queue) inflated from 0.67 s to ~16 s for the 1B and
> from ~3.0 s to 22–30 s for the 7B. Peak memory 6.88/9.70 GiB and 0 reloads rule out swapping
> and model thrashing: two co-resident runners contend for the same 10 cores, so each call slows,
> the backlog grows and the latency runs away.

Evidence: `a2/results/speed/*/*_stats.csv`, `a2/results/speed/*/service-*.jsonl`.

## Issue 2 — four facts the brief asks to be written in the report are missing from slide 3

All four are already in the repo; this is transcription, not new work.

a. **The three S timings and the three row numbers.** Brief Step 4: "Write S, the rate and the run
   length in your report, with the three timings and the three ticket row numbers you took S from."
   Slide 3 gives only S, the rate and the length.
   Fix: `S = median(3.50, 2.79, 4.13 s) from rows 3405, 3530, 3738`. (`a2/results/s-measure/S.json`)

b. **RAM given to Docker.** Brief fixes "the test machine, including its CPU count and the RAM given
   to Docker and to the Ollama container." Slide 3 says "16 GB", which is the host.
   Fix: `16 GB host · 9.70 GiB to the Docker VM · Ollama capped by the VM`. This is also the number
   the cascade's memory constraint is measured against, so it is worth having on the slide.

c. **Workload provenance.** Brief: tickets must come "from your rows outside the golden set", with
   some typical and some long.
   Fix: `42 arrivals, rows 3200–3241 of the committed 3200–3400 list, outside the golden set;
   median 885 chars, 4 of the first 30 above the p90 length (1605 chars)`.
   (`a2/design/speed-workload/README.md`)

d. **What actually changed from A1.** Slide 3's "WHAT CHANGED FROM A1" panel lists only the arrival
   rate. Also changed: `OLLAMA_MAX_LOADED_MODELS` 1 → 2 (required by the cascade),
   `OLLAMA_KEEP_ALIVE` 24h → 30m, `OLLAMA_MAX_QUEUE=512` recorded. These were **identical across all
   three A2 configurations** (verified: the 7B-alone runs also ran with `MAX_LOADED_MODELS=2`), which
   is exactly what the brief polices — so say both halves.
   Fix: `Ollama settings held constant across all three configs: NUM_PARALLEL=1, NUM_CTX=4096,
   MAX_LOADED_MODELS=2, KEEP_ALIVE=30m, temp 0, seed 42. Changed vs A1: MAX_LOADED_MODELS 1→2 (the
   cascade needs both resident) and KEEP_ALIVE 24h→30m.`
   (`a2/results/speed/*/\*_health.json`, `a2/docs/a2-playbook.md:52`)

## Issue 3 — the memory check is not reported on a slide

The Design component (6%) lists "Memory check done and reported". The check was done properly for
both pairs, but the deck only says "Both models resident; reload count audited" on slide 3, with the
`ollama ps` evidence left in the speaker notes.

Fix: one line on slide 2 (next to the FULL RULE block) or slide 3:

> Memory: `ollama ps` shows `qwen2.5:7b` 5.1 GB and `llama3.2:1b-instruct-q4_K_M` 1.2 GB resident
> together at 100% CPU, `OLLAMA_MAX_LOADED_MODELS=2`, in a 9.70 GiB Docker VM; 0 reloads in all 9
> official runs.

Evidence: `a2/results/memory-check/qwen2.5-7b+llama3.2-1b-instruct-q4_K_M/SUMMARY.md`.

## Issue 4 — slide 7 omits three committed predictions, two of them required by Step 3

Step 3 required predictions on *escalation fraction, accuracy and median latency per setting* and on
*which categories lose most*. The slide compares six items and reports 3 RIGHT / 3 WRONG. The frozen
record contains more, and the missing ones are mostly misses. Marks here are for the analysis of
where predictions were wrong, not for being right, so owning them gains marks.

| Frozen prediction | Expected | Observed | Verdict | On slide? |
|---|---|---|---|---|
| Test-set escalation, A | 88–95% (pt 91%) | 96.9% | WRONG (above range) | **no** |
| Test-set escalation, B | 84–92% (pt 88%) | 92.8% | WRONG (just above) | **no** |
| Test-set accuracy, A | 78–83% (pt 81%) | 82.5% | RIGHT | no |
| Test-set accuracy, B | 77–82% (pt 80%) | 82.5% | WRONG (0.5 pt above) | no |
| Category losing most, A | Credit reporting, 0–6 pts; no other category loses | CR unchanged at 75.0%; **Money transfer −5.2 pts** | WRONG (named the wrong category) | **no** |
| Category losing most, B | Money transfer, 5–12 pts | Money transfer −5.2 pts | RIGHT | **no** |
| B is the faster cascade | B < A | A 143.06 s < B 148.16 s | WRONG | **no** |
| S in 2.5–3.5 s | 2.5–3.5 s | 3.504 s | RIGHT (at the edge) | no |

Fix: add three rows to the slide 7 table — test-set escalation (A/B), "category losing most" (A wrong,
B right), and "B is the faster cascade" (wrong) — and one clause in the "WHY OUR FORECAST FAILED"
block: *the rule accepted even fewer tickets than we allowed for, so the fast path we designed for
barely existed*. Source: `a2/planning/a2-prediction-record.md`.

## Issue 5 — the accuracy-test vs speed-test escalation gap is not explained on-slide

Brief Step 4: "It may differ from the accuracy-test figure, because the tickets are different.
Explain any large gap." The gap is 96.9% → 81.4% (A) and 92.8% → 75.9% (B). The notes explain the
*denominator*, not the *mix*.

Fix, on slide 5: *Lower than the accuracy test because the speed workload (rows 3200–3241) contains
more tickets the 1B labels Mortgage or Credit card, so fewer escalate; denominators are also partial
where a timed-out request produced no service-log line.*

## Issue 6 — confusion matrices are only in the speaker notes

Step 4 lists the confusion matrix as one of the three things to report. With the 8-slide cap, keeping
them in the notes is defensible, but a marker who does not open the notes will record it as absent.

Fix: one line on slide 4 — `Confusion matrices: speaker notes and a2/results/accuracy/*.md`.

## Issue 7 — model tag shorthand

Slides 2 and 4 say `llama3.2:1b`; the locked candidate is `llama3.2:1b-instruct-q4_K_M`
(digest `22bc6b92eb01`). The brief fixes models "identified by the same Ollama tags and digests".

Fix: use the full tag once on slide 2 or 3, and consider adding the two short digests
(`845dbda0ea48`, `22bc6b92eb01`) to slide 3.

## Issue 8 — "Built with Llama" attribution dropped

The A1 deck carried it; the Llama 3.2 Community License requires the attribution, and the deployed
cascade calls the 1B.

Fix: slide 8 licence line becomes `... Llama 3.2 (Meta Community — "Built with Llama") ...`.

## Minor

- `a2/results/speed/SUMMARY.md` labels its summary column **Errors** with values 68 and 63, while the
  per-run table (correctly) calls the same requests **Unfinished** and the deck says "0 explicit HTTP
  errors". The deck's framing is the right one; rename the summary column to
  `Unfinished (no response)` so a marker cross-checking the repo does not read it as a contradiction.
- Slide 5 could state the error rate split explicitly: `HTTP error rate 0% in all 9 runs; no-response
  rate 40.5 / 64.3 / 57.1% (A) and 45.2 / 50.0 / 54.8% (B)`.
- Slide 3 says macOS 26.6; the recorded value is 26.6.2 (`a1/evidence/smoke-prototype/env/service_machine.txt`).
- The slide 6 chart plots only the three speed-tested configs, which is correct (the other two have no
  latency), but the y-axis starts at 70% so 0.5B and 1B are invisible. Optional one-line note:
  `0.5B (15.5%) and 1B (33.0%) fail the accuracy limit and were not speed-tested.`

## Submission checklist

- `Group03_A2.pptx` — 8 slides. Due 2359, Fri 27 Nov, via xSiTe.
- Supporting files to submit alongside: `a2/planning/a2-prediction-record.md` (predictions),
  `a2/design/escalation-rule.md` (rule), `a2/design/speed-workload/README.md` or `speed_tickets.tsv` (row numbers).
- Raw `.jtl` and service logs stay in the repo — present and reconciling.
