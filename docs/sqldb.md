# Package `sqldb`

SQL database helper utilities for creating tables and inserting data.

## Types
- `type DBer interface { CreateTable(t TableData) error; Insert(t TableData) error }`
- `type TableData struct { TableName string; ColumnNames []Field; Args []interface{}; DataCount int; AutoKey bool }`
- `type Field struct { Title, Type string }`
- `type Sqldb struct`

## Functions
- `New(opts ...Option) (*Sqldb, error)`
- `(*Sqldb) OpenDB() error`
- `(*Sqldb) CreateTable(t TableData) error`
- `(*Sqldb) DropTable(t TableData) error`
- `(*Sqldb) Insert(t TableData) error`

## Options
- `WithConnURL(sqlURL string)`
- `WithLogger(logger *zap.Logger)`

## Example
```go
db, _ := sqldb.New(
  sqldb.WithConnURL("root:pwd@tcp(127.0.0.1:3306)/crawler?charset=utf8"),
)
_ = db.OpenDB()
_ = db.CreateTable(sqldb.TableData{
  TableName: "items",
  ColumnNames: []sqldb.Field{{Title: "title", Type: "varchar(255)"}},
})
_ = db.Insert(sqldb.TableData{
  TableName: "items",
  Args: []interface{}{"Example"},
  DataCount: 1,
})
```