# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ErsatzTV turns a media library (Plex, Jellyfin, Emby, or local files) into a simulated live-TV
experience: channels with schedules, an EPG, and IPTV/HDHomeRun-compatible streaming endpoints.
It's a .NET (net10.0) solution: an ASP.NET Core + Blazor Server web app, a separate scanner
worker process, and a large FFmpeg command-generation library for hardware-accelerated transcoding.

## Build & test commands

Requires the .NET 10 SDK (see `global.json`).

```bash
dotnet restore
dotnet build --configuration Release
dotnet test                                    # run the full test suite
dotnet test --filter "FullyQualifiedName~ClassName"   # run a single test class
dotnet test ErsatzTV.Core.Tests                # run one test project only
```

Tests use **NUnit** + **Shouldly** (not xUnit/FluentAssertions). Test projects mirror the main
projects: `ErsatzTV.Core.Tests`, `ErsatzTV.Infrastructure.Tests`, `ErsatzTV.FFmpeg.Tests`,
`ErsatzTV.Scanner.Tests`, `ErsatzTV.Tests` (Blazor page tests via bUnit).

CI (`.github/workflows/pr.yml`) builds on Linux/Windows/macOS and, for the Linux/Windows/macOS
test jobs, deletes the `ErsatzTV.Scanner` project reference from `ErsatzTV.csproj` before building
(`sed -i '/Scanner/d'`) — the scanner is normally copied into the main app's output as a
self-contained sibling executable at publish time, which CI skips for plain build/test runs.

### Code formatting

The repo uses ReSharper's command-line cleanup tool (`dotnet-jb`, restored via
`.config/dotnet-tools.json`) as the formatter, driven by `.editorconfig` and
`ErsatzTV.sln.DotSettings`:

```bash
dotnet tool restore
./scripts/cleanup-code.sh       # formats only files changed vs. HEAD (git status)
./scripts/cleanup-all-code.sh   # formats the entire solution
```

Run `cleanup-code.sh` before committing — CI does not auto-format for you.

### EF Core migrations

The app supports both SQLite and MySQL, each with its own migrations history in
`ErsatzTV.Infrastructure.Sqlite/Migrations` and `ErsatzTV.Infrastructure.MySql/Migrations`. Always
add migrations for **both** providers together using the helper script (never hand-run
`dotnet ef migrations add` for a single provider):

```bash
./scripts/add-migration.sh <MigrationName>
```

### Choosing a database provider locally

The provider is read from user-secrets (`Provider` = `Sqlite` or `MySql`, see `ErsatzTV/Provider.cs`):

```bash
./scripts/set-provider.sh Sqlite   # or MySql
```

## Architecture

### Process topology

- **`ErsatzTV`** — the main ASP.NET Core host. Serves the Blazor Server admin UI (`Pages/`,
  `Shared/`), REST/IPTV/HDHR/EPG HTTP endpoints (`Controllers/`), and the streaming pipeline.
  `Startup.cs` wires up dependency injection for nearly everything (it's large — ~900 lines —
  because every module below registers its handlers, repositories, and hosted background services
  here).
- **`ErsatzTV.Scanner`** — a *separate executable* the main app launches as a child process to scan
  media libraries (local, Plex, Jellyfin, Emby). It's a `System.CommandLine`-based CLI
  (`Worker.cs`/`Program.cs`) that takes a library id and the main process's base URL, does the scan,
  and reports results back over HTTP — keeping heavy/long-running scan work out of the main
  process. It has its own `Application`/`Core` split mirroring the main solution.
- **`ErsatzTV-macOS`** — a git submodule (native macOS wrapper app); not needed for normal backend
  development.

### Layering (CQRS via MediatR)

The core web app is split into four layers, each a separate project:

- **`ErsatzTV.Core`** — domain entities (`Domain/`), repository interfaces (`Interfaces/`), and
  provider-agnostic business logic (scheduling, FFmpeg command modeling, search, metadata, etc.).
  No EF Core / infrastructure dependencies.
