# LAB 21 · Báo cáo (1 trang)

Nhóm: Cá nhân — Le Minh Phung (2A202603693) · Máy: GPU NVIDIA GeForce RTX 3050 Ti Laptop (4 GB VRAM, bf16) + CPU Windows (llama-server b12977) · Adapter: live do cá nhân train (`adapters/n21-lora`)
Đường: LogiX (mặc định, contract A = tool-call, regression = contract B text-to-SQL) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-LeMinhPhung-2A202603693-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1JsuY47Yic_fFmeCooVrGxdTTCVDQDe9k (`n21-lora-adapter.zip`, `n21-Q4_K_M.gguf`, `n21-Q8_0.gguf`) · Công cụ AI đã dùng: Antigravity (Gemini) để hỗ trợ chạy lệnh, xử lý lỗi môi trường/VRAM và biên tập báo cáo; toàn bộ số liệu được chạy live và trích trực tiếp từ `results/`.

## 1 · Mask audit
Trên dòng mẫu `A-0002` (quyết định 3/4), chế độ `decision` chỉ tính loss trên đúng **37 / 1.194 token (3,1%)** — duy nhất khối quyết định cuối `<tool_call>…</tool_call><|im_end|>`. Toàn bộ system prompt (5 luật + schema 6 tool), yêu cầu người dùng, các lượt assistant trước đó, mọi kết quả `<tool_response>` và phần mở đầu `<think>\n\n</think>\n\n` đều bị gán `-100` (`tool results supervised = False`, `prompt_alignment_ok = True`). Tool result bị loại tuyệt đối khỏi loss vì đó là phản hồi (observation) từ môi trường SQLite chứ không phải hành động của model; tính loss lên chúng (như mode `everything`: 1.194/1.194 token) sẽ dạy model tự bịa kết quả tool. Ngoài ra, tách mỗi quyết định thành một dòng là bắt buộc vì Qwen3 chỉ chèn `<think>\n\n</think>\n\n` ở lượt assistant cuối (`position_check` toàn trajectory chỉ khớp prefix `1/4` lượt).

## 2 · Train
- Dữ liệu & tách held-out: pool N19 gồm `1.058` trajectory → lọc checker PASS còn `782` → khử trùng còn `727` → tách thành **`1.040` dòng** cho contract A (`1.118.648` token, `34.400` token supervised = `3,08%`). Tập `tasks.jsonl` chia theo `task_id` (`360 train / 60 dev` mỗi contract; `assert_no_leak` xác nhận 0 task dev lọt vào train).
- Config: LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear` (`10.092.544 / 606.142.464` tham số train = `1,67%`), `lr=2e-4` (cosine, `warmup=10`), `epochs=1.0`, `effective_batch=8` (`batch_size=1`, `grad_accum=8`, `seed=21`, `bf16`) · rows: `1.040` (`130` bước) · thời gian: `51,5` phút (smoke run `32` dòng chạy trước hết `1,6` phút).
- Loss giảm đều từ `0.6801` (step 5) xuống `0.0039` (step 130, trung bình `0.0633`). Loss chỉ đo khả năng khớp token phân phối train, chưa chứng minh model gọi đúng chuỗi tool theo 5 luật và tạo đúng trạng thái cuối trên database ở tập dev — nên không dùng loss để kết luận mà phải đánh giá end-to-end ở Bước 3.

## 3 · Base vs adapted trên cùng dev task IDs (60 task / contract, k = 3, temperature = 0.7, toàn bộ chạy `live`)

| Run | contract | prompt | pass^1 | pass^k | format | prompt tok/call | tokens / solved | label |
|---|---|---|---|---|---|---|---|---|
| base (zero) | tool | zero | 0.11 (0.1056) | 0.07 (0.0667) | 1.00 | 947 | 16436 | live |
| base (prompt tốt nhất) | tool | few (4 ví dụ) | 0.30 (0.3000) | 0.27 (0.2667) | 1.00 | 1917 | 13117 | live |
| **adapted** | tool | zero | **0.99 (0.9889)** | **0.98 (0.9833)** | **1.00** | **1056** | **3434** | **live** |
| regression: contract B (SQL) | sql | base·few → adapted·few | 0.29 → 0.42 | **0.10 → 0.40** (`+0.30`) | 0.71 → 1.00 | 471 → 471 | 1743 → 1211 | live |

Kết luận: LoRA SFT trên `Qwen3-0.6B` **thắng áp đảo** baseline prompt mạnh nhất (`base-tool-few`) trên contract A: `pass^k` tăng từ **`0.27` (`0.2667`) lên `0.98` (`0.9833`)** (59/60 task PASS cả 3/3 lượt, chỉ hỏng 2/180 lượt lỗi `số ticket = 0, cần 1`), đồng thời giảm `tokens / solved` từ `13.117` xuống `3.434` (tiết kiệm ~74% token mỗi task giải được nhờ bỏ 4 ví dụ khỏi prompt và ít hỏng). Trên contract B (text-to-SQL, không train), adapter **không gây suy giảm ngược (regression)** mà còn cải thiện từ `pass^k = 0.10` lên `0.40` (`delta = +0.30`), chủ yếu vì kỷ luật dừng đúng format từ SFT đã xoá sạch `53/180` lỗi sai format khối ```` ```sql ```` ở bản base (`format` tăng từ `0.71` lên `1.00`). Đổi lại là chi phí train ban đầu (`51,5` phút GPU), cần duy trì bộ lọc dữ liệu/mask chuẩn và kiểm thử lại sau export.

