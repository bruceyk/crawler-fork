# Package `spider`

Core crawling primitives: `Task`, `Request`, `RuleTree`, parsers, context, and storage interfaces.

## Types

- `type Task struct`
  - Embeds `Options`
  - Fields: `Rule RuleTree`, `Visited`, `Closed`
  - `NewTask(opts ...Option) *Task`

- `type Options struct`
  - `Name string`
  - `URL string`
  - `Cookie string`
  - `WaitTime int64`
  - `Reload bool`
  - `MaxDepth int64`
  - `Fetcher Fetcher`
  - `Storage Storage`
  - `Limit limiter.RateLimiter`

- `type Request struct`
  - `Task *Task`
  - `URL, Method string`
  - `Depth, Priority int64`
  - `RuleName string`
  - `TmpData *Temp`
  - Methods: `Check() error`, `Fetch() ([]byte, error)`, `Unique() string`

- `type RuleTree struct`
  - `Root func() ([]*Request, error)`
  - `Trunk map[string]*Rule`

- `type Rule struct`
  - `ItemFields []string`
  - `ParseFunc func(*Context) (ParseResult, error)`

- `type Context struct`
  - `Body []byte`
  - `Req *Request`
  - Methods: `GetRule(name string) *Rule`, `Output(data interface{}) *DataCell`, `ParseJSReg(name, reg string) ParseResult`, `OutputJS(reg string) ParseResult`

- `type ParseResult struct`
  - `Requesrts []*Request`
  - `Items []interface{}`

- `type Storage interface { Save(datas ...*DataCell) error }`
- `type Fetcher interface { Get(url *Request) ([]byte, error) }`

- `type TaskConfig struct`
  - configuration for loading tasks from `config.toml`

- `type TaskModle`
  - JavaScript-defined task model with `Property`, `Root` script, and `Rules`

## Options
- `WithName(string)`
- `WithURL(string)`
- `WithCookie(string)`
- `WithWaitTime(int64)`
- `WithReload(bool)`
- `WithMaxDepth(int64)`
- `WithFetcher(Fetcher)`
- `WithStorage(Storage)`
- `WithLogger(*zap.Logger)`

## Example: Define a Task and Rules
```go
logger, _ := zap.NewDevelopment()
t := spider.NewTask(
  spider.WithName("example"),
  spider.WithReload(true),
  spider.WithLogger(logger),
)

t.Rule = spider.RuleTree{
  Root: func() ([]*spider.Request, error) {
    return []*spider.Request{{
      URL:      "https://example.com",
      Method:   "GET",
      RuleName: "parseHome",
      Priority: 1,
    }}, nil
  },
  Trunk: map[string]*spider.Rule{
    "parseHome": {ParseFunc: func(ctx *spider.Context) (spider.ParseResult, error) {
      // parse ctx.Body and enqueue more requests
      return spider.ParseResult{
        Requesrts: []*spider.Request{{
          URL:      "https://example.com/detail",
          Method:   "GET",
          RuleName: "parseDetail",
        }},
      }, nil
    }},
    "parseDetail": {ItemFields: []string{"title", "price"}, ParseFunc: func(ctx *spider.Context) (spider.ParseResult, error) {
      item := map[string]interface{}{"title": "Example", "price": 100}
      ctx.Output(item)
      return spider.ParseResult{}, nil
    }},
  },
}
```