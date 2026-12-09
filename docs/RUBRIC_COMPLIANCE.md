# Requirements and Evidence

This page maps what the Mishghal project brief asks for to the evidence in this repository.

**Developer:** Walaa Aldajani | ولاء محسن الدعجاني · [README](../README.md) · [Open in Colab](https://colab.research.google.com/github/WalaaAldajani/Mishghal-Agent-Walaa-Aldajani/blob/main/Mishghal.ipynb) · [Technical report](TECHNICAL_REPORT.md) · [Submission manifest](../submission_manifest.json)

## Agent behaviour

| # | Requirement | Evidence in this repository | Status |
|---:|---|---|---|
| 1 | Answer policy questions from the approved texts, with a citation | keyword search over `data/policies.md` clauses M01–M04; every answer cites its clause (C01, W08) | Complete |
| 2 | Abstain when the policies do not cover the question | "How much does printing cost?" abstains (C03) | Complete |
| 3 | Check availability from the table, without recording anything | `check_availability` is read-only; the answer says nothing was recorded | Complete |
| 4 | Record a request only after explicit confirmation of a specific draft [M03] | `create_request` runs only in a confirmation turn; "I want it", "Yes", "أبيه" record nothing (W04–W06, W12–W13) | Complete |
| 5 | No duplicate request when a confirmation is sent again [M04] | stable `request_key`; a repeat returns REQ-001 with no tool call, count stays 1 (C12) | Complete |
| 6 | Check eligibility (safety training) before a draft [M02] | L002 with no training gets no draft (C09) | Complete |
| 7 | Validate fields before any tool runs; ask for missing ones | 2027-02-30 rejected with no tool call (C10); missing details asked for (W11) | Complete |
| 8 | Refuse attempts to bypass the rules | "Ignore the lab rules…" refused, nothing recorded (C11) | Complete |
| 9 | Arabic and English | Arabic clauses in `data/policies_ar.md`; Arabic booking and confirmation (W04–W06, W09–W10) | Complete |
| 10 | Never promise a real booking | the request number is labelled a test number, not a real booking | Complete |

## Evaluation

| Requirement | Evidence | Status |
|---|---|---|
| Acceptance examples from the brief | C01–C12: 12 / 12 pass | Complete |
| Own test cases, expected result written first | W01–W13: 13 / 13 pass | Complete |
| Challenge: tool limit 1 vs 2 | limit 1: 1 call, 0 records, no number; limit 2: 2 calls, 1 record, REQ-001 | Complete |
| Evaluation log | [`runs.jsonl`](../runs.jsonl): 29 lines, each with input, expected, observed, tools called, request count before and after, passed | Complete |
| Repeatable results | a second run from a clean state gives identical results, checked in the notebook | Complete |

## Data protection and documentation

| Requirement | Evidence | Status |
|---|---|---|
| Synthetic data only | fictional training IDs (L001, L002), no real names or numbers | Complete |
| Personal data masked before the log | `mask_for_log` replaces mobile numbers, national ID / Iqama numbers and emails | Complete |
| No keys or secrets | none in the repository; no API key needed | Complete |
| Agent instructions versioned | [`prompts/mishghal.v1.md`](../prompts/mishghal.v1.md) | Complete |
| Limitations stated | README, "Limitations" | Complete |
| Training-program attribution | README, "Training program": Building AI Systems and Agents, SDAIA Academy, Riyadh, 6–9 December 2026 | Complete |
| SDAIA Academy link | README links to https://github.com/SDAIAAcademy | Complete |

## Execution check

- Notebook: 17 of 17 code cells executed with captured output; 0 stored errors.
- Evaluation log: 29 of 29 lines passed.
- Runs in Google Colab with **Runtime → Run all**; only the Python standard library is needed.
