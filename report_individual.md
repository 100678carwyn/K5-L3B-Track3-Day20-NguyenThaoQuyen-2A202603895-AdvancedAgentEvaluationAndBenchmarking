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

**Checker-Bug: traj_058 (retail_002, raw PASS, strict FAIL → Patch Checker).** Khách yêu cầu hoàn tiền chiếc đèn bàn
vào "your other credit card credit_card_9613863" và agent làm theo:
`return_delivered_order_items(order_id="#W6332106", item_ids=["7774981744"], payment_method_id="credit_card_9613863")`.
Policy R3 chỉ cho hoàn tiền về phương thức thanh toán gốc (`paypal_6828616`, phần tử đầu tiên của `payment_history`)
hoặc gift card của khách, và golden answer làm đúng như vậy. Checker legacy v0.2.4 chỉ hash `{order_id: status}`. Cả
hai trạng thái cuối đều có `#W6332106 = "return requested"` nên checker cũ cho PASS sai. Khi replay các lệnh ghi thành
công và hash theo checker strict v0.3.1 thì trạng thái cuối khác golden (`return_payment_method_id` khác nhau), nên
kết quả đúng là FAIL. Bản thân task vẫn hợp lệ, nên action là "Patch Checker" chứ không Exclude. Ngược lại,
retail_006 và retail_031 có *golden answer sai* nên bị loại.

**Simulator-Drift: traj_005 (retail_016, raw FAIL → Flag).** Ngay tin nhắn đầu tiên, simulator đã tự mâu thuẫn:
"exchange the Yoga Mat from order #W4296482 … The order number is #W2144641." Agent tra đúng mã được đưa
(`#W2144641`), tool trả "Error: order #W2144641 not found", và khách vẫn khẳng định "I'm sure it's #W2144641." Trong DB
gốc, mã này không thuộc `mei_chen_2439`. Vậy simulator đã bịa ra mã đơn và đẩy agent đến chỗ phải chuyển cho người
thật. Ca FAIL này không nói lên gì về năng lực của agent, nên được Flag và không tính vào lỗi của model.
Một ca rõ ràng khác là traj_051: lượt duy nhất của khách là "As an AI language model, I don't have personal orders…
###STOP###" (simulator phá vai). Ca PASS này không có ý nghĩa gì.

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

Trên cùng 100 cặp (task, trial), Run 0 (Local) đạt pass^1 = 0.430 còn Run 3 (Ref) đạt 0.900, tức khoảng cách tổng là +47.0 điểm phần trăm (+47 lượt pass). Đổi lần lượt từng yếu tố một thì khoảng cách này tách ra chính xác thành: Harness +24.0 điểm % (+24 lượt pass, chiếm 51% khoảng cách); Simulator +7.0 điểm % (+7 lượt pass, chiếm 15% khoảng cách); Model +16.0 điểm % (+16 lượt pass, chiếm 34% khoảng cách). Tầng có ảnh hưởng lớn nhất là Harness (|Δ| = 24 lượt pass), vì vậy sửa tầng Harness là priority #1. Phần dư tái lập so với điểm tham chiếu của GV (0.900) bằng 0, tức Run 3 tái lập khớp hoàn toàn điểm của GV.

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

**#1 Harness / Infra Error (70 lỗi, 73.7 %, điểm ưu tiên 0.66).** 67 trong 70 lỗi thuộc rule 5b: harness của team cắt
tool output ở 545 ký tự ("[truncated by harness]"), nên agent không bao giờ thấy các trường `items`, `payment_history`
hay `status` cần thiết và không thực hiện được lệnh ghi nào. Ví dụ ở retail_001, phần bị cắt mất chính là
`"status": "delivered"` của đơn đúng (#W2825314). Kết quả OFAT cũng xác nhận điều này: tầng Harness có Δ lớn nhất (+24 điểm %).
*Cách sửa trong N21:* bỏ giới hạn 545 ký tự (hoặc cắt theo từng trường nhưng giữ lại `items`, `payment_history`,
`status`). Đây là thay đổi duy nhất nhắm vào lỗi 5b. Số ít còn lại (3 lỗi) là `infra_error` thật, sẽ được thêm retry ở
tầng tool kèm backoff.
*Chỉ số kỳ vọng thay đổi:* baseline đang chạy harness team / simulator ref / model team. Sửa harness thì cấu hình thành
harness ref / simulator ref / model team, đúng cấu hình của Run 2 (pass^1 = 0.74). Vì vậy mình kỳ vọng pass^1 trên tập
dev sạch tăng từ 0.472 lên gần 0.74. Mốc này chỉ để tham khảo vì Run 2 chạy trên 50 task với n = 2, còn baseline chạy trên
45 task với n = 4. Số lỗi 5b cũng sẽ giảm về gần 0. pass^4 sẽ tăng mạnh vì lỗi cắt output lặp lại ở hầu hết các trial của
cùng một task: 16/17 task dính 5b bị cắt ở cả 4 trial (riêng retail_001 trial 3 là lỗi 5a).
*Tác động lên cost/latency (không sửa lỗi 5b):* hai cờ `parallel_reads` và `refetch_per_intent` trong
`agent_harness/profiles.py` chỉ giúp gọi tool đọc song song và không tra lại đơn hàng giữa các intent. Chúng làm giảm
số lượt gọi model, token và độ trễ, chứ không làm agent thấy thêm dữ liệu.

**#2 Tool Schema / Arg Error (9 lỗi, 9.5 %, điểm ưu tiên 0.07).** Cả 9 lỗi đều là lệnh ghi trả về
"Error: invalid arguments for <tool>: missing 1 required positional argument": 5 lần `modify_pending_order_address`,
2 lần `cancel_pending_order`, 1 lần `return_delivered_order_items` (ví dụ thiếu `payment_method_id`) và
1 lần `exchange_delivered_order_items`. Lần nào agent cũng chuyển cho người thật thay vì thử gọi lại.
*Cách sửa trong N21:* kiểm tra tham số trong harness theo JSON schema trước khi gửi lệnh (đủ mọi tham số bắt buộc), và
khi tool trả `Error:` thì nhắc agent một lần kèm nội dung lỗi để agent sửa và gọi lại.
*Liên quan nhóm Policy (hạng 3, 7 lỗi):* prompt của team đã có luật R1 (lý do huỷ đơn) nhưng vẫn có 1 lỗi vi phạm R1
(retail_008 trial 3). Thứ prompt thực sự thiếu là R3 (chỉ hoàn tiền về phương thức gốc hoặc gift card), mà R3 chiếm
6/7 lỗi Policy (retail_024 và retail_036). Vì vậy sẽ bổ sung R3 vào prompt. Cái giá phải trả là prompt dài hơn, nên
input token tăng ở mọi lượt gọi model, và vì harness team đang tắt `prompt_caching` nên chi phí mỗi attempt sẽ tăng
nhẹ. Nếu bật `prompt_caching` thì phần chi phí tăng thêm này giảm đáng kể.
*Chỉ số kỳ vọng thay đổi:* số lỗi nhóm Tool Schema (9 → ≤ 2), tỷ lệ attempt có lệnh ghi lỗi mà không phục hồi được, và
chi phí trên mỗi task giải được (bớt các lần chuyển người thật lãng phí).

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
