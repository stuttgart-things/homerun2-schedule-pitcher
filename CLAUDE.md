# CLAUDE.md

## Project

homerun2-schedule-pitcher — homerun2 pitcher that runs scheduled checks (token & certificate expiry, probes) and user-defined reminders, and pitches the results into homerun2

## Status

MVP in progress. The design lives in issue #1; implement against it and keep
it updated when decisions change. Done: scheduler core (#8) with profile
loader, `github-token-expiry` and `tls-endpoint` checks, state machine,
omni-pitcher delivery (`grafana` / `generic`), `/api/checks`; Redis store with
history and locks (#10); findings ingest with office-hours delivery and
acknowledge (#14); check results as findings and agent mode (#16): agents on
the clusters run checks and send results to the central `POST /findings`.
Label-based discovery of token Secrets (#18); CI workflows, Dagger
integration test and KCL module for central + agent (#20); web UI (#22);
check type `vault-token-ttl` (#26); check type `scheduled-run` (#52); check
type `k8s-resource` (#64, `minAge` kept as `BadSince` in the check state,
passed in through `checks.PriorChecker`).
Next (MVP 2 in #1): reminders, deployment on platform. The
instance runs on platform and uses the homerun2 `redis-stack`. The Dagger module in
`.dagger/homerun2-schedule-pitcher/` runs unit tests and an integration test against Redis
(`build-and-test-binary`).

## Layout

- `main.go`: `serve` (scheduler + HTTP) and `run` (one pass, `--dry-run`)
- `internal/profile`: `SchedulePitcherProfile` types, defaults, validation
- `internal/checks`: one file per check type, `Result` / error = could not check
- `internal/state`: bands and the pitch decision (pure, unit-tested)
- `internal/scheduler`: cron, locks, runs checks, pitches, stores state
- `internal/pitcher`: rendering and delivery (HTTP grafana/generic, file, stdout)
- `internal/store`: `Store` interface, `Memory` (no-Redis mode), `Redis`; one
  contract test runs against both (miniredis)
- `internal/findings`: `POST /findings` model and `Apply` (pure), `Build` of
  office-hours messages (pure), `Service` (ingest, ack, hourly `Tick`), stores
- `internal/report`: check results -> findings (`FromStatuses`), senders to
  the local findings service (central) or a central `/findings` (agent)
- `kcl/`: manifests, `config.mode: central | agent`; `tests/kcl-*-profile.yaml`
- `internal/ui`: web UI, `html/template` from `templates/` (embedded),
  login with `AUTH_TOKEN` and a signed cookie, no JavaScript beyond the
  `hr-embedded` line; colours on the homerun2 `--hr-*` tokens (a
  `:where(:root)` copy in `layout.html`, the portal's
  `/static/homerun2-tokens.css` linked when `X-Forwarded-Prefix` is set),
  compact header under `html.hr-embedded` in the portal's iframe
- `internal/ui/fragments.go`: homerun2-portal fragment, public
  `/ui/manifest.json` and `/ui/fragment/findings` (bare HTML in the portal's
  `hr-*` classes, URLs under `BASE_PATH`); the fragment needs the session and
  answers 200 with a login hint without one, never a redirect
- `internal/ui/forwarded.go`: opt-in login through sthings-portal
  (`AUTH_TRUST_FORWARDED_USER`, `AUTH_FORWARDED_GROUPS`, #62):
  `X-Forwarded-User` counts as the session in the UI and the fragment, a
  forwarded user outside the groups gets 403; `/api/*` and `POST /findings`
  never read the header; the KCL HTTPRoute removes it
- `internal/discovery`: labelled Secrets -> checks, `Loop` syncs them into
  the scheduler (`Scheduler.Sync`); tests use the client-go fake clientset

## Tech Stack

- **Language**: Go 1.26+
- **HTTP**: stdlib `net/http` (no framework)
- **Delivery**: HTTP to omni-pitcher; `homerun-library/v4` for the message model
- **Build**: ko (`.ko.yaml`), no Dockerfile
- **CI**: Dagger modules (`.dagger/homerun2-schedule-pitcher/main.go`), Taskfile
- **Infra**: GitHub Actions, semantic-release, renovate

## Git Workflow

**Branch-per-issue with PR and merge.**

### Branch naming

- `fix/<issue-number>-<short-description>` for bugs
- `feat/<issue-number>-<short-description>` for features
- `test/<issue-number>-<short-description>` for test-only changes

### Commit messages

- Use conventional commits: `fix:`, `feat:`, `test:`, `chore:`, `docs:`
- End with `Co-Authored-By: Claude <model> <noreply@anthropic.com>` when Claude authored
- Include `Closes #<issue-number>` to auto-close issues

## Code Conventions

- No Dockerfile — use ko for image builds
- Config via environment variables, loaded once at startup
- Tests: `go test ./...` — unit tests must not require Redis

## Testing

```bash
go test ./...
task build-test-binary
task lint
task build-scan-image-ko
```

## BASE_PATH (homerun2-portal)

`BASE_PATH` (e.g. `/schedule`) serves the UI under the prefix: homerun2-portal forwards `/schedule/...` unchanged and shows the page in an iframe on its own origin. `handlers.Mount` strips the prefix; the API, `POST /findings` (agents), `/health`, `/ready` and `/metrics` stay at the root, `/` and `/ui/...` redirect under the prefix. Every URL a page hands out goes through `{{base}}` (templates) or `UI.path` (redirects); the session cookie's Path is the prefix. Pages allow framing from the same origin only, and the same-origin check also accepts `X-Forwarded-Host` (set by the portal's proxy).
