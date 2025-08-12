# Package `master`

Cluster master responsible for resource/task assignment and leadership via etcd.

## Constants
- `RESOURCEPATH = "/resources"`
- `ADDRESOURCE`, `DELETERESOURCE`
- `ServiceName = "go.micro.server.worker"`

## Types
- `type Master struct`
  - Fields include `ID`, `workNodes`, `resources`, `IDGen`, `forwardCli`
  - Methods:
    - `AddResource(ctx, req, resp) error` – add a task/resource; returns assigned worker endpoint
    - `DeleteResource(ctx, spec, empty) error` – delete a task/resource
    - `Assign(r *ResourceSpec) (*NodeSpec, error)` – compute assignment
    - `IsLeader() bool`, `Campaign()`, `BecomeLeader()` – leader election
    - `WatchWorker() chan *registry.Result` – watch worker registry events
    - `SetForwardCli(proto.CrawlerMasterService)` – forward to leader

- `type ResourceSpec struct { ID, Name, AssignedNode string; CreationTime int64 }`
- `type NodeSpec struct { Node *registry.Node; Payload int }`
- `type Message struct { Cmd Command; Specs []*ResourceSpec }`
- `type Command int` – `MSGADD`, `MSGDELETE`

## Functions
- `New(id string, opts ...Option) (*Master, error)`
- `Decode([]byte) (*ResourceSpec, error)`

## Options
- `WithLogger(*zap.Logger)`
- `WithGRPCAddress(string)`
- `WithRegistry(registry.Registry)`
- `WithregistryURL(string)`
- `WithSeeds(seed []*spider.Task)`

## Example: Create a Master and register gRPC handler
```go
reg := etcd.NewRegistry(registry.Addrs("127.0.0.1:2379"))
logger, _ := zap.NewDevelopment()
m, _ := master.New("1",
  master.WithLogger(logger),
  master.WithGRPCAddress(":9091"),
  master.WithRegistry(reg),
)
// see cmd/master for full server bootstrap
```