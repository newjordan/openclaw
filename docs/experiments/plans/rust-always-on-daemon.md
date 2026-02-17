# Plan: Rust Always-On Daemon for SpeakMCP

> **Origin:** nvidia-control-center (SpeakMCP monorepo)
> **Status:** Phase 1-2 implemented, Phase 3 pending (blocked on CSS/design finalization)
> **Branch:** `claude/agent-types-comparison-05iYE` on nvidia-control-center

## Overview

Extract SpeakMCP's core agent loop out from behind the Electron shell and run it as an always-on service, orchestrated by a lightweight Rust daemon. LiveDesktop subscribes to the daemon's event stream for real-time monitoring visuals.

## Architecture

```
┌──────────────────────────────────────────────────┐
│              Rust Daemon (always-on)              │
│                                                  │
│  ┌──────────┐  ┌────────┐  ┌──────────────────┐ │
│  │ HTTP/WS  │  │  Cron  │  │  File Watcher    │ │
│  │ Listener │  │Scheduler│  │  (notify crate)  │ │
│  └────┬─────┘  └───┬────┘  └───────┬──────────┘ │
│       └─────────┬───┴──────────────┘             │
│           ┌─────▼──────┐                         │
│           │ Task Queue │                         │
│           └─────┬──────┘                         │
│           ┌─────▼──────┐                         │
│           │Process Mgr │                         │
│           └─────┬──────┘                         │
│           ┌─────▼──────────────────────┐         │
│           │  Event Bus                 │         │
│           │  (tokio broadcast channel) │         │
│           └──┬────────────┬────────────┘         │
│         ┌────▼───┐  ┌─────▼────────┐            │
│         │  WS    │  │ Unix Socket  │            │
│         │/events │  │/tmp/speak.sock│           │
│         └────────┘  └──────────────┘            │
└──────────────┬───────────────────────────────────┘
               │ stdio / JSON-RPC (ACP-compatible)
      ┌────────▼────────┐
      │  SpeakMCP Core  │
      │  (Node.js)      │
      │  llm.ts + MCP   │
      └─────────────────┘
```

### Consumers

```
Rust Daemon ──WebSocket──► LiveDesktop (Electron, real-time visuals)
Rust Daemon ──WebSocket──► CLI monitor (optional, terminal dashboard)
Rust Daemon ──Unix Sock──► Other local agents / OpenClaw
```

## Implementation Status

### Phase 1: Extract `@speakmcp/core` package ✅ DONE

Implemented in `packages/core/` on nvidia-control-center:

- **EventBus** (`event-bus.ts`) — typed pub/sub replacing direct Electron IPC
- **AgentSessionTracker** (`agent-session-tracker.ts`) — session lifecycle via EventBus
- **EmitAgentProgress** (`emit-agent-progress.ts`) — progress emission via EventBus
- **MessageQueueService** (`message-queue-service.ts`) — per-conversation queues via EventBus
- **JSON-RPC stdio** (`jsonrpc.ts`) — communication layer for the Rust daemon
- **Core types** (`types.ts`) — AgentProgressUpdate, SessionProfileSnapshot, etc.

Desktop app rewired:
- Original files became thin re-exports from `@speakmcp/core`
- `core-electron-adapter.ts` bridges EventBus → tipc renderer handlers
- Zero behavior change from user's perspective

### Phase 2: Build `speakmcp-daemon` in Rust ✅ DONE

Implemented in `apps/daemon/` on nvidia-control-center:

- **main.rs** — CLI args, daemon entry point, supervisor + processor spawn
- **process_manager.rs** — spawn/supervise Node core, auto-restart with exponential backoff
- **events.rs** — broadcast EventBus using tokio::sync::broadcast
- **jsonrpc.rs** — JSON-RPC 2.0 types for daemon ↔ core communication
- **task_queue.rs** — priority-ordered task queue
- **task_processor.rs** — polls queue, sends tasks to core via JSON-RPC
- **server.rs** — axum HTTP+WS server with endpoints:
  - `GET /api/health` — health check
  - `GET /api/status` — daemon status (uptime, queue, core state)
  - `POST /api/tasks` — submit a task
  - `GET /api/tasks` — list queued tasks
  - `GET /api/tasks/recent` — recent completed tasks
  - `DELETE /api/tasks/:id` — cancel a queued task
  - `GET /api/events` — WebSocket event stream

### Phase 3: LiveDesktop integration ⏸️ BLOCKED

Waiting on CSS/design finalization in LiveDesktop before wiring up the WebSocket consumer.

### Phase 4: Advanced features 📋 TODO

- Task queue persistence (survive daemon restarts)
- Multi-agent support (multiple Node processes)
- Token budget enforcement in Rust layer
- Unix socket for local agent-to-agent communication
- OpenClaw integration via the event bus

## Why Rust for the Daemon

| Concern | Rust | Node alternative |
|---|---|---|
| Binary size | ~2MB static | ~80MB with node_modules |
| Memory at idle | ~3MB RSS | ~40MB RSS |
| Startup time | <10ms | ~500ms |
| Process supervision | Native, zero-cost | Needs pm2 or similar |
| Crash recovery | No GC pauses, predictable | Event loop can stall |
| Dependencies | Single binary, ship anywhere | Needs Node runtime installed |

The daemon's job is to be boring and reliable. Rust is perfect for boring and reliable.

## File Structure (as implemented)

```
nvidia-control-center/
├── apps/
│   ├── daemon/              # Rust always-on daemon
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── main.rs
│   │       ├── config.rs
│   │       ├── events.rs
│   │       ├── jsonrpc.rs
│   │       ├── process_manager.rs
│   │       ├── server.rs
│   │       ├── task_queue.rs
│   │       └── task_processor.rs
│   ├── desktop/             # Existing Electron app (rewired)
│   └── mobile/
├── packages/
│   ├── core/                # Extracted agent core (no Electron deps)
│   │   ├── package.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── event-bus.ts
│   │       ├── agent-session-tracker.ts
│   │       ├── emit-agent-progress.ts
│   │       ├── message-queue-service.ts
│   │       ├── jsonrpc.ts
│   │       └── types.ts
│   ├── shared/
│   └── mcp-whatsapp/
```
