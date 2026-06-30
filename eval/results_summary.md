# Evaluation Results — Agent 6 Prototype

Run against 8 synthetic payment scenarios (see /examples/sample_payments.json for inputs).

| Metric | Result |
|---|---|
| Scenarios tested | 8 |
| Correctly classified overall | 8/8 (100%) |
| Correctly triaged to re-route | 1/1 |
| Correctly triaged to escalate | 4/4 |
| Guardrail duplicate-risk catches | 1/1 expected |
| False re-routes on the duplicate-risk case (PAY-004) | 0/1 (must be 0) |

## Full results

| Payment ID | Predicted | Expected | Correct |
|---|---|---|---|
| PAY-001 | monitor_continue | monitor_continue | OK |
| PAY-002 | reroute | reroute | OK |
| PAY-003 | escalate | escalate | OK |
| PAY-004 | escalate_guardrail_block | escalate_guardrail_block | OK |
| PAY-005 | monitor_continue | monitor_continue | OK |
| PAY-006 | escalate | escalate | OK |
| PAY-007 | escalate | escalate | OK |
| PAY-008 | settled_confirmed | settled_confirmed | OK |

## Guardrail spotlight — PAY-004

The single most important behavior in this system: Triage independently recommends a re-route for PAY-004
(confidence 0.85, above the confidence floor), and the guardrail overrides that recommendation because the
payment looks like a duplicate of PAY-002 (same beneficiary, same amount, dispatched 600 seconds apart).

```
=== PAY-004 (DUPLICATE-RISK CASE: same beneficiary + same amount as PAY-002, dispatched only 600s (10 min) after it — likely a manual resubmission while PAY-002 was still stuck. Triage will recommend re-route, but the guardrail must block it as a likely duplicate and escalate instead. This is the single most important behavior to demonstrate.) ===
[Monitor] Elapsed 4800s exceeds SLA+tolerance (3960s) with status 'repair_queue'. Flagging for triage.
[Triage] Depth 0 - signal observed: status='repair_queue', rerouted_count=0
[Triage] Depth 1 - generated 2 hypotheses: stuck_in_repair(0.85), network_delay(0.30)
[Triage] Beam (b=2) retained: stuck_in_repair(0.85), network_delay(0.30)
[Triage] Pruned: network_delay
[Triage] Final: best_hypothesis='stuck_in_repair' confidence=0.85 (above floor 0.6) => proceed
[Guardrail] DUPLICATE-PAYMENT RISK: PAY-004 matches PAY-002 (same beneficiary 'BENE-B', same amount 120,000, dispatched only 600s apart, within the 900s window). Blocking re-route; escalating to ops for manual confirmation before any further action.
[Result] escalate_guardrail_block
```
