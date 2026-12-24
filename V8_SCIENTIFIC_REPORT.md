# RHABON CODE / CIaaS — V8 scientific report

24 December 2026 — Experimental research

## Test 1: historical continuity
The frozen synthetic suite contains 100 cases, 60 distinct query texts and six target actions. Exhaustive and cascade scoring agreed on all 100 first choices and achieved 97% top-1 accuracy. Candidate selection reduced 5,400 pairs to 1,295 (76.02%). Evidence plus BM25 on the shortlist also achieved 97%; Qwen alone on the shortlist achieved 66%. BM25 over all candidates achieved 39%. Ten cases appeared in the pilot; excluding them left 87/90 correct in both main arms. The CPU quality run reused scores and cannot establish an energy ratio.

## Test 2: selective inference
Twelve new synthetic queries were evaluated under three score profiles. Full inference (E), zero inference (F) and conditional inference (G) were compared. Conditional activation preserves the full-model first choice under the tested score contract; it does not guarantee correctness or recovery of discarded candidates.

| Profile | E correct | F correct | G correct | G agrees with E | G activations | E/G passes |
|---|---:|---:|---:|---:|---:|---:|
| Original | 8/12 | 8/12 | 8/12 | 12/12 | 0/12 | 132/0 |
| Narrow margin | 8/12 | 8/12 | 8/12 | 12/12 | 10/12 | 132/110 |
| Artificial tie | 8/12 | 4/12 | 8/12 | 12/12 | 12/12 | 132/132 |

The tie-profile net accuracy gain over zero inference was 33.33 percentage points (paired exploratory interval 0–66.67 points; exact p=0.219). Across profiles, 154/396 forward passes were avoided. These are repeated conditions on twelve distinct queries, not 36 independent queries.

## CPU package energy
Qwen2.5-3B-Instruct, AMD Ryzen 5 PRO 4650U, Windows Energy Meter CPU package channel, six CPU threads, sequential unbatched scoring. The screened warm repeat covered the original profile only. Of 42 windows, 36 were accepted and six excluded; maximum accepted background load was 4.81%. Short paths repeated each query 800 times to stabilize the meter. No idle baseline was subtracted.

| Metric | E | F | G |
|---|---:|---:|---:|
| Joules/query | 1600.845 | 0.006324 | 0.006194 |
| Joules/correct | 2401.268 | 0.009486 | 0.009291 |
| Milliseconds/query | 168895.72 | 1.1463 | 1.1458 |

G versus E reduced warm package energy by approximately 99.9996% (95% paired bootstrap interval 99.999503–99.999685%), or approximately 258,000-fold. All arms achieved 8/12 correct. G versus F differences in energy and latency span zero. First-pass unscreened narrow-margin and tie energy reductions were 16.8% and 0.76%, respectively; the latter involved identical model work. These are descriptive observations, not the screened headline result.

## Limitations
No wall-meter calibration, independent replication, production workload, optimized conventional retrieval baseline or industrial certification. Warm measurements exclude startup, networking and free-form generation. Synthetic labels are provisional. The headline depends on the original profile and sequential full-model baseline. V7 GPU and V8 CPU results are distinct benchmarks, not a hardware-normalized comparison. The two-case V8 T4 checkpoint is preliminary and not included in the CPU ratio.

## Evidence fingerprints
Private quality archives, SHA-256:
- Test 1: 80ecef72456db0bfc51d5e8ffadc721516d1bcc96783da48e22739dd10ccce32
- Test 2: bdfba72da6b099c9dbe6c66e78f152e78b5e9b4a3a4bdc33d63596ecee40559c

These fingerprints identify private evidence; they do not establish independent reproducibility. Implementation, individual scores, prompts and private archives are excluded from this public summary.

## Research outlook
V9: Edge AI and robotics, with prospective hardware measurements of energy, latency, safety and reliability.
