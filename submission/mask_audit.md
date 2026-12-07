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

Phần bị loại khỏi loss bao gồm toàn bộ system prompt, câu hỏi của người dùng, các kết quả `<tool_response>`, các lượt gọi tool trước đó và khối `<think></think>`, chỉ tính loss trên 37/1194 token của quyết định `<tool_call>` ở lượt cuối. Kết quả tool (`<tool_response>`) không được tính loss vì đây là dữ liệu do môi trường/hệ thống trả về, không phải hành động hay câu trả lời do model tạo ra. Nếu dùng mode `"everything"` (tính loss trên cả 1194/1194 token), model sẽ học thuộc cả prompt và output của tool, gây lãng phí capacity của LoRA và dễ làm giảm chất lượng sinh quyết định lúc inference. Ngoài ra, việc tách mỗi quyết định thành một mẫu riêng đảm bảo prompt lúc inference đúng là prefix của văn bản lúc train.
