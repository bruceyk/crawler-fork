# Package `auth`

Authentication wrapper for go-micro handlers using Bearer tokens.

## Functions
- `NewAuthWrapper(service micro.Service) server.HandlerWrapper` – validates `Authorization: Bearer <token>` by calling `service.Options().Auth.Inspect(token)`.

## Example
```go
service := micro.NewService()
service.Init(
  micro.WrapHandler(auth.NewAuthWrapper(service)),
)
```