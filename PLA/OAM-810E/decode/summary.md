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
