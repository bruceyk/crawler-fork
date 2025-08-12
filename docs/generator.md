# Package `generator`

Utilities for generating identifiers.

## Functions
- `GetIDbyIP(ip string) uint32` – convert an IPv4 string into a deterministic numeric identifier.

## Example
```go
id := generator.GetIDbyIP("10.0.0.12")
fmt.Println(id)
```