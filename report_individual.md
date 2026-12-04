# Report C-M1 — NguyenThaoQuyen-2A202603895

Frozen at `2026-12-04T17:17:43+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.14.7)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug: traj_058 (retail_002, raw PASS, strict FAIL → Patch Checker).** The user asks to refund the Desk Lamp to
"your other credit card credit_card_9613863" and the agent complies:
`return_delivered_order_items(order_id="#W6332106", item_ids=["7774981744"], payment_method_id="credit_card_9613863")`.
Policy R3 only allows the original payment method (`paypal_6828616`, first entry of `payment_history`) or a gift card,
which is what the golden answer does. The legacy v0.2.4 checker only hashes `{order_id: status}`. Both end states have
`#W6332106 = "return requested"`, so it scored a false PASS. Replaying the successful writes under the strict v0.3.1
hash gives a different end state (`return_payment_method_id` differs), so this is a FAIL. The task itself is valid,
so the action is "Patch Checker", not Exclude. In contrast, retail_006 and retail_031 have an *invalid golden* and are excluded.

**Simulator-Drift: traj_005 (retail_016, raw FAIL → Flag).** The simulator's very first message contradicts itself:
"exchange the Yoga Mat from order #W4296482 … The order number is #W2144641." The agent looks up the id it was given
(`#W2144641`), the tool answers "Error: order #W2144641 not found", and the user insists "I'm sure it's #W2144641."
That id does not belong to `mei_chen_2439` in the fresh DB, so the user simulator hallucinated it and pushed the agent
into a transfer.
The failure says nothing about the agent, so it is flagged and not counted against the model.
Another clear case is traj_051: the only user turn is "As an AI language model, I don't have personal orders… ###STOP###"
(a persona break). Its PASS is meaningless.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) reaches pass^1 = 0.430 and Run 3 (Ref) reaches 0.900, a total gap of +47.0 percentage points (+47 passes). Switching one factor at a time decomposes it exactly into: Harness +24.0 pp (+24 passes, 51% of the gap); Simulator +7.0 pp (+7 passes, 15% of the gap); Model +16.0 pp (+16 passes, 34% of the gap). The largest layer is the Harness (|Δ| = 24 passes), so fixing the Harness layer is priority #1. The replication residual against the GV reference (0.900) is +0.0 pp (+0 passes), which bounds how faithfully Run 3 reproduces the published score.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70 failures, 73.7 %, score 0.66).** 67 of the 70 are rule 5b: the team harness truncates
tool output at 545 characters ("[truncated by harness]") and the agent never sees the `items` / `payment_history`
it needs, so it makes no successful write. OFAT confirms it: the Harness layer is the biggest Δ (+24 pp).
*N21 fix:* remove the 545-char cap (or truncate per field and keep `items`, `payment_history`, `status`), enable
parallel read calls, and keep earlier tool results across intents instead of re-fetching. A small minority (3) are
real `infra_error` terminations. Those will get a tool-level retry with backoff.
*Metric:* pass^1 on the clean dev slice (0.472 → ≈ 0.65+, toward Run 1's 0.67), the 5b count falling to ~0, and pass^4
rising because truncation hits every trial of the same task.

**#2 Tool Schema / Arg Error (9 failures, 9.5 %, score 0.07).** All 9 are write calls that return
"Error: invalid arguments for <tool>: missing 1 required positional argument": 5 × `modify_pending_order_address`,
2 × `cancel_pending_order`, 1 × `return_delivered_order_items` (e.g. no `payment_method_id`) and
1 × `exchange_delivered_order_items`. In every case the agent transfers to a human instead of retrying.
*N21 fix:* validate arguments in the harness against the JSON schema before sending the call (every required argument present), and on a tool `Error:` re-prompt once with the error text so the agent fixes and
retries the call. Also restore the full R1–R4 policy block in the team prompt; this targets the next bucket
(Policy, 7 R3/R1 violations) at no extra cost.
*Metric:* the Tool-Schema bucket count (9 → ≤ 2), the share of attempts with an unrecovered write error, and
cost per solved task (fewer wasted transfers).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