## 4 · Export GGUF & Round-trip (`llama.cpp b12977`, 30 task dev đầu tiên, k = 3)

| file | MB | pass^1 | pass^k | format | tok / solved |
|---|---|---|---|---|---|
| trước export (HF · cùng 30 task) | — | 1.00 | 1.00 | 1.00 | 3434 |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 | 1.00 | 2986 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 | 1.00 | 1.00 | 2986 |
| `n21-Q4_K_M.gguf` | 396.7 | 1.00 | 1.00 | 1.00 | 2986 |

Export không làm mất bất kỳ điểm nào: cả `f16`, `Q8_0` và `Q4_K_M` (nén 3× từ `1198.2 MB` xuống `396.7 MB`) đều đạt **`pass^k = 1.00`** (`90/90` lượt PASS, `same_task_ids = true`). Chat template nằm trực tiếp trong GGUF (`template_in_gguf = true`, `4.168` ký tự) và hoạt động chuẩn với `llama-server --jinja` khi truyền `enable_thinking=false`.

### Thí nghiệm Bonus (+2): Export với `--no-template-kwargs` (`results/bonus-export-no-template-kwargs.json`)
Chạy lại đúng file `n21-Q4_K_M.gguf` trên cùng 30 task dev (`k = 3`) nhưng **không gửi `enable_thinking=false`**: `pass^1` tụt từ **`1.00` → `0.34` (`0.3444`)**, **`pass^k` sụp từ `1.00` → `0.20` (`0.2000`)**, `format` giảm từ `1.00` → `0.89`, `tokens / solved` tăng từ `2.986` → `5.546`, và thời gian chạy tăng gấp đôi (`363,8s → 743,1s`). Nguyên nhân: không có `enable_thinking=false`, template trong GGUF bỏ khối `<think>\n\n</think>\n\n` rỗng ở prefix nên Qwen3 quay về chế độ suy luận dài làm lệch hoàn toàn prefix đã học và chạm giới hạn `max_tokens = 160` trước khi kịp gọi tool hoặc kết luận (`50/90` lượt thất bại với lỗi `không có câu trả lời cuối`). Điều này chứng minh file GGUF là một model mới và chỉ cần lệch cờ chat template lúc serve cũng đủ phá vỡ hợp đồng mà không báo lỗi hệ thống.

## 5 · Điều chúng tôi chưa chắc (Giới hạn của phép đo)
- **Kích thước tập dev & số lượt thử:** đánh giá Bước 3 chạy trên `60` task dev/contract (`k = 3`, `temperature = 0.7`), Bước 4 và thí nghiệm bonus chạy trên lát cắt `30` task đầu (`--limit 30`); chưa đo trên tập test hoàn toàn mới ngoài bộ LogiX synthetic.
- **Một seed & một cấu hình:** chỉ train 1 seed (`seed = 21`) và 1 cấu hình LoRA cố định (`r=16, α=32, lr=2e-4, 1 epoch`), chưa thử thêm baseline `many-shot` (12 ví dụ) do giới hạn 4 GB VRAM.
- **Giới hạn miền dữ liệu & regression:** điểm SQL tăng từ `0.10 → 0.40` chủ yếu nhờ sửa lỗi format (`0.71 → 1.00`), nhưng các lỗi logic truy vấn (như `kết quả lệch 30 vs 3 dòng`) vẫn còn, và chưa đo suy giảm trên các năng lực tổng quát khác ngoài LogiX (như QA, suy luận tổng quát hay ngôn ngữ khác).
- **Khác biệt phần cứng phục vụ:** Bước 3 chạy trên RTX 3050 Ti GPU (`bf16`), trong khi `llama-server` ở Bước 4 chạy CPU (`-ngl 0`) do `-c 32768` với Vulkan `-ngl 99` vượt quá 4 GB VRAM; thời gian wall-clock ở Bước 3 cũng chịu ảnh hưởng từ chia sẻ VRAM WDDM nên không dùng wall-clock để so sánh tốc độ giữa các run.