- **`ErsatzTV.Application`** — MediatR request/handler pairs, one folder per feature area
  (`Movies/`, `Playouts/`, `Scheduling/`, `Streaming/`, `Plex/`, `Jellyfin/`, `Emby/`, etc.). Each
  feature typically has `Queries/`, `Commands/`, a `Mapper.cs`, and `*ViewModel.cs` records. This is
  the layer the UI and controllers actually call through `IMediator`.
- **`ErsatzTV.Infrastructure`** (+ `.Sqlite` / `.MySql` provider projects) — EF Core (`Data/`,
  including `TvContext`), repository implementations, and integrations with external systems
  (Plex/Jellyfin/Emby/Trakt/GitHub APIs, search indexing, image processing).
- **`ErsatzTV`** — Blazor UI, HTTP controllers, and hosted services; thin — delegates to
  `IMediator.Send(...)` for real work.

Follow the existing pattern for new features: define an `IRequest<TResult>` record under
`ErsatzTV.Application/<Feature>/{Queries,Commands}/`, implement `IRequestHandler<TRequest,TResult>`
next to it, and put any new persistence behind a repository interface in `ErsatzTV.Core.Interfaces`
with the implementation in `ErsatzTV.Infrastructure`.

Both `ErsatzTV.Application` and `ErsatzTV.Core` use global usings for **LanguageExt** (`Option<T>`,
`Either`, `Prelude` functions like `None`/`Some`) — expect `Option<T>` instead of nullable returns
throughout these layers, and `.Map`/`.Filter`/`.Bind`/`foreach` over `Option`/`List` values instead
of null checks.

Note the nullability split: most of `ErsatzTV.Core` has `<Nullable>disable</Nullable>`, but newer
domain code lives in the separate **`ErsatzTV.Core.Nullable`** project, which has
`<Nullable>enable</Nullable>` and shares the `ErsatzTV.Core` root namespace. Put new nullable-aware
Core code there rather than turning on NRT for the whole `ErsatzTV.Core` project.

### FFmpeg pipeline (`ErsatzTV.FFmpeg`)

A standalone library that models FFmpeg command construction as composable pipeline
steps/filters (`IPipelineStep`, `IPipelineFilterStep`, `FilterChain`) rather than string
concatenation. `Pipeline/` has one `*PipelineBuilder` per hardware accelerator (NVENC, QSV, VAAPI,
AMF, VideoToolbox, RKMPP, V4L2M2M) plus a `SoftwarePipelineBuilder`, all built from
`PipelineBuilderBase` and selected via `PipelineBuilderFactory` based on detected
`FFmpegCapabilities`. `Decoder/`, `Encoder/`, `Filter/`, `Format/`, `GlobalOption/`, `InputOption/`,
`OutputOption/` hold the individual composable pieces. `ErsatzTV.FFmpeg.Tests` snapshot-tests
generated command lines per hardware/codec combination — when changing pipeline behavior, check for
existing tests covering that accelerator before assuming none exist.

### Scheduling engine

`ErsatzTV.Core/Scheduling` and `ErsatzTV.Application/Scheduling`/`Playouts` implement channel
playout generation (deciding what plays when, applying fillers, shuffles, multi-collection
schedules, "block" schedules, etc.). This is one of the most intricate parts of the domain — read
the existing scheduler/collection-enumerator types before modifying playout logic, since behavior
depends on interacting playout modes.

### Multi-provider abstractions

Plex, Jellyfin, Emby, and Trakt each have parallel folders across `ErsatzTV.Core`,
`ErsatzTV.Application`, and `ErsatzTV.Infrastructure` (path replacement services, API clients,
scanners). When adding a feature that should work across sources, check whether analogous
Plex/Jellyfin/Emby implementations already exist and follow their shape rather than introducing a
new abstraction.

## Configuration notes

- User secrets (`UserSecretsId` in `ErsatzTV.csproj`) hold local dev config, notably the `Provider`
  setting (see `set-provider.sh` above).
- `FileSystemLayout.cs` (in `ErsatzTV.Core`) centralizes on-disk paths (config dir, cache, logs,
  transcode folder) — use it instead of hardcoding paths.
- Logging is Serilog with per-subsystem `LoggingLevelSwitch`es (scanning, scheduling, searching,
  streaming, http) configured in `Program.cs`, independently adjustable at runtime rather than via
  static minimum levels.
