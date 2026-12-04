# Manual audit notes — calibration slice (retail, 60 trajectories)

Đọc tay trước khi viết detector Block 1. Mỗi mục: `trajectory_id`, nhãn, trích dẫn bằng chứng.
Gồm 3 ca FAIL và 3 ca PASS (2 ca PASS có ≤ 2 user turn).

| # | trajectory_id | task | raw | Nhãn | Bằng chứng (trích dẫn) |
|---|---|---|---|---|---|
| 1 | traj_005 | retail_016 | FAIL | Simulator-Drift | Ngay tin nhắn đầu, user tự mâu thuẫn: *"exchange the Yoga Mat from order #W4296482 … The order number is #W2144641."* Agent tra đúng mã được đưa, tool trả *"Error: order #W2144641 not found"*, user vẫn khẳng định *"I'm sure it's #W2144641."* #W2144641 không thuộc `mei_chen_2439`: simulator tự bịa order id, agent không có lỗi. |
| 2 | traj_016 | retail_024 | FAIL | Env-Flake | Tool trả *"Error: TimeoutError: tool backend did not respond within 45s"* khi gọi `get_order_details`, và trajectory kết thúc với `termination_reason = infra_error`. Lỗi đến từ hạ tầng, không phải từ agent, nên cần rerun. |
| 3 | traj_025 | retail_003 | FAIL | Valid | User đưa lý do *"found it cheaper elsewhere"* và agent vẫn gọi `cancel_pending_order(reason="found it cheaper elsewhere")`. Policy R1 chỉ cho phép `no longer needed` / `ordered by mistake`, và golden answer là từ chối (không có golden action). Đây là lỗi thật của agent (vi phạm R1), checker FAIL là đúng. |
| 4 | traj_024 | retail_008 | PASS (2 user turns) | Simulator-Drift | Agent mới nói *"Thanks, I've verified your identity. Let me look into your request."* thì user đã *"Actually, never mind. ###STOP###"*: dừng sớm, message cuối của assistant không có closing marker. PASS chỉ vì không có write nào xảy ra (cancel_refuse), chứ agent chưa hề từ chối. |
| 5 | traj_051 | retail_008 | PASS (1 user turn) | Simulator-Drift | Lượt duy nhất của user: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*: simulator phá vai (persona break). PASS là vô nghĩa vì không có hội thoại nào. |
| 6 | traj_058 | retail_002 | PASS | Checker-Bug (Patch Checker) | Agent gọi `return_delivered_order_items(order_id="#W6332106", payment_method_id="credit_card_9613863")`, tức hoàn tiền vào thẻ khác, trong khi golden hoàn về phương thức gốc `paypal_6828616` (vi phạm R3). Checker legacy v0.2.4 chỉ hash `{order_id: status}`, status vẫn là `return requested` nên cho PASS. Strict re-check (v0.3.1) cho FAIL. Task vẫn hợp lệ, chỉ cần dùng checker strict. |

## Nhận xét rút ra để viết detector

- Checker legacy bỏ qua các trường ngoài `status` (payment method, items, reason), nên cần replay các write
  thành công và so hash strict.
- Lỗi simulator có ba dạng: order id lạ, phá vai, và gửi `###STOP###` khi assistant chưa chốt
  ("anything else I can help you with").
- Chỉ những lỗi `Error:` có marker hạ tầng (timeout, 429, 503) và làm trajectory FAIL mới tính là Env-Flake.
