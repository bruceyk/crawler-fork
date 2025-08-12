# Package `collect`

Fetchers for retrieving web content and auto-detecting encoding.

## Types
- `type BaseFetch struct` – simple HTTP fetch using `http.Get`
  - `Get(req *spider.Request) ([]byte, error)`
- `type BrowserFetch struct { Timeout time.Duration; Proxy proxy.Func; Logger *zap.Logger }`
  - `Get(req *spider.Request) ([]byte, error)` – sets cookie, random UA, uses proxy if provided

## Functions
- `DeterminEncoding(r *bufio.Reader) encoding.Encoding` – detects charset from the first bytes and returns an `encoding.Encoding`

## Example
```go
bf := &collect.BrowserFetch{ Timeout: 3*time.Second, Proxy: p, Logger: logger }
body, err := bf.Get(&spider.Request{ URL: "https://example.com", Task: task })
```