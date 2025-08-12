# Package `limiter`

Helpers for composing and configuring rate limiters.

## Types
- `type RateLimiter interface { Wait(context.Context) error; Limit() rate.Limit }`
- `type MultiLimiter` – composite limiter

## Functions
- `Per(eventCount int, duration time.Duration) rate.Limit` – convenience to compute an average rate budget
- `Multi(limiters ...RateLimiter) *MultiLimiter`

## Example
```go
l1 := rate.NewLimiter(limiter.Per(1, 3*time.Second), 1)
l2 := rate.NewLimiter(limiter.Per(20, 60*time.Second), 20)
combo := limiter.Multi(l1, l2)
if err := combo.Wait(context.Background()); err != nil { /* handle */ }
```