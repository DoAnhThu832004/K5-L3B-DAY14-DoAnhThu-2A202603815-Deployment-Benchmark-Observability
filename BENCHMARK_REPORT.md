# Benchmark & Observability Report — Day 14

> Mọi con số dưới đây được lấy từ các file report JSON / CSV và ảnh chụp màn hình chạy thực tế.

**Họ tên:** Do Anh Thu — 2A202603815  
**Ngày chạy:** 26/11/2026  
**Môi trường:** Windows + WSL2 (Ubuntu), Docker Desktop

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | `< 500 ms` | Đảm bảo 95% người dùng nhận phản hồi dưới nửa giây, đủ mượt khi chat |
| Error rate `/ask` | `< 2.0 %` | Mock LLM có ~1% lỗi upstream ngẫu nhiên, ngưỡng 2% giúp phân biệt lỗi bình thường với sự cố thật |
| Accuracy trên golden dataset | `≥ 80 %` (sau khi sửa KB đạt `100 %`) | Đảm bảo agent trả lời đúng kiến thức cốt lõi và không bị regression khi sửa code |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 4.34 | 191.7 | 221.1 | 1703.8 | 1.67% | PASS |
| 10 | 37.95 | 192.4 | 224.1 | 1697.0 | 0.33% | PASS |
| 50 | 102.72 | 203.8 | 298.6 | 1709.4 | 1.33% | PASS |
| 100 | 55.16 | 411.5 | 3253.9 | 3485.0 | 1.00% | FAIL (p95 > 500ms) |

**Nhận xét:** RPS không tăng tuyến tính mãi theo concurrency. Từ `1` → `10` → `50`, RPS tăng mạnh (`4.34` → `37.95` → `102.72 req/s`) vì 1 process async xử lý song song được nhiều request chờ I/O. Nhưng lên tới `100` thì hệ thống bị quá tải, RPS tụt ngược xuống `55.16 req/s` và `p95` vọt lên `3253.9 ms` do request phải xếp hàng chờ nhau.

### 2.2 Tail latency (`--requests 300 --concurrency 20`)

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---|---|---|
| 0 | 196.9 | 227.2 | 256.0 |
| 0.03 (mặc định) | 229.4 | 234.3 | 1703.6 |
| 0.1 | 359.0 | 1700.3 | 1716.9 |

**Nhận xét:** `p99` và `p95` nhạy nhất với request chậm: chỉ cần `3%` request chậm (`0.03`) là `p99` đã nhảy từ `256.0 ms` lên `1703.6 ms` trong khi `avg` chỉ tăng nhẹ từ `196.9` lên `229.4 ms`. Vì vậy SLO không nên đặt theo average vì số trung bình sẽ che giấu trải nghiệm tệ của nhóm người dùng bị lag lâu (tail latency).

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 56.2 | 108.8 | 112.7 |
| Tổng cost (USD) | $0.000392 | $0.000758 | $0.000783 |
| Cost / câu đúng (USD) | $0.00039195 | $0.00003607 | $0.00003403 |
| Quality gate | FAIL | PASS (≥ 80%, 0 regression) | PASS (≥ 100%, 0 regression) |

**Những câu v2 trả lời sai ban đầu và cách sửa:**

| ID | Keyword bị thiếu | Cách đã sửa |
|---|---|---|
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry `["jwt", "api key"]` vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry `["kubernetes", "hpa"]` vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
- `v2` (có bước retrieval) chậm hơn `v1` một chút (`p95`: `216.0 ms` so với `200.2 ms`) và tốn khoảng gấp đôi token mỗi câu (`108.8` so với `56.2`), nhưng độ chính xác tăng vọt từ `4.3%` lên `91.3%` (và `100%` sau khi bổ sung KB). Nếu tính theo **cost / câu trả lời đúng**, `v2` rẻ hơn `v1` tới hơn 10 lần (`$0.00003403` so với `$0.00039195`).
- **Cách dùng Quality Gate trong CI:** chạy `python eval/run_eval.py --url ... --min-accuracy 1.0 --baseline reports/eval_v2.json` trong GitHub Actions; nếu accuracy dưới ngưỡng hoặc có câu bị regression, script trả về exit code khác `0` nên CI job tự fail và chặn không cho merge PR.

---

## 4. Observability stack (production)

### 4.1 Screenshot

