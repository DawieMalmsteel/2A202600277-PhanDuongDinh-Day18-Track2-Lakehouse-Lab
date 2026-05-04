# Reflection

MSSV: 2A202600277 - Phan Dương Định

Anti-pattern mà dữ liệu LLM observability của team chúng tôi dễ mắc phải nhất là **small-file problem** (slide §5).

Lớp Bronze ingest các API call với tần số cao qua streaming, tự nhiên tạo ra hàng trăm file nhỏ 5K dòng (như mô phỏng trong NB2, 200 batches tạo ra 200 files). Nếu không chạy `OPTIMIZE` định kỳ, các truy vấn quét qua các file này sẽ bị chậm do I/O dư thừa — chúng tôi đo được slowdown 10.9× cho point queries trước khi tối ưu Z-order.

Rủi ro khác là **thiếu deduplication**: dữ liệu Bronze chứa ~5% duplicate `request_id` từ API retries. Nếu bỏ qua dedup ở lớp Silver (qua `ROW_NUMBER()`), Gold aggregates sẽ đếm dư tokens/costs ~5%, làm lệch số liệu FinOps. Chúng tôi đã giảm thiểu cả hai bằng cách compact files và dedup ở Silver, nhưng teams thường bỏ qua các bước vận hành này khi vội xây dựng dashboards.
