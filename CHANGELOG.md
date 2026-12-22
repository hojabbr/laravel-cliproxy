# Changelog

Semantic Versioning. Below `1.0.0` a breaking change lands in a new minor, so pin with `^0.1` and read
this file before moving between minors.

## Unreleased

### Changed

- Supported and tested against CLIProxyAPI v8.1.x; both deploy examples start from v8.1.35.

## 0.1.1 - 2026-11-13

### Changed

- Supported and tested against CLIProxyAPI v8.0.x as well as v7.3.x; the deploy examples start from
  v8.0.20. From v8.0.20 the gateway carries document blocks on the `messages` protocol to an
  openai-compatibility upstream; it still drops the structured-output format there, so
  `chat-completions` remains the protocol that carries both everywhere.

### Fixed

- Images go through `chat/completions` with the image modality again under laravel/ai 1.3, which moved
  OpenRouter's images to an `images` endpoint the gateway does not serve; the image gateway now builds
  that request itself.

## 0.1.0 - 2026-09-26

### Added

- `cliproxy` laravel/ai provider: text over `chat-completions` (default) or `messages`, image generation
  over `chat/completions` with the image modality, documents sent as `file` parts on `chat-completions`,
  and a gateway 500 treated as a failover.
- `Ai\Concerns\CachesTrailingMessage`: a prompt-cache breakpoint that follows an agent loop on the
  `messages` protocol, opted into through provider options.
- Routing: `CliProxy::route()` and `CliProxy::routeTo()` answer a laravel/ai provider map, gateway first
  when it is switched on and serves the model, then the fallback.
- `Readiness`: `/v1/models`, cached; `CliProxy::isUp()`, `serves()`, `models()`.
- `Management`: client keys, credentials, quota providers and windows, config.
- Batches: create, retrieve, results, cancel and list, run as queued calls with retry, backoff, expiry,
  events and pruning.
- `cliproxy:status` and `cliproxy:probe`.
- `CliProxy::fake()`.
