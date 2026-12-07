# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Bá Nguyên (2A202604100) · Máy: Colab T4 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LeBaNguyen-2A202604100-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1SeMnCnQoBT40JUgBGC-2sQH8dvTGgVS1 · Công cụ AI đã dùng: Antigravity (hỗ trợ gỡ lỗi OOM bước 3, hoàn thiện báo cáo)

## 1 · Mask audit
Phần được tính loss chỉ là quyết định `<tool_call>...</tool_call><|im_end|>` ở lượt cuối (37/1194 token). Toàn bộ system prompt, user prompt, các lượt gọi tool trước và đặc biệt là `<tool_response>` đều bị loại khỏi loss vì kết quả tool là phản hồi của thế giới bên ngoài, không phải thứ model cần học cách sinh ra.

## 2 · Train
Config: r=16, α=32, all-linear, lr=2e-4, 1 epoch · rows: 727 · thời gian: (bổ sung số phút train thực tế trên Colab) phút.
Loss giảm khi train chỉ cho thấy model khớp tốt hơn với token mục tiêu trên tập train, chứ chưa chứng minh được model gọi đúng chuỗi tool trên tập dev nên không dùng loss để kết luận hiệu quả.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10588 |
| adapted | zero | 0.95 | 3104 |
| regression: contract còn lại | base → adapted | 0.15 → 0.35 | |

Kết luận: Adapter sau khi train thắng vượt trội prompt mạnh nhất của base (`few-shot`) trên contract `tool` (`pass^3` tăng từ 0.35 lên 0.95, đồng thời giảm lượng token tiêu tốn mỗi task giải được từ 10588 xuống 3104). Trên contract không train là `sql`, hiệu năng không bị sụt giảm mà còn tăng từ 0.15 lên 0.35 (delta +0.20).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 0.95 |
| n21-Q8_0.gguf | 639.4 | 0.95 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Export sang `f16` và `Q8_0` giữ nguyên hoàn toàn `pass^3 = 0.95` (không mất điểm), trong khi lượng tử hóa mạnh hơn xuống `Q4_K_M` làm `pass^3` giảm còn 0.80. Chat template đã được lưu đúng trong file GGUF (`template_in_gguf: true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo trên Colab T4 bị giới hạn ở 20 task dev đầu tiên của mỗi contract (`--limit 20`, `--batch 2`) với `k = 3` và một seed train duy nhất, nên kết quả có thể dao động nhẹ nếu chạy trên toàn bộ tập dev hoặc với seed khác.
