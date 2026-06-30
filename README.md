# Agent 6 — Payment Observability Agent

**Part of:** Corporate Agentic Treasury Platform — CMU Agentic AI Program (Executive Education) Capstone
**This repository covers:** Agent 6 only (Payment Observability), built and submitted individually.
**Status:** Minimum viable prototype demonstrating the architecture designed across Checkpoints 1.1–6.1.

---

## The problem

Once a payment is dispatched, treasury and payments operations teams have limited real-time visibility into
where it sits in the settlement chain. A SWIFT payment may pass through multiple correspondent banks, any of
which can hold, repair, or reject it. Without continuous monitoring, the first signal of a problem is often a
supplier calling to report non-receipt — by which point the payment may have been sitting in a repair queue
for hours.

**Intended users:** payments operations teams and treasury managers responsible for settlement certainty.

Agent 6 closes the loop between payment dispatch and confirmed settlement, and is the trigger for autonomous
re-routing when a payment gets stuck — without waiting for a human approval cycle on every exception, while
staying within strict, deterministic guardrails.

## What this agent does — and doesn't do

| In scope | Out of scope (external endpoints, owned elsewhere) |
|---|---|
| Watching dispatched payments against expected settlement timelines | Selecting *which* rail a payment should route to (Agent 5's job) |
| Diagnosing the likely cause of a stuck/rejected payment | Executing the actual re-route (Agent 5's job) |
| Deciding whether to signal a re-route or escalate to a human | Initial payment qualification / sanctions screening (Agent 4's job) |
| Blocking actions that risk a duplicate payment | Final human approval authority (Ops team) |

Agent 6 is the **sensing and diagnosis layer**, not the actuator. It signals *why* something is wrong; a
separate agent (or a human) decides and acts on the remedy. This separation is intentional — see
`/eval/results_summary.md` for the guardrail case that demonstrates why this boundary matters.

## Architecture

```
   Dispatched payment
          │
          ▼
   ┌─────────────┐
   │   MONITOR   │  ReAct loop: observe status signal → reason against SLA timeline → flag or continue
   └──────┬──────┘
          │ (breach detected)
          ▼
   ┌─────────────┐
   │   TRIAGE    │  Tree-of-Thought: generate cause hypotheses → beam search (b=2) → confidence floor
   └──────┬──────┘
          │
   ┌──────┴───────────────────┐
   │                           │
 confident,                 below confidence
 fixable by reroute         floor, or hard rejection
   │                           │
   ▼                           ▼
┌─────────────┐         ┌─────────────┐
│  GUARDRAIL  │         │  ESCALATE   │  → Human Ops (with runbook-enriched summary)
└──────┬──────┘         └─────────────┘
       │
  ┌────┴─────┐
allowed     blocked (duplicate-risk / reroute-ceiling)
  │              │
  ▼              ▼
REROUTE      ESCALATE
signal to    (guardrail block)
Routing Agent
```

This mirrors the checkpoint progression across the program:

| Checkpoint | Concept | Where it lives in this system |
|---|---|---|
| 1.1 | ReAct reasoning loop | The Monitor node — observe → reason → act |
| 2.1 | Tool calling & memory | `PaymentRecord` live status object; `recent_log` as short-term session memory |
| 3.1 | Retrieval design | Deliberately **no** semantic RAG in the core loop; one bounded optional case — a static runbook lookup that enriches escalation summaries |
| 4.1 | Tree-of-Thought reasoning | The Triage node — beam search (b=2, depth-limited) over cause hypotheses, gated by a confidence floor |
| 5.1 | Multi-node decomposition | Monitor / Triage / Guardrail / Escalation expressed as distinct functions with conditional routing (LangGraph node design in the full architecture) |
| 6.1 | Guardrails | The Guardrail node — blocks duplicate-payment risk and re-route-attempt loops before any signal leaves the agent |

## What's real vs. stubbed in this prototype

- **Real:** all decision logic — Monitor, Triage, Guardrail, Escalation — runs against synthetic data and was
  independently verified to produce correct outcomes on all 8 test scenarios.
- **Stubbed by design:** the Intelligent Routing agent and the human Ops team are external endpoints owned by
  teammates / humans, not part of Agent 6's scope. They appear here only as logging stub functions.
- **Simplified for this prototype:** Triage and escalation-summary generation use deterministic rules rather
  than live LLM calls; a production build would route the ambiguous, language-heavy parts of these decisions
  through an LLM (e.g. via OpenRouter), with the same decision structure (beam search, confidence floor,
  guardrail gate) underneath. See the notebook's closing section for the full limitations list.

## Repository contents

```
notebook/agent6_prototype.ipynb   Full prototype: all logic, 8 synthetic scenarios, executed with outputs
eval/results.csv                  Machine-readable eval results (predicted vs. expected per scenario)
eval/results_summary.md           Human-readable eval summary + the guardrail spotlight trace
examples/sample_payments.json     The 8 synthetic input payment records
examples/sample_outputs.json      Full decision trace per payment (Monitor/Triage/Guardrail/Escalation logs)
```

## How to run

**Option A — Google Colab (recommended, no setup):**
1. Upload `notebook/agent6_prototype.ipynb` to [Google Colab](https://colab.research.google.com)
2. Run all cells (Runtime → Run all) — no API keys or external services required, everything runs locally
   within the notebook on synthetic data

**Option B — Local Jupyter:**
```bash
pip install nbformat pandas jupyter
jupyter notebook notebook/agent6_prototype.ipynb
```
Then Run All.

The notebook is self-contained — no credentials, external APIs, or live data sources are required to
reproduce the results in `/eval`.

## Evaluation summary

8/8 synthetic scenarios correctly classified, including the guardrail correctly blocking a duplicate-payment
re-route that the Triage step had independently approved. Full results in `/eval/results_summary.md`.

## Limitations & next steps

See the closing section of the notebook for the full list. Headline items: no live data feeds (SWIFT GPI
tracker, scheme APIs, correspondent notifications are simulated as a single status field), no live LLM calls
in Triage/Escalation, no full LangGraph runtime (node logic is expressed as conditional branches in one
function rather than an independently schedulable graph), and an 8-scenario test set sized to exercise each
decision branch rather than provide a statistically robust benchmark.

---

*Capstone project for the CMU Agentic AI Program, School of Computer Science Executive Education. All payment
data in this repository is synthetic; no proprietary, confidential, or real institutional data is included.*
