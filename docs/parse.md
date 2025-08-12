# Parse Modules

The project includes sample parse modules under `parse/` demonstrating how to build `spider.Task` for real sites.

- `parse/doubanbook` – parses Douban book pages: `DoubanBookTask`, `ParseTag`, `ParseBookList`, `ParseBookDetail`
- `parse/doubangroup` – scrapes Douban group for posts containing specific keywords: `DoubangroupTask`, `ParseURL`, `GetSunRoom`
- `parse/doubangroupjs` – defines parsing rules via JavaScript in `TaskModle`, using `Context.ParseJSReg` and `Context.OutputJS`

## Example: Register built-in tasks
```go
engine.Store.Add(doubanbook.DoubanBookTask)
engine.Store.Add(doubangroup.DoubangroupTask)
engine.Store.AddJSTask(doubangroupjs.DoubangroupJSTask)
```

## Notes
- `ItemFields` on a rule control the storage schema for outputs emitted via `Context.Output`
- Respect site ToS and apply rate limits via `Task.Options.Limit`