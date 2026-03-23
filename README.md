# adk-harness-starter-v1
This is the repeatable ADK Agentic Harness starter kit v1. This will be duplicated to build new projects for ADK Agent Bundles

---

## Eval Runner (SK-6)

### Where eval cases live
`evals/eval_cases.json` — each case requires three fields:
```json
{ "id": "test_name", "input_prompt": "...", "expected_substring": "..." }
```
Grading is deterministic: **case-insensitive substring inclusion**. No LLM judge.

### How to run
```bash
# Run against default agent (product_agent_rico_1) with default cases
python scripts/run_evals.py

# Custom cases or agent
python scripts/run_evals.py --cases evals/eval_cases.json --agent product_agent_rico_1
```

The runner invokes the agent through the full ADK harness pipeline — `receipt_callback` fires on every case, so eval runs are tracked in `logs/receipts/` and show up in the usage report.

### Where results are written
`evals/reports/eval_YYYY-MM-DD_HHMMSS.txt` — one file per run, timestamped to the second.

---

## Usage Report

```bash
python scripts/usage_report.py              # today
python scripts/usage_report.py --date 2026-03-23
```
Reports saved to `reports/usage_reports/`.
