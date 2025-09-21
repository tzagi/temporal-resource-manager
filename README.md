# Temporal Resource Manager (Go) — Plugin-Driven Leasing

A minimal, extensible **resource leasing system** built on **Temporal**.
Resources (e.g., `"vlan"`, `"socket"`, `"iface"`) are implemented as **plugins** you can drop into a folder at runtime—no predeclared enums or types in the core code.

* **Worker** loads `*.so` plugins, registers them by **name**, and runs Activities/Workflows.
* **Starter** takes a **type string** (e.g., `-type vlan`), can **list** available plugins, and starts a workflow.
* **Workflow**: allocate → hold lease → release (with timers; easy to extend with signals/queries).

---

## Requirements

* **Go** ≥ 1.21 on **macOS/Linux** (Go plugins aren’t supported on Windows).

  * Plugins require the same **Go version**, **OS/arch**, and import paths as the worker.
  * CGO should be enabled (default on macOS with Xcode CLT; on Linux ensure `gcc` is installed).
* **Temporal CLI** (for a local dev server):

  ```bash
  brew install temporal # macOS
  # or use the official binary / Docker Compose
  ```
* Git & a terminal.

---

## Project layout

```
temporal-resource-manager/
  cmd/
    starter/                 # starts workflows, lists loaded plugin types
    worker/                  # loads plugins, registers workflows/activities
  internal/
    activities/              # Allocate/Release + ListPlugins activities
    api/                     # LeaseRequest/LeaseInfo DTOs (no enums!)
    resource/                # Registry, plugin contract, loader
    workflows/               # Allocation + DescribePlugins workflows
  plugins/
    vlan/                    # example plugin source (package main)
    vlan.so                  # built shared object (ignored by git)
  go.mod / go.sum
```

---

## Quick start (hello VLAN)

### 0) Start Temporal (dev server)

```bash
temporal server start-dev
# UI: http://localhost:8233, gRPC: 127.0.0.1:7233
```

### 1) Build the VLAN plugin

```bash
go build -buildmode=plugin -o plugins/vlan.so ./plugins/vlan
```

### 2) Run the worker

The worker loads all `*.so` files in `./plugins` and registers them.

```bash
go run ./cmd/worker
# logs should include: "loaded 1 plugin(s)" and "worker started..."
```

> The worker uses a simple config map to pass settings per plugin (e.g., VLAN range).
> See `cmd/worker/main.go` → `resource.PluginConfig{ "vlan": {"range":"200-220"} }`.

### 3) See what plugins are available

```bash
go run ./cmd/starter -list
# Example output:
# Available types:
# - vlan (v1)
```

### 4) Start a lease (type is a plain string)

```bash
go run ./cmd/starter -type vlan -client you -lease 15s -range 200-220
# Worker logs: "allocated type=vlan id=..." then ~15s later "released ..."
# In the Temporal Web UI, open the execution to see history (activity, timer, activity)
```

---

## How it works (high level)

* **No predeclared resource types.** DTOs are simple:

  ```go
  // internal/api/types.go
  type LeaseRequest struct {
    Type string                 // plugin name, e.g., "vlan"
    ClientID string
    LeaseDuration time.Duration
    Attrs map[string]string     // plugin-specific knobs (e.g., "range":"200-220")
  }
  type LeaseInfo struct { Type, ID string; ExpiresAt time.Time }
  ```
* **Plugins** export a single symbol named `Plugin` with this contract:

  ```go
  // internal/resource/manager.go (excerpt)
  type ResourceManager interface {
    Allocate(ctx context.Context, req interface{}) (string, error)
    Release(ctx context.Context, id string) error
  }
  type Plugin struct {
    Name    string                                   // e.g., "vlan"
    Version int
    New     func(config map[string]string) (ResourceManager, error)
  }
  ```
* The **worker** calls `resource.LoadPlugins("plugins", cfg)` to discover, instantiate, and register managers by `Name`.
* The **starter**:

  1. runs `DescribePluginsWorkflow` to **list loaded plugin names**,
  2. validates `-type` against that list,
  3. starts `AllocationWorkflow` with your `LeaseRequest`.

---

## Create your own plugin

1. **Scaffold a folder:**

```
plugins/mytype/
  main.go   # must be "package main" and export var Plugin
```

2. **Implement the contract:**

