# Package `extensions`

Misc utilities.

## Functions
- `GenerateRandomUA() string` – returns a random user-agent string.

## Example
```go
ua := extensions.GenerateRandomUA()
req.Header.Set("User-Agent", ua)
```