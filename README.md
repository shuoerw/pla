# PLA regression results for PR #135

**All 124 functional groups passed on [`415de8c`](https://github.com/t-head/pla/commit/415de8ce4bdcf1e7005a696e5bcc0a9cc88b6485).** The two board inventories contain 60 and 64 groups respectively. The combined PLA checker returned 0. Both boards passed all 294 OpenOPForge daily precision cases.

[PR #135](https://github.com/t-head/pla/pull/135) · [Full PLA group tables](PLA.md) · [Group CSV](groups.csv) · [Skip coverage by test ID](skip-coverage.csv)

## PLA functional tests

| Board | Decode | Prefill | Checks passed | Failed | Skipped | Groups missing |
|---|---:|---:|---:|---:|---:|---:|
| OAM-810E | [36/36](PLA/OAM-810E/decode/summary.md) | [24/24](PLA/OAM-810E/prefill/summary.md) | 13,842 | 0 | 191 | 0 |
| ZW-M890P | [36/36](PLA/ZW-M890P/decode/summary.md) | [28/28](PLA/ZW-M890P/prefill/summary.md) | 13,859 | 0 | 756 | 0 |

Totals exclude environment probes. PLA counts scripts that provide only a process exit code once. The board inventories use the repository’s default case selections, including the built-in sample sizes on selected tensor-parallel groups. Both boards ran all 133 sanity tests and all 1,344 rows in each of the Qwen3.5 and Qwen4-Max prefill lists.

- All 736 TC01 prefill tests skipped on M890P passed on 810E. All 183 hardware-specific skips on 810E passed on M890P.
- The 12 additional M890P skips passed in a [separate 428-test TC02 run](supplemental/TC02-repair.csv) with both inverse and prefix repair enabled.
- The same eight combinations were inapplicable on both boards. Six require CTA parameters available only through the tunable API. Two require a QKV width available only through the packed API.

## OpenOPForge daily precision

| Board | GDN integration | GDN core vs FP32 | KDA integration | KDA core vs FP32 | Core variants |
|---|---:|---:|---:|---:|---:|
| [OAM-810E](OpenOPForge/OAM-810E/groups.csv) | 95/95 | 53/53 | 97/97 | 49/49 | 862/862 |
| [ZW-M890P](OpenOPForge/ZW-M890P/groups.csv) | 95/95 | 53/53 | 97/97 | 49/49 | 862/862 |

No GDN fallback was logged. On each board, SGLang used Triton for two KDA decode cases at T=1, H=HV=32 and B=122 or 3. Rows `05-011` and `05-032` count toward framework precision only. See [810E precision](OpenOPForge/OAM-810E/precision.csv) and [M890P precision](OpenOPForge/ZW-M890P/precision.csv). Each `checks.jsonl` uses the same row IDs as its companion CSV. The CSV identifies each input by its list line and SHA-256 digest.

## Additional M890P checks

- [60 GDN precision cases](supplemental/GDN-M890P/precision.csv) passed across Verify-4 and prefill through both PLA and SGLang.
- [Two graph replays with 16,384 requests](supplemental/replay.txt) checked all 65,536 outputs and checkpoint states per replay against FP32, including a reversed scratch mapping. Live state stayed unchanged.
- [96 Verify-4 comparisons](supplemental/verify4-latency-us.csv) matched upstream PLA `77ee175` byte for byte on outputs and checkpoint states. Timings are medians of the [paired samples in microseconds](supplemental/verify4-latency-us.jsonl).

## Build and verification

Both boards used the same [wheel](build/wheel.sha256) and [eight extensions](build/modules.sha256), built with Actlize `334d698` and HGCC 2.2.1-184ee6. These local runs used PyTorch 2.13.0, Triton 3.7.1, pytest 9.2.0 and OpenOPForge `194744e`. The GitHub workflow pins PyTorch 2.10.0 and pytest 8.3.5.

An initial 810E launcher invocation omitted a required argument before prefill execution. The corrected runs used four shards per prefill list. The M890P Qwen4-Max run used six shards after interruptions on shared hosts. The final shards reconstructed the original files byte for byte, with exactly one verdict per input row. Earlier attempts contributed no results.

The [PLA directory](PLA) preserves the four phase reports, JUnit files and summaries. Paths in JSON refer to the original test containers. Host logs, source archives and binaries are omitted. To validate the reports from a PLA checkout at the tested commit, point the official checker at the extracted results directory.

```bash
python3 .github/workflows/scripts/run_functional.py --summary-root "$RESULTS/PLA"
```

