#  Delivery Checklist — Day 14 Lab Submission

> **Student Name:** Do Anh Thu  
> **Student ID:** 2A202603815  
> **Date:** 26/11/2026

---

##  Submission Requirements

Submit a **GitHub repository** containing:

### 1. Mission Answers (40 points)

Create a file `MISSION_ANSWERS.md` with your answers to all exercises:

```markdown
# Day 14 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found
1. **Hardcode API key và Database URL trong code (dòng 17–18)**
   ```python
   OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"
   DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"
   ```
   Ghi thẳng key và mật khẩu vào code thế này rất nguy hiểm, nhất là khi push lên repo GitHub public. Chỉ cần lộ là người khác có thể lấy key dùng chùa hoặc kết nối thẳng vào database của mình. Kể cả sau này có xóa dòng đó đi thì key cũ vẫn còn nằm trong lịch sử git commit nếu không đổi key mới.

2. **Không quản lý config theo môi trường (dòng 21–22: `DEBUG = True`, `MAX_TOKENS = 500`)**
   Đặt cứng các biến cấu hình trong code làm mình không tách được giữa lúc dev trên máy và lúc chạy thật trên server. Đặc biệt để `DEBUG = True` trên production có thể làm lộ thông tin lỗi nội bộ ra ngoài, còn mỗi lần muốn đổi `MAX_TOKENS` lại phải sửa code và deploy lại thay vì chỉ cần đổi biến môi trường.

3. **Dùng `print()` để log và in luôn cả API key (dòng 33–38)**
   ```python
   print(f"[DEBUG] Using key: {OPENAI_API_KEY}")
   ```
   Các nền tảng deploy đều thu thập stdout làm log, nên in thẳng `OPENAI_API_KEY` ra màn hình chẳng khác nào tự làm lộ key trong file log. Ngoài ra `print()` không có timestamp, không có log level (`INFO`/`ERROR`) và không theo định dạng JSON nên sau này rất khó lọc hay tìm lỗi khi có nhiều request.

4. **Không có endpoint `/health` (dòng 42–43)**
   Trên Docker hoặc các nền tảng cloud (Railway, Render), hệ thống cần gọi vào `/health` để kiểm tra xem app còn sống không. Không có endpoint này thì khi app bị treo hoặc sập, nền tảng không biết để tự khởi động lại.

5. **Cấu hình chạy uvicorn kiểu localhost (dòng 49–54)**
   ```python
   uvicorn.run("app:app", host="localhost", port=8000, reload=True)
   ```
   - `host="localhost"` chỉ nhận kết nối từ bên trong chính máy đó, đưa vào Docker hay lên cloud thì bên ngoài không gọi vào được (phải dùng `0.0.0.0`).
   - `port=8000` viết cứng sẽ bị lỗi khi lên Railway/Render vì các nền tảng này tự cấp cổng qua biến môi trường `PORT`.
   - `reload=True` liên tục theo dõi thay đổi file để restart server, bật trên production vừa tốn CPU/RAM vừa dễ làm rớt request của người dùng.

### Exercise 1.2: Kết quả chạy bản develop
```bash
curl -X POST "http://localhost:8000/ask?question=Hello"
# Kết quả:
{"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

### Exercise 1.3: Comparison table

**Kết quả chạy thực tế bản `production`:**
```bash
curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "Hello"}'
# {"question":"Hello","answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic.","model":"gpt-4o-mini"}

curl http://localhost:8000/health
# {"status":"ok","uptime_seconds":32.5,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T08:31:05.118566+00:00"}
```

| Feature | Develop | Production | Why Important? |
|---------|---------|------------|----------------|
| Config & Secrets | Hardcode trực tiếp (`OPENAI_API_KEY`, `DATABASE_URL`, `DEBUG=True`) | Đọc từ biến môi trường / `.env` qua `config.py` (`settings`) | Tránh lộ key khi push lên GitHub và dễ đổi cấu hình theo từng môi trường mà không cần sửa code |
| Input `/ask` | Nhận qua query param (`?question=...`), trả về mỗi `answer` | Nhận JSON body, validate rỗng (`422`), trả kèm `question` và `model` | Chuẩn REST API, kiểm soát được dữ liệu đầu vào trước khi xử lý |
| Health check | Không có (gọi `/health` bị 404) | Có `/health`, `/ready` (trả `503` nếu chưa sẵn sàng), `/metrics` | Giúp Docker/cloud biết app còn sống hay chưa sẵn sàng để tự restart hoặc điều hướng traffic |
| Logging | Dùng `print()`, in luôn cả `OPENAI_API_KEY` | Dùng `logging` format JSON, chỉ log `question_length` và `client_ip` | Không làm rò rỉ secret ra log, log có timestamp và cấu trúc JSON để dễ lọc lỗi |
| Shutdown | Ngắt đột ngột khi tắt process | Dùng `lifespan` + bắt `SIGTERM` để chờ request đang chạy hoàn tất | Tránh làm rớt request của người dùng khi deploy lại hoặc restart container |
| Host & Port | Cứng `host="localhost"`, `port=8000`, `reload=True` | `host="0.0.0.0"`, `port` đọc từ biến `PORT`, `reload=settings.debug` | `0.0.0.0` mới nhận được kết nối từ bên ngoài container, còn `PORT` phải lấy theo nền tảng cloud cấp |

**Ví dụ anti-pattern trong `develop/app.py` mà `production/app.py` đã sửa:**
- `01-localhost-vs-production/develop/app.py` (dòng 33–38): dùng `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` làm lộ API key ra stdout và không có cấu trúc JSON.
- `01-localhost-vs-production/production/app.py` (dòng 28–32 và 111–122): chuyển sang `logging.basicConfig(format='{"time":"%(asctime)s","level":"%(levelname)s","msg":"%(message)s"}')` và `logger.info(json.dumps({"event": "agent_request", "question_length": len(question), "client_ip": request.client.host}))`, không log bất kỳ secret nào.

## Part 2: Docker

### Exercise 2.1: Dockerfile questions
1. **Base image:** Là image nền chứa sẵn hệ điều hành và Python để mình build app lên trên. Trong `02-docker/develop/Dockerfile` là `python:3.11` (bản đầy đủ, khá nặng).
2. **Working directory:** `WORKDIR /app` — đặt thư mục làm việc mặc định bên trong container là `/app`, để các lệnh `COPY`, `RUN`, `CMD` phía sau chạy gọn trong thư mục này.
3. **Tại sao `COPY requirements.txt` trước rồi mới `COPY app.py`:** Vì Docker build theo từng layer và có cache. Code trong `app.py` sửa thường xuyên còn `requirements.txt` ít đổi, nên để `COPY requirements.txt` và `RUN pip install` ở trên giúp Docker dùng lại cache của bước cài thư viện mỗi khi mình chỉ sửa code ở `app.py`, build lại rất nhanh.
4. **`CMD` khác `ENTRYPOINT` thế nào:** `CMD` là lệnh chạy mặc định khi container bật nhưng có thể bị ghi đè nếu mình truyền lệnh khác lúc `docker run` (ví dụ `docker run ... bash`). Còn `ENTRYPOINT` là lệnh cố định, mọi tham số truyền thêm lúc `docker run` sẽ được nối vào làm đối số cho nó chứ không thay thế nó.

### Exercise 2.2: Container test output
```bash
curl -X POST "http://localhost:8000/ask?question=What%20is%20Docker?"
# Kết quả:
{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}
```

### Exercise 2.3: Image size comparison
- Develop (`my-agent:develop`): **1.67 GB** (~1670 MB)
- Production (`my-agent:advanced`): **240 MB**
- Difference: Giảm **~85.6%** (`(1670 - 240) / 1670 ≈ 85.6%`)
- **Giải thích:** Bản `develop` dùng `python:3.11` đầy đủ nên rất nặng. Bản `advanced` dùng multi-stage build với `python:3.11-slim`: Stage 1 (`builder`) cài `gcc`, `libpq-dev` để build thư viện, còn Stage 2 (`runtime`) chỉ copy các thư viện đã cài và code sang nên bỏ lại hết công cụ build thừa, giúp image gọn hơn rất nhiều.

### Exercise 2.4: Docker Compose stack & Nginx test
- **Kiến trúc các service trong `02-docker/production/docker-compose.yml`:**
  - `Client` → `nginx` (cổng `80`, làm reverse proxy & load balancer) → `agent` (cổng `8000` nội bộ, không mở thẳng ra ngoài) → `redis` (cache & rate limit) + `qdrant` (vector database). Các service giao tiếp với nhau qua mạng nội bộ `internal`.
- **Kết quả test qua Nginx:**
  ```bash
  curl -X POST http://localhost/ask -H "Content-Type: application/json" -d '{"question": "Explain microservices"}'
  # Kết quả:
  {"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
  ```

## Part 3: Cloud Deployment

### Exercise 3.2: Render deployment (agent Part 6)
- URL: https://k5-l3b-day14-doanhthu-2a202603815.onrender.com
- Kết quả tự kiểm 4 lệnh curl: `/health` → `200`, `/ready` → `200`, `/ask` (không key) → `401`, `/ask` (có `X-API-Key`) → `200`.
- Screenshots: [dashboard.png](screenshots/dashboard.png), [running.png](screenshots/running.png), [test.png](screenshots/test.png)

### So sánh `railway.toml` vs `render.yaml`
- **Định dạng & phạm vi:** `railway.toml` dùng định dạng TOML, chỉ cấu hình build/start/healthcheck cho **một service duy nhất**; còn `render.yaml` dùng định dạng YAML theo chuẩn **Blueprint (IaC)**, khai báo được nhiều service cùng lúc (ví dụ cả Web Service lẫn Redis) và cả region/plan/autoDeploy.
- **Cách quản lý biến môi trường & secret:** Với `railway.toml`, các biến môi trường và secret thường đặt qua Dashboard hoặc `railway variables set`; còn `render.yaml` cho phép khai báo sẵn danh sách `envVars` ngay trong file, trong đó secret dùng `sync: false` (nhập tay trên Dashboard) hoặc `generateValue: true` (Render tự sinh ngẫu nhiên) để tránh lộ secret lên git.

### Exercise 3.3: Cloud Run CI/CD pipeline (`cloudbuild.yaml` & `service.yaml`)
Khi push code lên nhánh `main`, Google Cloud Build chạy tuần tự 4 bước trong `cloudbuild.yaml`: (1) chạy `pytest tests/` để kiểm thử trước; (2) build Docker image gắn tag `$COMMIT_SHA` và `latest` (tận dụng cache); (3) push image lên Container Registry (`gcr.io`); (4) gọi `gcloud run deploy` để triển khai lên Cloud Run với cấu hình scale (`min-instances=1` tránh cold start, `max-instances=10`), giới hạn CPU/RAM và lấy secret từ Secret Manager. File `service.yaml` mô tả cấu hình dịch vụ Cloud Run tương ứng (Ingress public, `containerConcurrency: 80`, `livenessProbe` `/health` và `startupProbe` `/ready`).

## Part 4: API Security

### Exercise 4.1-4.3: Test results
**Exercise 4.1 (API Key Auth — bản `develop`):**
```bash
# Không có X-API-Key → 401 Unauthorized
curl -i -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "Hello"}'
# HTTP/1.1 401 Unauthorized

# Có X-API-Key hợp lệ → 200 OK
curl -i -X POST http://localhost:8000/ask -H "X-API-Key: secret-key-123" -H "Content-Type: application/json" -d '{"question": "Hello"}'
# HTTP/1.1 200 OK
# {"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

**Exercise 4.2 & 4.3 (JWT + Rate Limit 10 req/phút — bản `production`, tài khoản `student`):**
- Lấy token tại `POST /auth/token` (đã che token khi gọi bằng `$TOKEN`).
- Gọi vòng lặp 12 request liên tiếp:
  - Request 1 → 10: `HTTP/1.1 200 OK`
  - Request 11 → 12: `HTTP/1.1 429 Too Many Requests` (`x-ratelimit-limit: 10`, `x-ratelimit-remaining: 0`).
- Thuật toán trong `rate_limiter.py`: **Sliding Window Counter** (đếm số request của từng user trong cửa sổ 60 giây gần nhất, quá 10 request thì trả `429` kèm `Retry-After`).

### Exercise 4.4: Cost guard implementation
- Trong `cost_guard.py`, mỗi lần gọi LLM hệ thống tính chi phí theo số `input_tokens` và `output_tokens` rồi cộng dồn vào mức chi tiêu trong ngày của từng user (`daily_budget_usd = $1.0`) và toàn hệ thống (`global_daily_budget_usd = $10.0`). Khi gần hết (80%) thì log cảnh báo, còn vượt quá ngân sách thì chặn request và trả về **`402 Payment Required`**.
- **Vì sao cần cả Rate Limit lẫn Cost Guard:** Rate Limit chỉ giới hạn *tốc độ gọi* (số request/phút) để tránh spam/DDoS, chứ không chặn được *chi phí* (một user gọi ít request nhưng gửi prompt rất dài vẫn tốn nhiều tiền). Kết hợp cả hai giúp vừa bảo vệ hiệu năng server vừa kiểm soát được hóa đơn LLM.

## Part 5: Scaling & Reliability

### Exercise 5.1-5.5: Implementation notes
- **`GET /health` (Liveness) vs `GET /ready` (Readiness):**
  - `/health` kiểm tra xem process của agent còn sống hay bị treo (nếu lỗi, Docker/cloud sẽ restart container). Kể cả khi Redis tạm mất kết nối, `/health` vẫn nên trả `200` nếu app còn chạy.
  - `/ready` kiểm tra xem agent đã sẵn sàng nhận traffic chưa (ví dụ đã kết nối được Redis và không trong quá trình tắt). Nếu chưa sẵn sàng, `/ready` trả `503` để Load Balancer (Nginx) ngừng gửi request mới vào instance đó.
- **Graceful shutdown (`SIGTERM`):**
  - Khi nhận tín hiệu `SIGTERM` để tắt container, app đặt cờ `_is_ready = False` (để `/ready` trả `503`, không nhận thêm request mới), tiếp tục xử lý nốt các request đang chạy dở (`_in_flight_requests` về 0) rồi mới thoát an toàn với exit code `0`.
- **Vì sao state trong RAM bị hỏng khi chạy nhiều instance:**
  - Mỗi instance có vùng nhớ RAM riêng. Nếu lưu lịch sử chat hay rate limit trong RAM, request 1 vào `agent-1` nhưng request 2 lại được Nginx chia sang `agent-2` thì `agent-2` không có dữ liệu của request 1. Do đó phải chuyển sang thiết kế **stateless** và lưu state dùng chung vào **Redis**.

**Kết quả chạy `python test_stateless.py` với `--scale agent=3`:**
~~~~text
Session ID: 62cebc39-edc4-41bf-8239-8ebdd925c0d6
Request 1: [instance-fed952]
Request 2: [instance-4da0f8]
Request 3: [instance-31d2d3]
Request 4: [instance-fed952]
Request 5: [instance-4da0f8]

Total requests: 5
Instances used: {'instance-4da0f8', 'instance-31d2d3', 'instance-fed952'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
~~~~

## Part 6: Checklist Deliverable (`check_production_ready.py`)
~~~~text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 41/41 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
~~~~
```

---

### 2. Full Source Code - Lab 06 Complete (60 points)

Your final production-ready agent, built from the skeleton in `06-lab-complete/` (xem mục **Hợp đồng** trong [06-lab-complete/README.md](06-lab-complete/README.md)):

```
your-repo/
├── app/
│   ├── main.py              # Main application
│   ├── config.py            # Configuration
│   ├── auth.py              # Authentication
│   ├── rate_limiter.py      # Rate limiting (Redis)
│   ├── cost_guard.py        # Cost protection (Redis)
│   └── redis_client.py      # Redis connection + health
├── utils/
│   └── mock_llm.py          # Mock LLM (provided)
├── check_production_ready.py  # Grading script (provided, do not modify)
├── Dockerfile               # Multi-stage build
├── docker-compose.yml       # Full stack
├── requirements.txt         # Dependencies
├── .env.example             # Environment template
├── .dockerignore            # Docker ignore
├── railway.toml             # Railway config (or render.yaml)
└── README.md                # Setup instructions
```

**Requirements:**
-  **`python check_production_ready.py` báo `PASS 12/12`** (chạy đầy đủ, có Docker) — dán phần "📋 Checklist Deliverable" của output vào `MISSION_ANSWERS.md`
-  All code runs without errors
-  Multi-stage Dockerfile (image < 500 MB)
-  API key authentication
-  Rate limiting (10 req/min)
-  Cost guard ($10/month)
-  Health + readiness checks
-  Graceful shutdown
-  Stateless design (Redis)
-  No hardcoded secrets

---

### 3. Service Domain Link

Create a file `DEPLOYMENT.md` with your deployed service information:

````markdown
# Deployment Information

## Public URL
https://your-agent.railway.app

## Platform
Railway / Render / Cloud Run

## Test Commands

### Health Check
```bash
curl https://your-agent.railway.app/health
# Expected: {"status": "ok"}
```

### API Test (with authentication)
```bash
curl -X POST https://your-agent.railway.app/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
```

## Environment Variables Set
- PORT
- REDIS_URL
- AGENT_API_KEY
- LOG_LEVEL

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
````

---

### 4. Benchmark & Observability Report — Part 7 (20 points)

Copy [06-lab-complete/benchmark-observability/BENCHMARK_REPORT_TEMPLATE.md](06-lab-complete/benchmark-observability/BENCHMARK_REPORT_TEMPLATE.md) thành `BENCHMARK_REPORT.md` và điền đầy đủ, kèm các file bằng chứng:

```
your-repo/
├── BENCHMARK_REPORT.md
├── reports/
│   ├── load_v2_c1.json ... load_v2_c100.json   # load_test.py --out
│   ├── eval_v1.json
│   ├── eval_v2.json
│   └── eval_v2_fixed.json                      # sau khi sửa knowledge base
├── benchmark-results/
│   ├── scale_1_stats.csv                       # Locust headless
│   └── scale_3_stats.csv
└── screenshots/
    ├── grafana-dashboard.png
    ├── jaeger-slow-trace.png
    ├── jaeger-error-trace.png
    └── prometheus-alert-firing.png
```

**Requirements:**
-  Load test ở 4 mức concurrency, có p50/p95/p99 và đối chiếu SLO
-  Eval v1 vs v2, sửa knowledge base để v2 đạt 100% không regression
-  Dashboard Grafana có tải, 1 trace chậm + 1 trace lỗi trong Jaeger
-  Ít nhất 2 alert firing, ghi lại thời gian phát hiện
-  Số liệu trong report khớp với file JSON/CSV

> **Cách tính điểm:** tổng thô 120 (40 + 60 + 20), quy đổi về thang 100.

---

##  Pre-Submission Checklist

- [ ] Repository is public (or instructor has access)
- [ ] `MISSION_ANSWERS.md` completed with all exercises
- [ ] `DEPLOYMENT.md` has working public URL
- [ ] All source code in `app/` directory
- [ ] `README.md` has clear setup instructions
- [ ] No `.env` file committed (only `.env.example`)
- [ ] No hardcoded secrets in code
- [ ] Public URL is accessible and working
- [ ] Screenshots included in `screenshots/` folder
- [ ] Repository has clear commit history
- [ ] `python check_production_ready.py` → `PASS 12/12`
- [ ] `BENCHMARK_REPORT.md` điền đủ, có `reports/`, `benchmark-results/` và screenshot Part 7

---

##  Self-Test

Before submitting, verify your deployment:

```bash
# 1. Health check
curl https://your-app.railway.app/health

# 2. Authentication required
curl https://your-app.railway.app/ask
# Should return 401

# 3. With API key works
curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
  -X POST -d '{"user_id":"test","question":"Hello"}'
# Should return 200

# 4. Rate limiting
for i in {1..15}; do 
  curl -H "X-API-Key: YOUR_KEY" https://your-app.railway.app/ask \
    -X POST -d '{"user_id":"test","question":"test"}'; 
done
# Should eventually return 429

# 5. Part 7 — eval quality gate (agent v2 đang chạy ở local)
cd 06-lab-complete/benchmark-observability/develop
python eval/run_eval.py --min-accuracy 1.0
# Should print: Quality gate ... ✅ PASS
```

---

##  Submission

**Submit your GitHub repository URL:**

```
https://github.com/your-username/day14-agent-deployment
```

---

##  Quick Tips

1.  Test your public URL from a different device
2.  Make sure repository is public or instructor has access
3.  Include screenshots of working deployment
4.  Write clear commit messages
5.  Test all commands in DEPLOYMENT.md work
6.  No secrets in code or commit history

---

##  Need Help?

- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
- Review [CODE_LAB.md](CODE_LAB.md)
- Ask in office hours
- Post in discussion forum

---

**Good luck! **
