# CLAUDE.md

Guidance for agents working in this repository.

## Repo map

| Path | Purpose |
|------|---------|
| `src/Auth/Program.cs` | ASP.NET Core entry point: builder/service wiring, middleware pipeline, NLog setup. |
| `src/Auth/Controllers` | REST API controllers — `UsersController`, `RolesController`, `PermissionsController`, `ResourcesController`, `ActionsController`. |
| `src/Auth/Services` | Business logic behind the controllers (`UserService`, `RoleService`, `PermissionService`, `ResourceService`, `ActionService`) and their interfaces. |
| `src/Auth/Data` | `AuthDbContext`; repository contracts (`Data/Contracts`) and implementations (`Data/Repositiories`, sic); EF Core migrations (`Data/Migrations`). |
| `src/Auth/Models` | DTOs (`Models/Dto`), EF Core entities and fluent configurations (`Models/Entities`, `Models/Entities/Configurations`), hand-written entity/DTO mappers and their `IEntityMapper` adapters (`Models/Mappings`), options classes (`Models/Config`). |
| `src/Auth/Common` | Cross-cutting concerns: paging/query-filter abstractions (`Common/Data`), domain exceptions plus the global exception middleware (`Common/Exceptions`), model-validation filters (`Common/Filters`), extension methods (`Common/Extensions`), display-name helpers (`Common/Helpers`), shared DTO/entity base types (`Common/Models`), query/paging mappers (`Common/Mappings`), and the generic `CrudService<TEntity, TResponseDto, TDetailResponseDto>` base plus its `IEntityMapper` abstraction (`Common/Services`). |
| `src/Auth/Properties/launchSettings.json` | Local `dotnet run` launch profiles. |
| `docker/` | Files copied into the runtime image: `entry.sh` (container entrypoint), `update-cacerts.sh`, `static-functions`. |
| `Dockerfile` | Multi-stage build (Alpine-based .NET 9 SDK/ASP.NET images) producing the `ilm/auth` runtime image. |
| `deploy/charts/auth-service` | Helm chart of the service, published as `oci://hub.omnitrustregistry.com/ilm-helm/auth-service`. Its helm-unittest suites are in `tests/` inside the chart. |
| `tests/compose.yaml` | PostgreSQL for the install test of the chart. |

`Auth.sln` includes `tests/Auth.Tests/Auth.Tests.csproj`, targeting .NET 9 with xUnit and the OpenCover collector. Service, repository, controller, mapping and certificate-trust tests live there.

Client certificate validation preserves the existing .NET System trust store and deployment CA mounts. Requests carry `certificateContent` and an optional bounded `certificateChain`; candidates enter ExtraStore only and cannot become anchors. Leaf-only requests retain the legacy BCL loader, including Base64-wrapped PEM. Authentication still resolves an enabled registered leaf identity and its profile. Trust refresh follows the runtime's existing behavior; Core retains its existing authentication cache.

## Commands

- Restore: `dotnet restore`
- Build: `dotnet build --no-restore`
- Test and coverage: `dotnet test --no-build --collect:"XPlat Code Coverage;Format=opencover" --results-directory ./coverage`
- Docker image: `docker build -f Dockerfile -t ilm/auth .`
- Chart: `helm dependency build deploy/charts/auth-service`, then `helm lint deploy/charts/auth-service` and, with the helm-unittest plugin, `helm unittest deploy/charts/auth-service`

Run restore, build and the full test suite from the repo root before considering a change done. Preserve the existing `coverage/**/coverage.opencover.xml` report path and migrations-only production coverage exclusion.

## Conventions

New dependencies must be compatible with Apache-2.0 and permitted by the CNCF third-party license policy; verify new transitives and preserve notices.

- Every third-party GitHub Action reference is pinned to a full commit SHA
  with the human-readable version as a trailing comment, e.g.
  `owner/action@<full-sha> # vX.Y.Z`. Never reference a third-party action
  by a mutable tag or branch. Org-internal `OmniTrustILM/.github` reusable
  workflows and actions (`containers-test.yml`, `containers-build-and-push.yml`,
  `charts-test.yml`, `charts-publish.yml`, `sonar.yml`, `sonar-inputs`) are the deliberate exception: they stay on
  `@main` (org-controlled).
- Commit messages are one plain, descriptive sentence. No co-author
  trailers and no mention of AI assistance or tooling.
- Don't leave short, all-caps stand-in markers (TODO/FIXME) in code or
  comments to flag unfinished work. Either finish the work in the same
  change, or track it as an issue and reference the issue number in prose.

## Quality gates

- **SonarCloud** — project key `OmniTrustILM-auth`, organization `ilm`.
  `sonar.yml` calls the shared workflow `OmniTrustILM/.github/.github/workflows/sonar.yml`
  with `scanner: dotnet` after each successful `check_pr.yml` run, for pull
  requests (forks included) and pushes to `main`. The shared workflow builds
  the code itself; `check_pr.yml` only hands over the coverage reports.
  - The project key and the .NET version are inputs in `sonar.yml`.
  - Coverage exclusions live in `SonarQube.Analysis.xml`. SonarScanner for
    .NET does **not** read `sonar-project.properties`. The shared workflow
    sets the host URL and the coverage-report path itself, and these win over
    the file. Add a per-project exclusion via the `SonarQubeExclude` MSBuild
    property on that project when one is ever needed.
  - **Quality gate configuration, quality profiles, and the "new code"
    definition** live entirely in the SonarCloud UI, not in this repo.
- **CodeQL** (`codeql.yml`) — Advanced-shape matrix over `actions` and
  `csharp`, both with `build-mode: none`, plus a weekly schedule.
- **Container security** — the shared `containers-test.yml` /
  `containers-build-and-push.yml` reusable workflows own the Trivy policy
  (org-default config); this repo no longer carries a local
  `config/trivy.yaml` override.

## Local-only paths

These may exist in a checkout but must never be committed:

- `.superpowers/` — already present in this checkout; self-excluded from
  git via a nested `.gitignore`.
- `docs/superpowers/` — same purpose, reserved for the same convention used
  in other OmniTrustILM repos (not currently present in this checkout).

Check `git status --ignored` before staging and make sure none of these are
included.
