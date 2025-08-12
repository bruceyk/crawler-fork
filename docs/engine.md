# Package `engine`

Orchestrates task execution, scheduling, and result handling.

## Types

- `type Crawler struct`
  - Fields: `Visited`, `VisitedLock`
  - Methods:
    - `CreateWork()` – starts worker goroutines
    - `HandleResult()` – consumes parsed items and persists via storage
    - `HasVisited(r *spider.Request) bool` – deduplication
    - `Run(id string, cluster bool)` – starts the crawler runtime
    - `Schedule()` – internal scheduling loop
    - `SetFailure(req *spider.Request)` – mark request as failed
    - `StoreVisited(reqs ...*spider.Request)` – track visited

- `type Scheduler interface`
  - `Schedule()`
  - `Push(...*spider.Request)`
  - `Pull() *spider.Request`

- `type Schedule struct`
  - `NewSchedule() *Schedule`
  - `Push(reqs ...*spider.Request)`
  - `Pull() *spider.Request`
  - `Schedule()`

- `type CrawlerStore struct`
  - `Add(task *spider.Task)` – register a Go-defined task
  - `AddJSTask(m *spider.TaskModle)` – register a JS-defined task

## Functions
- `NewEngine(opts ...Option) (*Crawler, error)`
- `AddJsReq(jreq map[string]interface{}) []*spider.Request`
- `AddJsReqs(jreqs []map[string]interface{}) []*spider.Request`
- `GetFields(taskName, ruleName string) []string`

## Options
- `WithFetcher(fetcher spider.Fetcher) Option`
- `WithLogger(logger *zap.Logger) Option`
- `WithScheduler(scheduler Scheduler) Option`
- `WithSeeds(seed []*spider.Task) Option`
- `WithStorage(s spider.Storage) Option`
- `WithWorkCount(workCount int) Option`
- `WithregistryURL(registryURL string) Option`

## Usage

Create an engine and run it:
```go
logger, _ := zap.NewDevelopment()
engine, _ := engine.NewEngine(
  engine.WithLogger(logger),
  engine.WithScheduler(engine.NewSchedule()),
  engine.WithSeeds([]*spider.Task{task}),
)

go engine.Run("worker-1", false)
```

Register a task at runtime:
```go
engine.Store.Add(task)
```

Register a JS task model:
```go
engine.Store.AddJSTask(&spider.TaskModle{ /* ... */ })
```