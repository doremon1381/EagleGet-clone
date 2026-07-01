# CLAUDE.md

Guidance for working in this repository.

## What this project is

`eagleget-clone` is a **.NET 9 download manager / accelerator** modeled on EagleGet (and IDM-style tools). The differentiating engineering is the **segmented (multi-threaded) download engine** with resume; everything else is conventional application plumbing built around it.

Status: **greenfield**. No solution or source exists yet — only tooling (`.vscode/`, `.gitignore`) and `.claude/skills/` (C#/.NET coding standards). The design below is the agreed target; build toward it. Source of truth for the original idea: `draft.txt` and `segmented_parallel_download_engine.svg`.

## Subsystems (decomposition of EagleGet)

1. **Acceleration engine** — segmented downloads over HTTP/HTTPS/FTP, each connection pulling a byte range into one file. Pause/resume via HTTP `Range` requests. *This is the hard core — design it first.*
2. **Browser capture** — browser extension + native-messaging host that intercepts download clicks / media URLs and forwards them to the engine; also clipboard URL watching.
3. **Media grabber** — sniffs media streams (progressive MP4/FLV, HLS `.m3u8`), downloads segments, muxes into one file.
4. **Queue + scheduling** — concurrency-limited queues, scheduler (start/stop times, auto-shutdown), global/per-task speed limiting.
5. **Organization** — auto-categorize by file type, conflict-rename, checksum verification, optional AV-scan hook.
6. **Shell** — tray app, speed graphs, progress UI.

## Deployment shape

Split into a **background engine daemon + thin UI client** rather than one monolithic GUI. The daemon owns downloads so they survive the UI closing, and both the UI and the browser native-host talk to the same long-running engine.

- **Engine host**: .NET Worker Service (`BackgroundService`).
- **UI client**: Avalonia (cross-platform, recommended for a fresh build) or WPF (Windows-only).
- **IPC**: gRPC or SignalR over local socket / named pipe between UI ↔ engine; a tiny console exe is the browser native-messaging bridge that just forwards to the daemon.

Clean architecture, dependencies pointing inward — infrastructure and presentation depend on application and domain, never the reverse. The domain knows nothing about HTTP, SQLite, or UI.

## Target project structure

```
DownloadManager.sln
├─ src/
│  ├─ DM.Domain/          entities, value objects, enums, domain events, port interfaces
│  ├─ DM.Application/     commands, queries, handlers, DTOs, validators, abstractions
│  ├─ DM.Infrastructure/  engine, protocol handlers, EF Core, file system, throttling, scheduler
│  ├─ DM.Engine.Host/     Worker Service (BackgroundService) — the daemon
│  ├─ DM.Ipc/             gRPC/SignalR contracts shared by daemon + UI
│  ├─ DM.NativeHost/      browser native-messaging bridge (console exe)
│  └─ DM.Desktop/         Avalonia/WPF UI + tray
└─ tests/
   ├─ DM.Domain.Tests/
   ├─ DM.Application.Tests/
   └─ DM.Infrastructure.Tests/   engine tests against a local Kestrel server with Range support
```

## The download engine — required behavior

Lifecycle of one job:

1. **Probe** — `HEAD` (or `GET` with `Range: bytes=0-0`); read `Content-Length`, `Accept-Ranges: bytes`, and `ETag`/`Last-Modified` (resume fingerprint). No ranges or unknown size → degrade to single-stream, no parallelism, no resume.
2. **Plan segments** — never hardcode N. Use a strategy: target connection count capped per host, with a minimum segment size (don't split tiny files). Preallocate the output as a `.part` file.
3. **Write concurrently to one file** — do **not** give each worker its own `FileStream` with locking. Open one `SafeFileHandle` and use `RandomAccess.WriteAsync(handle, buffer, offset, ct)` — thread-safe for concurrent writes at distinct offsets. Download to `.part`, then atomically move to the final name on success.
4. **Throttle** — `System.Threading.RateLimiting` (`TokenBucketRateLimiter`), acquiring permits sized to each read, applied globally and optionally per-job. `SemaphoreSlim` caps total concurrent connections and connections-per-host.
5. **Checkpoint & resume** — persist each segment's offset periodically (every few hundred ms or N bytes, **not** every write). On resume, reload the segment table, re-probe, and confirm `ETag`/`Last-Modified` still matches; if changed server-side, discard and restart. Otherwise continue each segment from `Start + BytesDownloaded`.
6. **Pause/cancel/complete** — one `CancellationToken` per job drives pause and cancel. On completion, verify final size (and checksum if available), move temp → final, raise a `DownloadCompleted` domain event.

**Work-stealing / dynamic segmentation** is where the real speed comes from: when a worker finishes, instead of exiting it splits the largest remaining segment in half (Interlocked update to the original's end offset) and takes the second half. This keeps all connections saturated through the tail of the download.

**HLS (`.m3u8`)** is its own `IDownloadProtocolHandler`: parse the playlist, parallel-download the many small segments (reuses the same segment machinery), then mux — easiest path is shelling out to `ffmpeg`. The protocol-handler abstraction lets HTTP/FTP/HLS swap without the queue, scheduler, or UI knowing.

## Concrete tech choices (.NET 9)

- `HttpClient` backed by **one shared** `SocketsHttpHandler` for the whole app: set `PooledConnectionLifetime`, raise `MaxConnectionsPerServer`, enable `EnableMultipleHttp2Connections`. Never one handler per request.
- `System.Threading.Channels` for the job pipeline (queue = producer, engine workers = consumers).
- `IProgress<DownloadProgress>` or an `IObservable`/Channel to push progress to the UI without coupling the engine to it.
- **EF Core 9 + SQLite** for job metadata and the segment table (jobs and segments are simple aggregates).
- **MediatR** for command/query handlers; **FluentValidation** on commands.
- **gRPC** (or SignalR) for UI ↔ daemon.
- **Serilog** for logging; Options pattern for config; **Quartz.NET** only if the scheduler needs cron rules (`PeriodicTimer` suffices for simple cases).

## Conventions

- Follow the `.claude/skills/` C# guidance: modern C# (records, pattern matching, value objects, `Span<T>`/`Memory<T>`), performance-minded type design (seal classes, `readonly struct`), and the concurrency patterns (async for I/O, Channels for producer/consumer — avoid manual locks).
- Manage NuGet via the `package-management` skill (Central Package Management + `dotnet` CLI; never hand-edit XML).
- Keep the domain pure; push HTTP/SQLite/file-system/UI concerns to infrastructure and presentation.

## Open decisions

- **UI framework**: Avalonia vs WPF (affects `DM.Desktop` and whether the app is cross-platform).
- **Daemon/UI split from day one** vs. starting as a single GUI and extracting the engine later. The split costs IPC complexity up front but is what makes browser integration and "downloads survive the UI closing" clean — leaning toward the split.
