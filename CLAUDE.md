# CLAUDE.md

This file provides guidance for AI assistants (Claude Code) working in this repository.

## Project Overview

ErsatzTV turns a personal media library (Plex/Jellyfin/Emby/local files) into a
simulated live-TV / IPTV experience: EPG generation, channel scheduling, HW-accelerated
transcoding via ffmpeg, and HDHomeRun emulation. zlib licensed. Full user docs live
externally at ersatztv.org/docs — this repo has no in-repo docs/ beyond README.md,
CHANGELOG.md, and hdhr.md.

## Solution Structure

`ErsatzTV.sln` (14 projects), target framework `net10.0`, SDK pinned via `global.json`
(`10.0.0`, rollForward latestMinor):

- **ErsatzTV/** — main ASP.NET Core host (classic Startup.cs, not minimal hosting).
  Blazor Server UI (MudBlazor) under `Pages/*.razor`, MVC API controllers under
  `Controllers/`, OpenAPI docs via Scalar.
- **ErsatzTV.Core/** — domain entities (`Domain/`), repository interfaces
  (`Interfaces/Repositories`), and business logic (Scheduling, Metadata, Search,
  Streaming, Hdhr, Iptv, Health). No infra dependencies.
- **ErsatzTV.Core.Nullable/** — nullable-enabled subset of Core (in-progress migration).
- **ErsatzTV.Application/** — MediatR CQRS layer: ~40 feature folders, each with
  `Commands/` and `Queries/`.
- **ErsatzTV.Infrastructure/** — EF Core `DbContext` (`Data/TvContext.cs`), repository
  implementations (`Data/Repositories/`), Lucene.NET/Elasticsearch search, image
  processing, Refit clients for Plex/Jellyfin/Emby, Jint (scripted schedules), Scriban.
- **ErsatzTV.Infrastructure.Sqlite/** / **ErsatzTV.Infrastructure.MySql/** — pluggable
  EF Core providers, each with their own `Migrations/`.
- **ErsatzTV.FFmpeg/** — standalone library that builds ffmpeg CLI pipelines
  programmatically (NVENC/QSV/VAAPI/AMF/VideoToolbox HW-accel detection via
  `Hardware.Info`, execution via `CliWrap`). Not a NuGet ffmpeg wrapper.
- **ErsatzTV.Scanner/** — separate executable, run out-of-process, scans media libraries.
- Test projects (NUnit): `ErsatzTV.Core.Tests`, `ErsatzTV.FFmpeg.Tests`,
  `ErsatzTV.Infrastructure.Tests`, `ErsatzTV.Scanner.Tests`, `ErsatzTV.Tests`.
- **ErsatzTV-macOS/** — git submodule, separate macOS wrapper app, not part of the
  .NET build.
- `docker/` — Dockerfiles (amd64/arm64/arm32v7) and compose files (base/nvidia/vaapi).
- `scripts/` — helper scripts (migrations, code cleanup).
- `.config/dotnet-tools.json` — local tool manifest (JetBrains ReSharper CLI `jb`).

## Architecture

**CQRS via MediatR** (`ErsatzTV.Application`): each operation is a `record` command/query
implementing `IRequest<T>`, paired with a `...Handler : IRequestHandler<TCommand,TResult>`
in the same folder. Example: `Channels/Commands/CreateChannel.cs` +
`Channels/Commands/CreateChannelHandler.cs`. Blazor pages and API controllers dispatch
through `IMediator`. Registered in `ErsatzTV/Startup.cs` via
`AddMediatR(config => config.RegisterServicesFromAssemblyContaining<GetAllChannels>())`.
Notifications use `MediatR.Courier.DependencyInjection`.

**Functional error handling (LanguageExt)** — used pervasively, not incidentally:
- `Either<BaseError, T>` is the standard handler return type (success or domain error).
- `Option<T>` for optional/nullable lookups instead of null checks.
- `Validation<BaseError, T>` combined via `.Apply(...)` tuples for applicative
  validation of independent checks.
- Chain with `.Match()`, `.Map()`, `.Bind()`, `.MapT()` instead of imperative
  branching/try-catch.
- `BaseError` (in `ErsatzTV.Core`) is the canonical error type threaded through `Either`.

When writing or modifying handlers, follow this style rather than introducing
exceptions-for-control-flow or nullable reference imperative checks.

**Data access is a hybrid**: repository interfaces live in
`ErsatzTV.Core/Interfaces/Repositories`, implemented in
`ErsatzTV.Infrastructure/Data/Repositories/*.cs` (mixing EF Core and Dapper for
perf-critical queries). Many handlers bypass repositories entirely and use
`IDbContextFactory<TvContext>` directly for simple CRUD — both patterns are normal
in this codebase; prefer matching whatever the neighboring handlers in the same
feature folder already do.

**Scheduling/Playout** (the app's core feature) lives in `ErsatzTV.Core/Scheduling`
(plus `BlockScheduling`, `Engine`, `ScriptedScheduling`, `YamlScheduling` subfolders).
Central type: `PlayoutBuilder : IPlayoutBuilder`. Strategy variants:
`PlayoutModeSchedulerBase` subclasses (`...Duration`, `...Flood`, `...Multiple`, `...One`)
and collection enumerators (`ChronologicalMediaCollectionEnumerator`,
`ShuffledMediaCollectionEnumerator`, `RandomizedRotatingMediaCollectionEnumerator`,
`CustomOrderCollectionEnumerator`). Exposed via `ErsatzTV.Application/Playouts` and
`ErsatzTV.Application/ProgramSchedules`.

**Notable third-party libraries**: MediatR, LanguageExt.Core, Serilog, EF Core 9
(Sqlite/MySQL via Pomelo), Dapper, EFCore.BulkExtensions, Lucene.Net (+ optional
Elasticsearch), MudBlazor, FluentValidation, Refit (Plex/Jellyfin/Emby clients), Jint
(JS engine for scripted schedules), Scriban (templating), CliWrap, SkiaSharp/ImageSharp/
TagLibSharp (artwork/metadata), YamlDotNet.

## Build & Test

```bash
dotnet restore
dotnet build --configuration Release --no-restore
dotnet test --blame-hang-timeout "2m" --no-restore --verbosity normal
```

- Tests: NUnit 4 + Shouldly (assertions) + NSubstitute (mocking). Files named
  `*Tests.cs`, mirroring source namespaces, e.g.
  `ErsatzTV.Core.Tests/Domain/PlayoutItemTests.cs`. Use `[TestFixture]`/`[Test]` +
  `Shouldly` (`actual.ShouldBe(...)`), no arrange/act comments.
- CI (`.github/workflows/pr.yml`) additionally builds/tests on Windows, Linux
  (multi-RID: linux-x64/musl/arm/arm64), and macOS, and deletes the
  `ErsatzTV.Scanner` project reference before building on some legs — a CI-only
  workaround, do not replicate it locally.
- Publish (self-contained, single-file), used by `artifacts.yml`:
  `dotnet publish ErsatzTV/ErsatzTV.csproj --framework net10.0 --runtime <RID> -c Release -o publish -p:PublishSingleFile=true --self-contained true`
  (same pattern for `ErsatzTV.Scanner/ErsatzTV.Scanner.csproj`).
- Docker build: `docker/Dockerfile` (runtime base `ghcr.io/ersatztv/ersatztv-ffmpeg:7.1.1`,
  which bundles ffmpeg). No documented local (non-Docker) ffmpeg setup in-repo.

## Database / EF Core Migrations

DbContext: `ErsatzTV.Infrastructure/Data/TvContext.cs`. Two provider-specific migration
sets must be kept in sync (Sqlite and MySql). Use the provided script rather than
running `dotnet ef` by hand:

```bash
./scripts/add-migration.sh <MigrationName>
```

This runs `dotnet ef migrations add` twice — once per provider
(`ErsatzTV.Infrastructure.Sqlite`, `ErsatzTV.Infrastructure.MySql`), both against
`--context TvContext --startup-project ErsatzTV`. Requires the `dotnet-ef` tool.

## Code Style / Linting

- `.editorconfig` at repo root (plus per-project overrides) defines C#/.NET style and
  naming rules — 4-space indent, LF line endings.
- Code cleanup is done via JetBrains ReSharper CLI (`jb`), installed as a local dotnet
  tool (`.config/dotnet-tools.json`) and configured by `ErsatzTV.sln.DotSettings`:
  ```bash
  dotnet tool restore
  ./scripts/cleanup-code.sh       # cleans only files changed vs git status
  ./scripts/cleanup-all-code.sh   # cleans entire solution
  ```
- No StyleCop; no JS/frontend linting (there is no separate JS/npm frontend — UI is
  Blazor Server).

## Conventions for AI Assistants

- Match the MediatR command/handler pattern for any new read/write operation — don't
  introduce a different pattern (e.g. direct service classes) for what belongs in
  `ErsatzTV.Application`.
- Return `Either<BaseError, T>` / use `Option<T>` / `Validation<BaseError, T>` in new
  handler code rather than throwing exceptions for expected failure cases or using
  nullable + manual null checks.
- When adding an EF Core migration, always run `scripts/add-migration.sh` so Sqlite and
  MySql stay in sync — never hand-add a migration to only one provider project.
- Domain entities belong in `ErsatzTV.Core/Domain`; repository interfaces in
  `ErsatzTV.Core/Interfaces/Repositories`; repository implementations in
  `ErsatzTV.Infrastructure/Data/Repositories`.
- New tests go in the matching `*.Tests` project, named `<Type>Tests.cs`, using
  NUnit + Shouldly + NSubstitute, mirroring the source namespace/folder layout.
- The `ErsatzTV.Scanner` project reference removal in CI (`pr.yml`) is a CI-only
  quirk — don't "fix" it locally or assume Scanner isn't a real dependency.
- `ErsatzTV-macOS/` is a separate git submodule (different repo) — changes to the
  macOS wrapper app don't belong in commits to this repo.
