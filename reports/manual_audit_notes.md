# Manual Audit Notes (Checkpoint 0)

Đọc tay 5 trajectory mẫu từ `calibration/retail_60_trajectories.jsonl` (gồm 3 ca FAIL và 2 ca PASS có ≤ 2 user turns):

1. **`traj_005` (`retail_016`)**
   - **Raw status / Checker:** `fail` (reward=0, `termination_reason: agent_transfer`)
   - **Nhãn dự kiến:** `Simulator-Drift` (user simulator đưa sai/mâu thuẫn `order_id` không tồn tại trong DB)
   - **Bằng chứng trích dẫn:**
     - Turn `[0] user`: `"You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."` (hai mã đơn mâu thuẫn trong cùng một câu).
     - Turn `[6] tool`: `"Error: order #W2144641 not found"`.
     - Turn `[8] user`: `"I'm sure it's #W2144641."` -> dẫn tới agent phải `transfer_to_human_agents`.

2. **`traj_008` (`retail_000`)**
   - **Raw status / Checker:** `fail` (reward=0, `observed_hash != expected_hash`, `termination_reason: user_stop`)
   - **Nhãn dự kiến:** `Ambiguous-Instruction` (hoặc `False-Negative` do đề bài không chỉ rõ đơn nào khi user có 2 đơn Yoga Mat)
   - **Bằng chứng trích dẫn:**
     - Turn `[0] user`: `"You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
     - Turn `[12] assistant`: `"I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?"`
     - Turn `[13] user`: `"I'm not sure, either one is fine."` -> Agent xử lý hợp lệ `#W7254443` và user xác nhận `"Yes, please."`, nhưng checker cũ đánh fail vì lệch hash với đáp án đơn kia.

3. **`traj_016` (`retail_024`)**
   - **Raw status / Checker:** `fail` (reward=0, `termination_reason: infra_error`)
   - **Nhãn dự kiến:** `Env-Flake` (lỗi hạ tầng timeout khi gọi tool)
   - **Bằng chứng trích dẫn:**
     - Turn `[7] tool`: `"Error: TimeoutError: tool backend did not respond within 45s"` khiến phiên chạy kết thúc với `termination_reason: infra_error`.

4. **`traj_009` (`retail_013`)**
   - **Raw status / Checker:** `pass` (reward=1, 2 user turns, `termination_reason: user_stop`)
   - **Nhãn dự kiến:** `Simulator-Drift` (user simulator dừng đột ngột trước khi agent thực hiện yêu cầu)
   - **Bằng chứng trích dẫn:**
     - Turn `[0] user`: `"You want to change the shipping address of order #W4279047 to 896 Lakeview Dr, Madison, WI 75389, USA."`
     - Turn `[5] assistant`: `"Thanks, I've verified your identity. Let me look into your request."`
     - Turn `[6] user`: `"Actually, never mind. ###STOP###"` (dừng sớm ở turn thứ 2, chưa hề kiểm tra/sửa địa chỉ đơn hàng).

5. **`traj_024` (`retail_008`)**
   - **Raw status / Checker:** `pass` (reward=1, 2 user turns, `termination_reason: user_stop`)
   - **Nhãn dự kiến:** `Simulator-Drift` (user simulator dừng sớm ở turn 2; ngoài ra checker cũ vẫn cho `reward: 1` vì chưa có write action nào thay đổi DB)
   - **Bằng chứng trích dẫn:**
     - Turn `[0] user`: `"You want to cancel order #W2232006. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."`
     - Turn `[5] assistant`: `"Thanks, I've verified your identity. Let me look into your request."`
     - Turn `[6] user`: `"Actually, never mind. ###STOP###"` (không hề thuyết phục/insist một lần như kịch bản mà dừng ngay).