- [x] Dashboard Grafana khi đang có tải: [grafana-dashboard.png](screenshots/grafana-dashboard.png)
- [x] Một trace chậm trong Jaeger: [jaeger-slow-trace.png](screenshots/jaeger-slow-trace.png)
- [x] Một trace lỗi trong Jaeger: [jaeger-error-trace.png](screenshots/jaeger-error-trace.png)
- [x] Trang Alerts của Prometheus với 2 alert đang **firing**: [prometheus-alert-firing.png](screenshots/prometheus-alert-firing.png)

### 4.2 Thí nghiệm "phá hệ thống"

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` | ~2 phút | Error rate (Golden Signals) |
| B | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` | ~3 phút | p95 Latency / Latency & Traffic |
| C | `LLM_MODEL=mock-llm-large` | *(Chưa chạy)* | — | — |
| D | `docker pause` 1 instance | *(Chưa chạy)* | — | — |
| E | `AGENT_VERSION=v1` | Không có | — | Retrieval hit ratio / Version table |

**Thí nghiệm E không làm alert nào firing. Cách phát hiện loại sự cố này trong production:**
- Alert hạ tầng chỉ đo xem server có sống, có nhanh và có trả `200` hay không, chứ không biết câu trả lời có đúng hay không. Để phát hiện lỗi chất lượng (ví dụ tụt về `v1` mất retrieval), cần chạy **eval trên golden dataset** trong CI/CD trước khi deploy, kết hợp theo dõi thêm các metric nghiệp vụ như `retrieval_hit_ratio` hoặc đánh giá/thumbs-down từ người dùng.

### 4.3 Debug bằng trace

- **Trace chậm (`jaeger-slow-trace.png`, trace `91d1346`):**
  - Tổng thời gian `POST /ask`: `1.7s` (~1700 ms)
  - `agent.retrieve_context`: `23.6 ms`
  - Span chiếm nhiều thời gian nhất: `chat mock-llm-small` (chiếm gần như toàn bộ thời gian ~1.67s, > 98% tổng request → nguyên nhân chậm là do LLM, không phải do bước retrieval hay code API).
- **Trace lỗi khớp log JSON (`jaeger-error-trace.png`):**
  - `trace_id`: `112980526d6dcacd6303f1c2123f086a`
  - Dòng log tương ứng (`docker compose -p k5-day14-observability logs agent | grep llm_error`):

```json
{"ts": "2026-11-26T14:28:15.536153+00:00", "level": "INFO", "service": "observable-agent", "instance": "e3eed7ac60d3", "event": "llm_error", "trace_id": "112980526d6dcacd6303f1c2123f086a", "span_id": "f5173baca762e95b", "request_id": "4cd1a13bb66e", "error": "Upstream LLM error: 503 Service Unavailable (mock)"}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

| Số instance | RPS (Aggregated) | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 *(lần chạy `scale_1`)* | 65.92 | 190 | 250 | 1700 | 96 / 7839 (28 lỗi 502 lúc khởi động + 68 lỗi 503) |
| 3 (`--no-deps`) | 65.61 | 190 | 230 | 1700 | 73 / 7804 (0 lỗi 502, chỉ còn lỗi 503 từ mock LLM) |

**Giải thích kết quả:** Khi scale lên 3 instance, `p95` giảm nhẹ từ `250 ms` xuống `230 ms` và hết hoàn toàn lỗi `502`, nhưng `p99` vẫn giữ ở `1700 ms` và tổng RPS gần như không tăng (~65 req/s). Nguyên nhân là bài test dùng cố định 100 Locust user (có thời gian chờ giữa các request) và nút thắt thực sự nằm ở **độ trễ của LLM** (`~120–180 ms`, kèm `3%` request chậm `1500 ms`), nên thêm instance agent không làm LLM trả lời nhanh hơn được.

---

## 6. Kết luận

- **3 điều học được về benchmark & observability:**
  1. Không bao giờ chỉ nhìn latency trung bình (`avg`), phải theo dõi `p95`/`p99` để thấy tail latency mà người dùng thật gặp phải.
  2. Eval trên golden dataset kết hợp Quality Gate giúp chặn lỗi suy giảm chất lượng (regression) trước khi đưa code lên production, điều mà các metric hạ tầng không thấy được.
  3. Metrics (Grafana), Traces (Jaeger) và Logs (JSON gắn `trace_id`) bổ trợ trực tiếp cho nhau để khoanh vùng nhanh nguyên nhân chậm/lỗi.
- **Nếu đưa agent này lên production thật, sẽ thêm metric / alert:**
  - Alert khi `retrieval_hit_ratio` giảm bất thường (để phát hiện lỗi RAG/KB giống thí nghiệm E) và alert theo dõi tỷ lệ lỗi `429` / `402` để biết khi nào nhiều user chạm giới hạn rate limit hoặc budget.
