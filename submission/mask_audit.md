# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở chế độ `decision`, loss chỉ được tính trên đúng 37 / 1.194 token (3,1%), tương ứng duy nhất với quyết định cuối `<tool_call>…</tool_call><|im_end|>`; toàn bộ phần ngữ cảnh gồm system prompt (5 luật + schema 6 tool), câu hỏi của người dùng, các lượt gọi tool trước đó, toàn bộ kết quả `<tool_response>` và phần mở đầu `<|im_start|>assistant\n<think>\n\n</think>\n\n` đều bị gán nhãn `-100` (loại khỏi loss). Kết quả tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là phản hồi (observation) từ thế giới thật (database SQLite) chứ không phải hành động của model; nếu tính loss lên đó, model sẽ bị dạy cách tự bịa ra dữ liệu trả về của tool thay vì gọi tool và đọc kết quả thật. Khi thử `--mode everything`, cả 1.194 / 1.194 token (100%) đều mang loss (`tool results supervised = True`), khiến gần 97% tín hiệu cập nhật bị lãng phí vào việc học thuộc prompt cố định và làm lệch mục tiêu sang tự sinh `<tool_response>` giả. Ngoài ra, với template của Qwen3, khối rỗng `<think>\n\n</think>\n\n` chỉ xuất hiện ở lượt assistant cuối cùng nên nếu render cả trajectory một lần (chế độ `all-assistant`, 106 token), chỉ có 1/4 lượt khớp prefix lúc inference; tách thành mỗi quyết định một dòng ở chế độ `decision` đảm bảo `prompt_alignment_ok = True` cho mọi quyết định được học.
