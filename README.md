# RHABON CODE / CIaaS V8 — Selective Intelligence

**Experimental research — 24 December 2026**

From LLM inference optimization to selective intelligence.

## Results

| Benchmark | Result |
|---|---|
| V7 Tesla T4 GPU energy reduction | 63.01% (95% CI 62.66–63.39%) |
| V8 Test 1 historical synthetic suite | 97/100 top-1, exhaustive and cascade |
| V8 Test 1 candidate reduction | 76.02% (54 to 12.95 mean candidates) |
| V8 Test 2 conditional/full decision agreement | 36/36 across three profiles of 12 queries |
| V8 Test 2 original-profile accuracy | 8/12 in each arm |
| V8 Test 2 warm CPU package energy reduction | 99.999613% (conditional vs full, original profile only) |

## Experimental scope

V8 uses Qwen2.5-3B-Instruct on an AMD Ryzen 5 PRO 4650U. In Test 2, conditional inference activated on 0/12 original, 10/12 narrow-margin and 12/12 artificial-tie queries. It avoided 154 of 396 candidate forward passes across the three profiles. In the tie profile, conditional and full inference achieved 8/12 correct versus 4/12 for zero inference.

The screened original-profile warm CPU repeat measured 1,600.845 J/query for full inference, 0.006324 J/query for zero inference and 0.006194 J/query for conditional inference. The conditional reduction versus full was 99.999613% (paired 95% interval 99.999503–99.999685%). All three arms achieved 8/12 correct. The conditional and zero-inference energy difference interval includes zero. The measurement is CPU package energy, not whole-device energy. Full scoring was sequential and unbatched. Short paths were measured over repeated requests; these repetitions do not increase the accuracy sample size.

V7 and V8 are distinct experimental benchmarks, not a direct hardware-normalized comparison. Synthetic fixtures, provisional labels, small sample sizes, lack of independent replication and lack of an optimized conventional baseline limit generalization. The two-case V8 T4 checkpoint (71.15%) is preliminary, with original telemetry archive unavailable and matched accuracy unverified.

## Research continuity

[V7 research repository](https://github.com/DanielRoscaCIaaS/ciaas-t5-skymap)

Detailed implementation and private audit archives are not included. No license is granted by this publication.
