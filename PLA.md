# PLA Both Platforms Functional Test Summary

## PLA OAM-810E / decode
Source revision: `415de8ce4bdcf1e7005a696e5bcc0a9cc88b6485`; functional matrix baseline: `38646e904784fbd3beeadafa2b9485dabc5cc09e`.
Test groups: {'PASS': 37}. PASS excludes SKIP; NOT_RUN means not executed.
Scripts without per-case reporting are counted at process level; see logs for detailed assertions.

| Test group | Status | Passed | Failed | Skipped | Seconds |
|---|---|---:|---:|---:|---:|
| environment | PASS | 36 | 0 | 0 | 0 |
| Qwen3.5-397B-A17B-cuda | PASS | 213 | 0 | 0 | 15.54 |
| Qwen3.5-397B-A17B-k_last | PASS | 59 | 0 | 0 | 28.67 |
| Qwen3.5-397B-A17B-k_last_packed | PASS | 59 | 0 | 0 | 11.74 |
| Qwen3.5-397B-A17B-k_last_mtp | PASS | 288 | 0 | 0 | 292.7 |
| Qwen4-Max-k_last | PASS | 56 | 0 | 0 | 27.01 |
| Qwen4-Max-k_last_packed | PASS | 56 | 0 | 0 | 11.95 |
| Qwen4-Max-k_last_mtp | PASS | 272 | 0 | 0 | 275.86 |
| Kimi-K3-k_last | PASS | 58 | 0 | 0 | 13.23 |
| Kimi-K3-k_last_packed | PASS | 58 | 0 | 0 | 11.18 |
| Kimi-K3-k_last_mtp | PASS | 278 | 0 | 0 | 157.51 |
| gdn-noncontiguous-stride | PASS | 1 | 0 | 0 | 4.82 |
| gdn-replayssm-common | PASS | 1 | 0 | 0 | 200.95 |
| gdn-replayssm-sglang | PASS | 1 | 0 | 0 | 47.53 |
| gdn-replayssm-hlm | PASS | 1 | 0 | 0 | 293.68 |
| kda-mega-fusion | PASS | 72 | 0 | 0 | 33.27 |
| kda-mtp-sglang | PASS | 193 | 0 | 0 | 263.5 |
| kda-replayssm-vllm | PASS | 79 | 0 | 0 | 32.02 |
| kda-mega-fusion-fp16 | PASS | 1 | 0 | 0 | 5.63 |
| kda-mtp-windows | PASS | 114 | 0 | 0 | 90.55 |
| kda-spec-recurrent | PASS | 1 | 0 | 0 | 8.58 |
| kda-pad-slot | PASS | 1 | 0 | 0 | 4.82 |
| kda-commit-layouts | PASS | 1 | 0 | 0 | 47.39 |
| kda-verify-layouts | PASS | 1 | 0 | 0 | 57.99 |
| sanity-check | PASS | 133 | 0 | 0 | 16.74 |
| k-last-state-dtype | PASS | 1181 | 0 | 43 | 80.83 |
| generated-k-last | PASS | 1 | 0 | 0 | 1.52 |
| instrument-graph-capture | PASS | 1 | 0 | 0 | 37.07 |
| model-tp-k_last | PASS | 82 | 0 | 0 | 73.68 |
| model-tp-k_last_packed | PASS | 82 | 0 | 0 | 54.15 |
| model-tp-k_last_mtp | PASS | 820 | 0 | 0 | 498.52 |
| cpu-accuracy-contracts | PASS | 99 | 0 | 0 | 7.07 |
| instrument-cpu-contract | PASS | 1 | 0 | 0 | 2.22 |
| gdn-replay-common-static | PASS | 1 | 0 | 0 | 0.42 |
| gdn-replay-cached-static | PASS | 1 | 0 | 0 | 0.41 |
| gdn-replay-sglang-static | PASS | 1 | 0 | 0 | 0.31 |
| gdn-replay-oracle | PASS | 1 | 0 | 0 | 2.62 |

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

