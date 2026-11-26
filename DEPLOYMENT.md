# Deployment Information

## Public URL
https://k5-l3b-day14-doanhthu-2a202603815.onrender.com

## Platform
Render (Web Service Docker + Render Key Value Redis)

## Test Commands

### Health & Readiness Check
```bash
curl -sS -o /dev/null -w '%{http_code}\n' "https://k5-l3b-day14-doanhthu-2a202603815.onrender.com/health"
# Expected: 200

curl -sS -o /dev/null -w '%{http_code}\n' "https://k5-l3b-day14-doanhthu-2a202603815.onrender.com/ready"
# Expected: 200
```

### API Test (without & with authentication)
```bash
# Without X-API-Key -> 401
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://k5-l3b-day14-doanhthu-2a202603815.onrender.com/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'

# With X-API-Key -> 200
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "https://k5-l3b-day14-doanhthu-2a202603815.onrender.com/ask" \
  -H "X-API-Key: $AGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

## Environment Variables Set
- `PORT` (injected by Render)
- `REDIS_URL` (Internal Key Value URL)
- `AGENT_API_KEY`
- `ENVIRONMENT` (`production`)
- `RATE_LIMIT_PER_MINUTE` (`10`)
- `DAILY_BUDGET_USD` (`1.0`)

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
