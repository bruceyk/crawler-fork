# Package `proxy`

Proxy helpers for HTTP requests.

## Types
- `type Func func(*http.Request) (*url.URL, error)` – compatible with `http.Transport.Proxy`

## Functions
- `RoundRobinProxySwitcher(proxyURLs ...string) (Func, error)` – returns a `Func` that cycles through the provided proxies each request

## Example
```go
p, _ := proxy.RoundRobinProxySwitcher("http://127.0.0.1:8888", "socks5://127.0.0.1:1080")
transport := &http.Transport{ Proxy: p }
client := &http.Client{ Transport: transport }
resp, _ := client.Get("https://example.com")
_ = resp.Body.Close()
```