# LAB 21 · Báo cáo (1 trang)

Nhóm: Huỳnh Văn Cường · Máy: Colab (train T4; CP4 serve CPU vì phiên không cấp GPU) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-HuynhVanCuong-2A202603866-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/file/d/11LblOUFzXzBWSRF9-F4Ef-PuWzWtNphS/view?usp=sharing · Công cụ AI đã dùng: Cursor

## 1 · Mask audit
Loss chỉ tính trên quyết định cuối (`<tool_call>…</tool_call><|im_end|>`, 37/1194 token). Tool result và phần context bị loại vì đó là lời môi trường; train lên chúng sẽ dạy model tự bịa observation.

## 2 · Train
Config: r=16, α=32, target all-linear, lr=2e-4, epochs=1 · rows: 1040 · thời gian: 12 phút.
Loss trên train giảm mạnh qua các step, nhưng chỉ cho biết model bắt chước token supervised; kết luận thắng/thua phải lấy từ pass^k trên dev (bước 3), không chọn adapter theo loss.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 13025 |
| adapted | zero | 0.97 | 3423 |
| regression: contract còn lại | base → adapted | 0.1833 → 0.25 | |

Kết luận: trên contract tool, adapted zero-shot thắng rõ base few-shot (0.97 vs 0.25; raw 0.9667) và dùng ít token hơn mỗi task giải được. Regression SQL không tụt — adapted còn nhỉnh hơn base (0.25 vs 0.1833), nên adapter không làm hỏng contract không được train.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Chạy `4_export.py --limit 10 --quants Q4_K_M` trên Colab CPU; template trong GGUF: yes; cùng task IDs. Round-trip giữ pass^k = 0.90 (f16 và Q4), format 1.0 — quantize Q4 (~397 MB) không làm tụt điểm trên slice này.

## 5 · Điều chúng tôi chưa chắc
CP3 đo 60 task/contract; CP4 re-eval chỉ 10 task (limit) trên CPU. Pass^k cao có thể nhạy phân bố LogiX và nhiệt độ 0.7; đổi seed/máy hoặc full 60 task sau quantize có thể lệch nhẹ.
