# Go API Rate Limiter

A concurrency-safe API rate limiter built in Go using the token bucket algorithm.

## What it does

This project protects HTTP endpoints from too many requests by limiting each client IP address.

Default limit:

- Burst capacity: 5 requests
- Refill rate: 1 token per second
- Response when blocked: HTTP 429 Too Many Requests

## Why this project is useful

Rate limiting is used in real backend systems to:

- prevent API abuse
- reduce server overload
- protect paid services
- limit brute-force attempts
- keep systems stable during traffic spikes

## Architecture

```text
Client Request
      ↓
Rate Limit Middleware
      ↓
Token Bucket per Client IP
      ↓
Allowed? → Handler
Blocked? → 429 Too Many Requests
```

## Tech used

- Go standard library
- net/http
- Goroutines
- Mutexes
- Token bucket algorithm
- Middleware pattern
- Docker

## Run locally

```bash
go mod tidy
go run ./cmd/server
```

Open:

```text
http://localhost:8080
```

Test endpoint:

```text
http://localhost:8080/api/data
```

Refresh quickly. After 5 fast requests, you should get:

```json
{"error":"rate limit exceeded","message":"too many requests, try again later"}
```

## Run tests

```bash
go test ./...
```

## Docker

```bash
docker build -t go-rate-limiter .
docker run -p 8080:8080 go-rate-limiter
```

## Portfolio description

Built a concurrency-safe API rate limiter in Go using the token bucket algorithm. Implemented middleware that tracks client IPs, limits request bursts, refills tokens over time, and returns HTTP 429 responses when limits are exceeded. Added unit tests for refill logic and concurrent request safety.

## Future improvements

- Redis-backed distributed rate limiting
- User/API-key based limits
- Different limits per endpoint
- Admin dashboard
- Prometheus metrics
- Sliding window algorithm comparison
