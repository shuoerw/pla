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
