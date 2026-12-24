# Technical notes (archived from the portfolio README)

This document preserves the previous README content for implementation details and reproducibility. For the project in plain English, see [the one-page README](../README.md).

---

# Agent Regression Pilot

### A release gate for AI agents — because a better model is not necessarily a better workflow.

When you change an agent's model, prompt, or tools, what happens to the business outcomes it is supposed to preserve? Agent Regression Pilot offers a small, inspectable answer: run the same workflow pack against a **baseline** and a **candidate**, classify the outputs, and fail the release gate when a previously passing case regresses.

**What it is**

A Python command-line evaluation runner built to make agent changes reviewable rather than relying on demo impressions.

- **Compare configurations:** identify baseline and candidate by model/instruction identifiers.
- **Deterministic checks:** exact JSON and selected-field expectations.
- **Handle ambiguity explicitly:** subjective or mixed outcomes remain `UNCERTAIN`, not silently labeled success.
- **Repeat runs:** default example uses three executions per case.
- **Produce review artifacts:** JSONL execution log, structured JSON, and Markdown summary.
- **Block regression in CI:** opt-in nonzero exit when baseline-passing cases fail on the candidate.

## Try the runner

```bash
python runner.py --pack pack.json --out out --fail-on-regression
```

**Decision rule:** 3/3 passes = PASS; 0/3 = FAIL; any mixed set = UNCERTAIN. Human-judged expectations are always marked UNCERTAIN for review. A baseline PASS followed by a candidate FAIL triggers a regression.

## Evaluation pack

```json
{
  "workflow": "name",
  "runs": 3,
  "timeout_s": 60,
  "configs": [
    {"id": "baseline", "name": "Baseline", "identifier": "model+instruction-hash", "cmd": ["..."]},
    {"id": "candidate", "name": "Candidate", "identifier": "new-model+instruction-hash", "cmd": ["..."]}
  ],
  "cases": [
    {"id": "C01", "input": {}, "expect": {"type": "exact", "json": {}}}
  ]
}
```

Expectation kinds: `exact` (whole JSON), `fields` (named fields), `human` (review required).

## Outputs and CI

The runner writes `out/results.jsonl`, `out/report.json`, and `out/report.md`. An example CI workflow is available at [ci/agent-regression.yml](ci/agent-regression.yml).

## What this proves — and what it doesn't

This repository demonstrates a functioning **evaluation pattern and implementation** for repeatable comparisons. The supplied `pack.example.json` and `agents/*.py` are **illustrative**, not a validated production customer workflow. There is no claim of production coverage, external adoption, or improved business KPIs without independent evidence.

**Why it matters:** trusted automation requires a repeatable decision about whether to ship a change, not just a good-looking AI response.
