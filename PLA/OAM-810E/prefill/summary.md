## PLA OAM-810E / prefill
Source revision: `415de8ce4bdcf1e7005a696e5bcc0a9cc88b6485`; functional matrix baseline: `38646e904784fbd3beeadafa2b9485dabc5cc09e`.
Test groups: {'PASS': 25}. PASS excludes SKIP; NOT_RUN means not executed.
Scripts without per-case reporting are counted at process level; see logs for detailed assertions.

| Test group | Status | Passed | Failed | Skipped | Seconds |
|---|---|---:|---:|---:|---:|
| environment | PASS | 24 | 0 | 0 | 0 |
| Qwen3.5-397B-A17B-flashqla | PASS | 1344 | 0 | 0 | 267.77 |
| Qwen4-Max-flashqla | PASS | 1344 | 0 | 0 | 459.16 |
| flashkda-dispatch | PASS | 40 | 0 | 0 | 9.73 |
| glm-kda-full | PASS | 1296 | 0 | 0 | 108.86 |
| kimi-kda-full | PASS | 2688 | 0 | 0 | 234.71 |
| flashkda-legacy-cp | PASS | 1 | 0 | 0 | 7.72 |
| flashkda-indexed-state | PASS | 1 | 0 | 0 | 4.77 |
| flashkda-int32-cu | PASS | 1 | 0 | 0 | 4.62 |
| flashkda-cp-plan-cache | PASS | 1 | 0 | 0 | 4.72 |
| flashkda-kernel1 | PASS | 1 | 0 | 0 | 4.62 |
| flashkda-tc01-auto-cp | PASS | 1 | 0 | 0 | 4.72 |
| prefill-instrument-contract | PASS | 1 | 0 | 0 | 0.87 |
| prefill-instrument-graph-capture | PASS | 1 | 0 | 0 | 88.78 |
| flashkda-bt64-contract | PASS | 1 | 0 | 0 | 0.36 |
| flashkda-fla-dispatch-contract | PASS | 1 | 0 | 0 | 8.68 |
| flashqla-cp-planner-contract | PASS | 1 | 0 | 0 | 2.78 |
| flashkda-default-dispatch | PASS | 40 | 0 | 0 | 10.03 |
| flashkda-model-tp | PASS | 12 | 0 | 0 | 5.52 |
| flashqla-canonical | PASS | 1 | 0 | 0 | 11.98 |
| flashqla-model-tp | PASS | 50 | 0 | 0 | 12.34 |
| real-gate-kimi-prefill | PASS | 1 | 0 | 4 | 6.22 |
| real-gate-qwen-prefill | PASS | 2703 | 0 | 144 | 95.87 |
| kda-model-tp-serving-device | PASS | 22 | 0 | 0 | 444.98 |
| kda-model-tp-serving-trusted | PASS | 22 | 0 | 0 | 444.73 |