```go
// plugins/mytype/main.go
package main

import (
  "context"
  "errors"
  "sync"

  "github.com/your-username/temporal-resource-manager/internal/resource"
)

type myMgr struct {
  mu sync.Mutex
  // your state (pool, indexes, etc.)
}

func newMyMgr(cfg map[string]string) (*myMgr, error) {
  // parse cfg (from worker’s PluginConfig), e.g., ranges, limits, paths
  return &myMgr{}, nil
}

func (m *myMgr) Allocate(ctx context.Context, req interface{}) (string, error) {
  // req is the Attrs map from LeaseRequest (you decide the keys)
  // choose/construct an ID, mark allocated
  return "my-id-123", nil
}

func (m *myMgr) Release(ctx context.Context, id string) error {
  // make this idempotent (ok to release twice)
  return nil
}

// Exported symbol discovered by the loader:
var Plugin = resource.Plugin{
  Name:    "mytype",
  Version: 1,
  New: func(cfg map[string]string) (resource.ResourceManager, error) {
    return newMyMgr(cfg)
  },
}
```

3. **Build it:**

```bash
go build -buildmode=plugin -o plugins/mytype.so ./plugins/mytype
```

4. **Configure & load it in the worker:**

* In `cmd/worker/main.go`, add a config entry (optional—depends on your plugin):

  ```go
  cfg := resource.PluginConfig{
    "vlan":   {"range": "200-220"},
    "mytype": {"limit": "100"},
  }
  ```
* Restart the worker. You should see `"loaded 2 plugin(s)"`.

5. **Use it from the starter:**

```bash
go run ./cmd/starter -list
# confirm "mytype" appears
go run ./cmd/starter -type mytype -lease 30s
```

> Need plugin-specific attributes at start-time?
> The starter already passes `LeaseRequest.Attrs`. Extend the starter to accept generic attributes (e.g., `-attr k=v,k2=v2`) and parse them into `Attrs`. The VLAN example shows a dedicated flag `-range` to keep the demo simple.

---

## Commands cheat sheet

```bash
# Start Temporal dev server
temporal server start-dev

# Build example VLAN plugin
go build -buildmode=plugin -o plugins/vlan.so ./plugins/vlan

# Run worker (loads plugins/*.so)
go run ./cmd/worker

# Discover available plugin types
go run ./cmd/starter -list

# Start a 15s VLAN lease (requires vlan.so and worker cfg)
go run ./cmd/starter -type vlan -client alice -lease 15s -range 200-220
```

---

## Extending the system

* **Signals**: add `extend(delta)` and `release()` signals to the workflow to control leases at runtime.
* **Queries**: expose a `status` query returning current `LeaseInfo` and remaining time.
* **Batch / all-or-nothing**: a child workflow that allocates multiple resources atomically (with compensating releases on partial failure).
* **Fair queuing / priority**: if no resources are available, wait on a signal (or a queue) and retry allocation.
* **Sweeper**: periodic workflow that scans and reclaims leaked leases.

---

## Troubleshooting

* **Starter says “type not found”**
  Run `-list` to confirm your plugin is loaded. Ensure:

  * You built the plugin (`*.so`) and it’s in `./plugins/`.
  * `var Plugin` has a non-empty `Name` that matches `-type`.
  * Worker logs show “loaded N plugin(s)”.

* **“unknown type” during Allocate/Release**
  The Activities didn’t find a manager under that name—plugin didn’t load or `Name` mismatch.

* **“plugin was built with a different version of Go”**
  Rebuild both worker and plugin with the **same Go version** and consistent module paths.

* **Windows**
  Go’s native plugins aren’t supported. Consider the HashiCorp go-plugin (RPC-based) approach instead.

---

## Notes

* Activities return regular Go errors. To stop retries for certain conditions, return a non-retryable Temporal application error:

  ```go
  import "go.temporal.io/sdk/temporal"
  return temporal.NewNonRetryableApplicationError("unknown type", "NoSuchType", nil)
  ```

  Or use `RetryPolicy.NonRetryableErrorTypes` to skip retries for specific error types.

---

Happy hacking! If you want, I can add a tiny **Makefile** (`make server`, `make plugin`, `make worker`, `make start TYPE=vlan`) and a richer starter that accepts `-attr key=val,key2=val2`.