## PLA ZW-M890P / decode
Source revision: `415de8ce4bdcf1e7005a696e5bcc0a9cc88b6485`; functional matrix baseline: `38646e904784fbd3beeadafa2b9485dabc5cc09e`.
Test groups: {'PASS': 37}. PASS excludes SKIP; NOT_RUN means not executed.
Scripts without per-case reporting are counted at process level; see logs for detailed assertions.

| Test group | Status | Passed | Failed | Skipped | Seconds |
|---|---|---:|---:|---:|---:|
| environment | PASS | 36 | 0 | 0 | 0 |
| Qwen3.5-397B-A17B-cuda | PASS | 213 | 0 | 0 | 12.88 |
| Qwen3.5-397B-A17B-k_last | PASS | 59 | 0 | 0 | 15.98 |
| Qwen3.5-397B-A17B-k_last_packed | PASS | 59 | 0 | 0 | 7.52 |
| Qwen3.5-397B-A17B-k_last_mtp | PASS | 288 | 0 | 0 | 136.76 |
| Qwen4-Max-k_last | PASS | 56 | 0 | 0 | 15.18 |
| Qwen4-Max-k_last_packed | PASS | 56 | 0 | 0 | 7.47 |
| Qwen4-Max-k_last_mtp | PASS | 272 | 0 | 0 | 125.15 |
| Kimi-K3-k_last | PASS | 58 | 0 | 0 | 8.62 |
| Kimi-K3-k_last_packed | PASS | 58 | 0 | 0 | 6.77 |
| Kimi-K3-k_last_mtp | PASS | 278 | 0 | 0 | 59.13 |
| gdn-noncontiguous-stride | PASS | 1 | 0 | 0 | 2.52 |
| gdn-replayssm-common | PASS | 1 | 0 | 0 | 115.75 |
| gdn-replayssm-sglang | PASS | 1 | 0 | 0 | 31.05 |
| gdn-replayssm-hlm | PASS | 1 | 0 | 0 | 134.96 |
| kda-mega-fusion | PASS | 72 | 0 | 0 | 19.54 |
| kda-mtp-sglang | PASS | 195 | 0 | 0 | 167.79 |
| kda-replayssm-vllm | PASS | 79 | 0 | 0 | 17.08 |
| kda-mega-fusion-fp16 | PASS | 1 | 0 | 0 | 2.97 |
| kda-mtp-windows | PASS | 116 | 0 | 0 | 68.43 |
| kda-spec-recurrent | PASS | 1 | 0 | 0 | 4.77 |
| kda-pad-slot | PASS | 1 | 0 | 0 | 2.52 |
| kda-commit-layouts | PASS | 1 | 0 | 0 | 26.39 |
| kda-verify-layouts | PASS | 1 | 0 | 0 | 41.86 |
| sanity-check | PASS | 133 | 0 | 0 | 9.43 |
| k-last-state-dtype | PASS | 1216 | 0 | 8 | 56.49 |
| generated-k-last | PASS | 1 | 0 | 0 | 0.77 |
| instrument-graph-capture | PASS | 1 | 0 | 0 | 19.03 |
| model-tp-k_last | PASS | 82 | 0 | 0 | 36.47 |
| model-tp-k_last_packed | PASS | 82 | 0 | 0 | 26.56 |
| model-tp-k_last_mtp | PASS | 820 | 0 | 0 | 248.13 |
| cpu-accuracy-contracts | PASS | 99 | 0 | 0 | 3.97 |
| instrument-cpu-contract | PASS | 1 | 0 | 0 | 1.07 |
| gdn-replay-common-static | PASS | 1 | 0 | 0 | 0.21 |
| gdn-replay-cached-static | PASS | 1 | 0 | 0 | 0.21 |
| gdn-replay-sglang-static | PASS | 1 | 0 | 0 | 0.21 |
| gdn-replay-oracle | PASS | 1 | 0 | 0 | 1.72 |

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

