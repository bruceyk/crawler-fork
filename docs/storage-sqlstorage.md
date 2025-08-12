# Package `storage/sqlstorage`

SQL-backed implementation of the `spider.Storage` interface, with batching and table auto-creation.

## Types
- `type SQLStorage struct { Table map[string]struct{} }`

## Functions
- `New(opts ...Option) (*SQLStorage, error)`
- `(*SQLStorage) Save(dataCells ...*spider.DataCell) error`
- `(*SQLStorage) Flush() error`

## Options
- `WithSQLURL(sqlURL string)`
- `WithLogger(logger *zap.Logger)`
- `WithBatchCount(batchCount int)`

## Example
```go
s, _ := sqlstorage.New(
  sqlstorage.WithSQLURL("root:pwd@tcp(127.0.0.1:3306)/crawler?charset=utf8"),
  sqlstorage.WithBatchCount(100),
)
// engine.WithStorage(s)
```