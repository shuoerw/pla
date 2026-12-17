## PLA ZW-M890P / prefill
Source revision: `415de8ce4bdcf1e7005a696e5bcc0a9cc88b6485`; functional matrix baseline: `38646e904784fbd3beeadafa2b9485dabc5cc09e`.
Test groups: {'PASS': 29}. PASS excludes SKIP; NOT_RUN means not executed.
Scripts without per-case reporting are counted at process level; see logs for detailed assertions.

| Test group | Status | Passed | Failed | Skipped | Seconds |
|---|---|---:|---:|---:|---:|
| environment | PASS | 28 | 0 | 0 | 0 |
| Qwen3.5-397B-A17B-flashqla | PASS | 1344 | 0 | 0 | 721.33 |
| Qwen4-Max-flashqla | PASS | 1344 | 0 | 0 | 240.59 |
| flashkda-dispatch | PASS | 40 | 0 | 0 | 4.92 |
| glm-kda-full | PASS | 1296 | 0 | 0 | 52.28 |
| kimi-kda-full | PASS | 2688 | 0 | 0 | 115.31 |
| flashkda-legacy-cp | PASS | 1 | 0 | 0 | 3.57 |
| flashkda-indexed-state | PASS | 1 | 0 | 0 | 2.42 |
| flashkda-int32-cu | PASS | 1 | 0 | 0 | 2.52 |
| flashkda-cp-plan-cache | PASS | 1 | 0 | 0 | 2.47 |
| flashkda-kernel1 | PASS | 1 | 0 | 0 | 2.42 |
| prefill-instrument-contract | PASS | 1 | 0 | 0 | 0.52 |
| prefill-instrument-graph-capture | PASS | 1 | 0 | 0 | 35.65 |
| flashkda-bt64-contract | PASS | 1 | 0 | 0 | 0.21 |
| flashkda-fla-dispatch-contract | PASS | 1 | 0 | 0 | 5.12 |
| flashqla-cp-planner-contract | PASS | 1 | 0 | 0 | 1.62 |
| flashkda-master | PASS | 48 | 0 | 0 | 5.02 |
| flashkda-master-short | PASS | 42 | 0 | 0 | 8.53 |
| flashkda-master-cp | PASS | 48 | 0 | 0 | 10.98 |
| flashkda-prepare-diagonal | PASS | 13 | 0 | 0 | 2.47 |
| flashkda-default-dispatch | PASS | 40 | 0 | 0 | 4.97 |
| flashkda-model-tp | PASS | 12 | 0 | 0 | 2.67 |
| flashqla-canonical | PASS | 1 | 0 | 0 | 7.47 |
| flashqla-model-tp | PASS | 50 | 0 | 0 | 7.69 |
| real-gate-kimi-prefill | PASS | 5 | 0 | 0 | 5.92 |
| real-gate-qwen-prefill | PASS | 2111 | 0 | 736 | 91.51 |
| kda-model-tp-serving-device | PASS | 22 | 0 | 0 | 249.38 |
| kda-model-tp-serving-trusted | PASS | 22 | 0 | 0 | 250.47 |
| kda-prefill-tc02 | PASS | 416 | 0 | 12 | 260.25 |
