# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update the dashboard's Astro React integration to 7.1.11.
- Update the documentation site to Astro 7.5.3 and the GitHub release action to 3.1.1.

## [0.8.12] - 2026-12-28

### Changed

- Update the dashboard's Astro React integration and tooltip components.
- Update Astro for the documentation site and refresh the Pages and release actions.

## [0.8.11] - 2026-12-21

### Changed

- Update the dashboard's YAML parser to js-yaml 5.5.0.

### Fixed

- Restore automatic service descriptions by fetching the selfh.st directory from its source repository.

## [0.8.10] - 2026-10-29

### Security

- Update the fast-uri override to 4.2.3 and brace-expansion to 5.0.12 to fix URI parsing and denial-of-service vulnerabilities in production dependencies.

## [0.8.9] - 2026-10-29

### Security

- Update Fastify to 5.12.7, including upstream security fixes.

### Changed

- Update dashboard dependencies to Astro 7.4.2 and React / React DOM 19.3.1.
- Update documentation to Astro 7.4.2 and Starlight 0.42.7.
- Update Got to 16.1.0, shadcn to 4.22.1, and the Docker login action to 4.7.0.

## [0.8.8] - 2026-10-25

### Changed

- Update dashboard dependencies: Astro 7.3.8, Radix UI React Slot 1.5.0, TanStack Virtual Core 3.19.0, and Lucide React 1.55.0.
- Update documentation to Astro 7.4.0 and Starlight 0.42.6.
- Update Prettier to 3.9.10 and the Node.js setup action to 7.1.0.

### Fixed

- Keep dashboard virtualizer types aligned with the React adapter when TanStack Virtual dependencies update independently.

## [0.8.7] - 2026-10-11

### Changed

- Make historical metric backfill opt-in through `ENABLE_METRIC_BACKFILL=true`, disabled by default while normal polling continues.
- Speed up uptime history recovery by processing successful pages without a fixed delay, while retaining bounded batches and retry backoff.
- Increase Gatus history pages to 500 observations and share bulk history responses across endpoints, with bounded responses and smaller-page fallback.
- Prioritize history recovery for open metric tooltips and modals, resuming background recovery when views close.

## [0.8.6] - 2026-10-11

### Added

- Recover missed uptime history through a provider-agnostic, paced background queue with persistent SQLite checkpoints and bounded pages. Gatus uptime opts in through metric pagination metadata.
- Show history recovery state in metrics tooltips and live uptime chart modals without hiding saved history.
- Separate uptime persistence from HTTP pagination with opaque recovery checkpoints, and support bounded Socket.IO uptime extraction for future provider integrations.

## [0.8.5] - 2026-10-11

### Changed

- Keep background uptime history in SQLite instead of retaining raw observations in memory, load chart summaries on demand, and use indexed uptime pruning.
- Aggregate in-memory uptime chart buckets in a single pass and skip live chart calculations when metrics have no realtime subscribers.
- Serialize discovery refreshes, ignore non-status Docker events, and share concurrent Docker discovery requests.
- Reuse metric catalog parsing across services, limit concurrent jq processes, and use indexed resource and numeric history pruning.
- Release removed metric sessions and network counters, defer optional metric parsers, and discard inactive browser chart history and stale WebSocket messages.
- Reuse the browser search index and avoid dashboard rerenders for unchanged container statuses.
- Check resource visibility once per chart response, share unrestricted cached histories, and index card lookups for metric subscriptions.
- Send full numeric chart histories on subscription and reconnect, then deliver incremental samples with retention-safe merging and compatibility for older clients.
- Simplify metric collection and source resolution, reuse shared validation, and centralize runtime limits and timing constants.

### Fixed

- Prevent overdue metric timers from busy-looping while a slow collection is still running.
- Keep SQLite test cleanup out of browser-environment tests to restore CI compatibility.

## [0.8.4] - 2026-10-10

### Added

- Support light and dark icon variants in YAML, with a single variant used in both themes.

## [0.8.3] - 2026-10-10

### Fixed

- Center placeholder initials within service icons.

### Changed

- Update dashboard rendering dependencies to React 19.3.

## [0.8.2] - 2026-09-24

### Changed

- Update Fastify WebSocket support.

## [0.8.1] - 2026-09-21

### Fixed

- Authenticate Jellyfin metrics with the Jellyfin 12 authorization header.

## [0.8.0] - 2026-09-21

### Added

- Add Jellyfin library metrics for active streams and media counts.

### Changed

- Update Fastify, js-yaml, Framer Motion, Astro React, Fallow, and documentation Astro dependencies.

## [0.7.4] - 2026-09-14

### Fixed

- Prevent service icon glimmers from starting on metric and information controls while allowing active glimmers to finish.

## [0.7.3] - 2026-09-13

### Fixed

- Show Docker health status in service badges when available.

## [0.7.2] - 2026-09-12

### Fixed

- Use selfh.st and Dashboard Icons variants only when the base icon lacks contrast.

## [0.7.1] - 2026-09-12

### Added

- Add Dashboard Icons for explicit `dashboard:<slug>` references and automatic matching.
- Support Homepage icon URLs and bare Dashboard Icons names when Homepage label fallback is enabled.

### Fixed

- Prevent Dashmark from discovering itself as a card.

## [0.7.0] - 2026-09-11

### Added

- Add opt-in Homepage Docker-label fallbacks with `HOMEPAGE_LABEL_FALLBACK=true`.

## [0.6.14] - 2026-09-06

### Fixed

- Fade out touch glimmers during drag gestures while allowing taps to complete their sweep.

## [0.6.13] - 2026-09-06

### Fixed

- Load service icons eagerly and prevent glimmers from reversing when hover or touch active state ends.

## [0.6.12] - 2026-09-06

### Fixed

- Restore Gatus uptime collection by parsing the current statuses response format without unsupported pagination.

## [0.6.11] - 2026-09-06

### Fixed

- Complete touch-triggered service icon glimmers after the active state ends.
- Keep uptime tooltip timestamps on one line and use 24-hour time.
- Assign host badge colors deterministically so they remain stable across restarts.

## [0.6.10] - 2026-09-06

### Changed

- Render service icon frames and glimmers with a consistent SVG squircle across browsers.

## [0.6.9] - 2026-09-06

### Fixed

- Size service icon frames relative to their card content height.
- Use configured selfh.st icon references when matching automatic descriptions.

## [0.6.8] - 2026-09-05

### Fixed

- Restore Gatus uptime metric collection after paginating its initial history import.

## [0.6.7] - 2026-09-05

### Fixed

- Paginate the initial Gatus uptime-history import so each request remains below Dashmark's metric response-size limit.

## [0.6.6] - 2026-09-03

### Changed

- Update application, documentation, and GitHub Actions dependencies.
- Build documentation in pull request CI and reuse generated demo assets during CI builds.

### Fixed

- Keep the theme toggle revealed while switching modes and improve keyboard-focus behavior.
- Pass the configured locale to demo client islands during prerendering.
- Override the vulnerable transitive `fast-uri` dependency with version 4.1.3.

## [0.6.5] - 2026-09-02

### Fixed

- Let touch-triggered service icon glimmers complete after touch-up without changing navigation timing.

## [0.6.3] - 2026-09-02

### Fixed

- Start service icon glimmers when a touch tap begins, before navigation changes the page.

## [0.6.2] - 2026-09-02

### Fixed

- Dismiss the uptime graph tooltip when its selected bar is tapped again on touch devices.

## [0.6.1] - 2026-09-02

### Changed

- Refactor dashboard, metrics, configuration, Docker, and realtime internals to improve maintainability without changing behavior.

## [0.6.0] - 2026-09-02

### Added

- Add dashboard translations for Arabic, Chinese, Dutch, French, German, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Russian, Spanish, Turkish, and Ukrainian, with Arabic right-to-left layout support.
- Add localized labels for bundled library metrics.

### Changed

- Update dashboard, documentation, and workflow dependencies.

## [0.5.1] - 2026-09-01

### Fixed

- Keep uptime metrics loading until their first observation is available.

## [0.5.0] - 2026-09-01

### Changed

- Replace dashboard HTTP polling with server-owned realtime collection over authenticated WebSockets.
- Host the Astro application and realtime WebSocket endpoint with Fastify.
- Reuse per-card realtime snapshots across subscribers and discard stale in-memory metric state when cards disappear.
- Cache selfh.st icons locally on demand for the lifetime of a running container, clearing the cache at startup and removing icons when their services disappear.
- Publish Docker images for both Linux amd64 and arm64 hosts.
- Remove the HTTP status and metrics snapshot routes.

### Fixed

- Accept same-origin realtime WebSocket upgrades through standards-compliant TLS-terminating reverse proxies.
- Restore range-appropriate uptime graph density for 24-hour, 7-day, and 30-day views.
- Show metrics as unavailable, rather than stale or indefinitely loading, after realtime reconnect retries are exhausted.
- Provide higher-resolution standard and maskable PWA icons for Android launch screens.
- Serialize custom metric requests to each metric-source origin to prevent cards from overloading a shared provider.
- Persist uptime history, using bootstrap queries only when no retained card and metric history exists.
- Include the CrowdSec Web UI LAPI status metric in the bundled catalog.
- Refresh Docker discovery from container events rather than periodic status polling.

## [0.4.10] - 2026-08-29

### Changed

- Remove gradients from modal dialogs.
- Add space between uptime graph buckets and their tooltips.

### Fixed

- Keep live chart value labels clear of x-axis labels.

## [0.4.9] - 2026-08-29

### Fixed

- Restore hover and keyboard tooltips for uptime history buckets.

## [0.4.8] - 2026-08-29

### Performance

- Reduce masonry layout measurement work during initial dashboard rendering.

## [0.4.7] - 2026-08-29

### Fixed

- Prevent service icons from being clipped by the squircle mask.

### Changed

- Refresh dashboard screenshots.

## [0.4.6] - 2026-08-29

### Changed

- Misc visual improvements.

## [0.4.5] - 2026-08-28

### Fixed

- Use a pointer cursor for card description buttons.

## [0.4.4] - 2026-08-28

### Changed

- Bundle server dependencies into the application build, reducing the production image dependency footprint.
- Use Alpine's Node runtime package instead of the larger Node base image.
- Precompute selfh.st icon contrast during the build instead of processing icons at runtime.
- Run custom metric jq extractors with the image's system jq executable instead of the `node-jq` dependency.

## [0.4.3] - 2026-08-28

### Fixed

- Dismiss selected uptime heartbeat tooltips when their bucket loses focus.

## [0.4.2] - 2026-08-28

### Fixed

- Retain provider-supplied uptime history for 30 days, independently of resource metric history.
- Keep selected uptime heartbeat tooltips open on touch devices.

## [0.4.1] - 2026-08-28

### Changed

- Render metrics panels in configured order, including built-in resource, library, and custom metrics.
- Support selecting full-history chart values by tap on touch devices.
- Move the uptime history period selector into the dialog header.
- Load full-history metric charts on demand instead of with the dashboard.

### Fixed

- Keep the uptime history graph visible until its dialog close animation completes.
- Prevent the metrics popover from flashing closed when opening a full-history chart.
- Show configured metric labels while metrics are loading, even when their request source is unresolved.
- Prime counter-based metric rates after one second instead of waiting for the normal polling interval.

## [0.4.0] - 2026-08-27

### Added

- Add provider-neutral uptime metrics that normalize timestamped observations with jq and retain recent observations across collection failures.
- Add a Gatus uptime metric configured with raw `group` and `name` inputs.
- Add heartbeat uptime graphs and a range-selectable uptime history dialog to metric tooltips.
- Add declarative provider URL transforms for named URL-component parameters, including trim, lowercase, and literal replacement operations.
- Add a searchable, filterable, and expandable Metric library page generated from `metrics/LIBRARY.md`.

### Changed

- **Breaking:** unify Docker resource, library, and custom metric selection under `metrics.entries`. Use `cpu`, `memory`, and `network` as built-in entry keys; omit metrics configuration to retain the default Docker resource metrics. Remove the YAML `metrics.container` field. Set `dashmark.metrics: none` or `metrics: none` to hide all metrics for one card.
- **Breaking:** replace `dashmark.api_url`, `metrics.api_url`, and the `{api_url}` metric placeholder with provider-scoped `dashmark.metrics_source.<provider>` labels, `metrics.sources.<provider>` mappings, and `{metric_source}`. A metric provider without a configured source uses the card URL.
- Render configured custom and uptime metrics in their configured order.
- Rename the resource metrics client and API surface to metrics; retain `/api/resources` as a compatibility alias.
- Round uptime tooltip response times to two decimal places.

### Fixed

- Wait for an uptime observation before displaying a new heartbeat period.

## [0.3.8-alpha.3] - 2026-08-27

### Added

- Add declarative provider URL transforms for named URL-component parameters, including trim, lowercase, and literal replacement operations.
- Add a searchable, filterable, and expandable Metric library page generated from `metrics/LIBRARY.md`.

### Changed

- **Breaking:** replace the Gatus uptime metric's `endpoint_key` input with raw `group` and `name` inputs. Dashmark now derives Gatus's normalized endpoint key using the provider definition.
- Round uptime tooltip response times to two decimal places.

## [0.3.8-alpha.2] - 2026-08-27

### Changed

- **Breaking:** replace `dashmark.api_url`, `metrics.api_url`, and the `{api_url}` metric placeholder with provider-scoped `dashmark.metrics_source.<provider>` labels, `metrics.sources.<provider>` mappings, and `{metric_source}`. A metric provider without a configured source uses the card URL.

## [0.3.8-alpha.1] - 2026-08-27

### Added

- Add provider-neutral uptime metrics that normalize timestamped observations with jq and retain recent observations across collection failures.
- Add a Gatus uptime metric definition with an endpoint-key input.
- Add heartbeat uptime graphs and a range-selectable uptime history dialog to metric tooltips.

### Changed

- **Breaking:** unify Docker resource, library, and custom metric selection under `metrics.entries`. Use `cpu`, `memory`, and `network` as built-in entry keys; omit metrics configuration to retain the default Docker resource metrics. Remove the YAML `metrics.container` field. Set `dashmark.metrics: none` or `metrics: none` to hide all metrics for one card.
- Render configured custom and uptime metrics in their configured order.
- Rename the resource metrics client and API surface to metrics; retain `/api/resources` as a compatibility alias.

## [0.3.6] - 2026-08-27

### Changed

- Move the About dialog trigger to the dashboard header.

### Removed

- Remove the no-op `dashmark.metric_providers` Docker label.

## [0.3.5] - 2026-08-27

### Changed

- **Breaking:** replace `service.metrics.catalog` and `service.metrics.local` with `service.metrics.entries`. Use `provider/metric` keys for library metrics and plain keys for custom metrics. Rename `service.metrics.source_url` to `service.metrics.api_url`, `dashmark.metrics_url` to `dashmark.api_url`, and `{metrics_url}` to `{api_url}`.

## [0.3.4] - 2026-08-26

### Fixed

- Parse fractional seconds in Authentik session expiry timestamps for the logged-in users metric.

## [0.3.3] - 2026-08-26

### Changed

- Allow shared caches to reuse status and resource API responses for up to five seconds based on their polling interval, when their group, username, email, and dashboard-token headers match.

### Removed

- Remove the Jellyfin catalog metrics.

## [0.3.2] - 2026-08-26

### Changed

- Allow catalog metric selections without options to omit their empty `{}` mapping.
- Add bounded JSON pagination for catalog metrics.

### Added

- Add an Authentik catalog metric for unique users with unexpired sessions.

## [0.3.1] - 2026-08-26

### Added

- Add styled scrolling and directional edge fades for metric tooltips with more than four rows.

### Changed

- Show a loading state for counter-based rate metrics until a second sample can calculate their rate.

## [0.3.0] - 2026-08-26

### Added

- Add CrowdSec Web UI alert and active-decision catalog metrics.
- Add Jellyfin, Paperless, NZBGet, Prowlarr, and Seerr catalog metrics available in Homepage.
- Generate a metrics catalog that lists required inputs and credential options from catalog definitions.
- Map state metric values to custom badge text with `state_labels`, falling back to the raw value with underscores humanized.
- Map state metric values to badge colors with `state_colors`.
- Add Zerobyte backup health catalog metric aggregating all enabled backup schedules.
- Aggregate numeric catalog metrics across discovered provider resources with `for_each`.
- Add Plex movie, show, and album catalog metrics.
- Add starter custom metrics for popular monitoring, media, and download services, including grouped charts.
- Bind catalog metrics to private local sources and apply numeric transforms after extraction.
- Add generic Socket.IO custom metrics with handshake auth, login, and request acknowledgements.
- Add HTTP Basic authentication for custom metric sources and OPNsense CPU, active-memory, and WAN catalog metrics.
- Add catalog metrics for Home Assistant, Paperless-ngx, Authentik, Bazarr, CrowdSec, NZBGet, Plex, Prowlarr, and Seerr.
- Add generic URL-component parameters for reusable catalog metrics, including Home Assistant entity state.
- Add plain-text extraction and JSON-body parameters for reusable catalog metrics.
- Disclose AI-assisted development in the README.
- Add an About dialog from the Dashmark logo with version, update, GitHub, and Buy Me a Coffee links.
- Group compatible custom metrics into multi-series charts with `chart_group`.
- Expose semantic CSS hooks for metric tooltips and charts, plus separate chart color variables.
- Let numeric custom metrics choose a step, line, area, or no history chart.
- Show selected custom metrics alongside built-in loading rows.
- Store resource metric history in SQLite and display live ticker charts in resource tooltips.
- Configure custom numeric and text metrics from JSON or Prometheus sources.

### Changed

- Use Inter as the dashboard font.
- Align resource-tooltip refreshes with each card's metric collection interval.
- Let selected catalog metrics try anonymous access before resolving optional credentials after HTTP 401 or 403.
- Show Docker host badges when multiple Docker hosts or a standalone host badge are configured; implicit hosts use `host`.
- Introduce the canonical `service.metrics` mapping with `source_url`, `collection`, `container`, `charts`, `catalog`, and `local`; `collection.interval` and `collection.retention` use duration strings.
- Add `shared_metric_sources` for local metrics that use the same HTTP API connection across cards.
- Group related Plex and Bazarr metrics in shared history charts, graph AdGuard latency as a line, and retain Paperless document history.
- Rename the OPNsense active-memory metric to Memory.
- Render state metric badges with the shadcn badge pill, truncating long labels instead of clipping.
- Persist error toasts until dismissed, with a close button and a two-second debounce, matching the server-disconnect toast.
- Center the About dialog header.
- Split metric override parsing into focused helpers for catalog merging and chart-group validation.
- **Breaking:** consolidate user-mounted files under `/data`. The default configuration file is now `/data/config.yml`, custom icons are read from `/data/icons`, and custom stylesheets can be mounted at `/data/custom.css`. Update existing `/app/config.yml` and `/app/icons` mounts or set the corresponding path overrides.
- **Breaking:** rename `SHOW_RESOURCE_USAGE` and `RESOURCE_USAGE_ACCESS` to `SHOW_METRICS` and `METRICS_ACCESS`.
- **Breaking:** rename the `dashmark.stats` Docker label to `dashmark.metrics`.
- **Breaking:** replace the YAML `stats` field with `metrics.container`.
- **Breaking:** reject unknown or removed YAML keys instead of ignoring them.
- **Breaking:** reserve the top-level YAML `settings` key for dashboard configuration; rename any service with that name.
- **Breaking:** limit `/demo` to the GitHub Pages build; self-hosted deployments now return `404` for that route.
- **Breaking:** make `GET /api/resources` serve the latest background-collected sample. API clients must handle `resource: null` and `pending: true` before the first sample is available.
- Restrict individual metrics with YAML `visible_to` fields or `dashmark.metrics_access.<metric>` labels, where dots in the label suffix represent metric-key slashes.
- Allow dashboard settings in the YAML `settings` mapping. YAML values override environment variables, including `port`, and `auth_token` supports environment-variable or secret-file references; `CONFIG_FILE` remains environment-only.
- Collect live metrics only in the background and serve tooltip data from the latest collected sample.
- Preserve metric labels while showing per-row loading and unavailable states.
- Show memory usage as a percentage, with bytes and percentage in chart hover details.
- Render area charts with linear, series-color gradients.
- Remove unused chart, dialog, and progress component APIs.
- Simplify custom metric validation and collection paths.

### Fixed

- Show the latest stable release version in the GitHub Pages demo.
- Restore host badges in the GitHub Pages demo.
- Skip development-only lifecycle scripts while installing production Docker image dependencies.
- Anchor nonnegative metric charts at zero and keep overlapping live-value labels within the chart bounds.
- Authenticate AdGuard Home catalog metric requests with its login session.
- Keep zero-valued metric charts anchored at zero and display distinct axis tick labels.
- Stop error toasts from dismissing themselves and repeating while errors flap between polls.
- Silence an error toast for the rest of the session once dismissed; server-disconnect toasts re-arm after recovery.
- Put the container name in the error toast title with the metric and reason beneath.
- Report zero speed for qBittorrent when no torrents exist.
- Read Plex library counts from `MediaContainer.size`, falling back to `totalSize`.
- Authenticate Seerr requests with `X-Api-Key` instead of the rejected Bearer header.
- Bind all catalog metric sources to the `{metrics_url}` base so `dashmark.metrics_url` can redirect collection to a private API base behind authenticated reverse proxies.
- Mock icon resolution in Docker unit tests to avoid external selfh.st requests in CI.
- Close mock Docker server connections during test teardown to prevent CI timeouts.
- Prevent metric chart Y-axes from displaying `NaN` for padded network-rate domains.
- Render chart data with the metric dialog instead of deferring it after the dialog opens.
- Keep network metrics loading until Docker has enough samples to calculate a rate.
- Keep open custom metric charts on their own history instead of replacing them with resource samples.
- Begin metric collection when the server starts and prune expired rows during collection.

## [0.3.0-alpha.20] - 2026-08-26

### Fixed

- Skip development-only lifecycle scripts while installing production Docker image dependencies.

## [0.3.0-alpha.19] - 2026-08-26

### Added

- Add CrowdSec Web UI alert and active-decision catalog metrics.

### Changed

- Let selected catalog metrics try anonymous access before resolving optional credentials after HTTP 401 or 403.

## [0.3.0-alpha.18] - 2026-08-26

### Changed

- Show Docker host badges when multiple Docker hosts or a standalone host badge are configured; implicit hosts use `host`.

### Fixed

- Anchor nonnegative metric charts at zero and keep overlapping live-value labels within the chart bounds.

## [0.3.0-alpha.17] - 2026-08-26

### Added

- Add Jellyfin, Paperless, NZBGet, Prowlarr, and Seerr catalog metrics available in Homepage.

## [0.3.0-alpha.16] - 2026-08-26

### Fixed

- Authenticate AdGuard Home catalog metric requests with its login session.

## [0.3.0-alpha.15] - 2026-08-26

### Added

- Generate a metrics catalog that lists required inputs and credential options from catalog definitions.

### Changed

- **Breaking:** replace the YAML metric list and related per-service metric keys with the canonical `service.metrics` mapping. Use `source_url`, `collection`, `container`, `charts`, `catalog`, and `local`; `collection.interval` and `collection.retention` now use duration strings.
- Add `shared_metric_sources` for local metrics that use the same HTTP API connection across cards.
- Group related Plex and Bazarr metrics in shared history charts, graph AdGuard latency as a line, and retain Paperless document history.
- Rename the OPNsense active-memory metric to Memory.

### Fixed

- Keep zero-valued metric charts anchored at zero and display distinct axis tick labels.

### Removed

- **Breaking:** remove YAML `metrics` lists, `metric_providers`, `metrics_url`, `metric_parameters`, `metrics_poll_interval`, `metrics_history_period`, `metrics_access`, and `custom_metrics`, with no aliases. Docker labels remain accepted separately, and catalog metrics no longer need a provider label gate.

## [0.3.0-alpha.14] - 2026-08-25

### Fixed

- Stop error toasts from dismissing themselves and repeating while errors flap between polls.
- Silence an error toast for the rest of the session once dismissed; server-disconnect toasts re-arm after recovery.
- Put the container name in the error toast title with the metric and reason beneath.
- Report zero speed for qBittorrent when no torrents exist.
- Read Plex library counts from `MediaContainer.size`, falling back to `totalSize`.
- Authenticate Seerr requests with `X-Api-Key` instead of the rejected Bearer header.

### Changed

- Remove CrowdSec catalog metrics.

## [0.3.0-alpha.13] - 2026-08-25

### Added

- Map state metric values to custom badge text with `state_labels`, falling back to the raw value with underscores humanized.

### Changed

- Render state metric badges with the shadcn badge pill, truncating long labels instead of clipping.

## [0.3.0-alpha.12] - 2026-08-25

### Fixed

- Bind all catalog metric sources to the `{metrics_url}` base so `dashmark.metrics_url` can redirect collection to a private API base behind authenticated reverse proxies.

### Changed

- Persist error toasts until dismissed, with a close button and a two-second debounce, matching the server-disconnect toast.
- Center the About dialog header.

## [0.3.0-alpha.11] - 2026-08-25

### Added

- Map state metric values to badge colors with `state_colors`.
- Add Zerobyte backup health catalog metric aggregating all enabled backup schedules.

### Changed

- Split metric override parsing into focused helpers for catalog merging and chart-group validation.
- Move `tailwindcss`, `shadcn`, and `@fontsource-variable/geist` to production dependencies.

## [0.3.0-alpha.10] - 2026-08-25

### Added

- Aggregate numeric catalog metrics across discovered provider resources with `for_each`.
- Add Plex movie, show, and album catalog metrics.

## [0.3.0-alpha.9] - 2026-08-25

### Added

- Add starter custom metrics for popular monitoring, media, and download services, including grouped charts.
- Bind catalog metrics to private local sources and apply numeric transforms after extraction.
- Allow cards to select catalog metrics from multiple explicit providers with `metric_providers`.
- Add generic Socket.IO custom metrics with handshake auth, login, and request acknowledgements.
- Add HTTP Basic authentication for custom metric sources and OPNsense CPU, active-memory, and WAN catalog metrics.
- Add catalog metrics for Home Assistant, Paperless-ngx, Authentik, Bazarr, CrowdSec, NZBGet, Plex, Prowlarr, and Seerr.
- Add generic URL-component parameters for reusable catalog metrics, including Home Assistant entity state.
- Add plain-text extraction and JSON-body parameters for reusable catalog metrics.

### Changed

- **Breaking:** consolidate user-mounted files under `/data`. The default configuration file is now `/data/config.yml`, custom icons are read from `/data/icons`, and custom stylesheets can be mounted at `/data/custom.css`. Update existing `/app/config.yml` and `/app/icons` mounts or set the corresponding path overrides.

## [0.3.0-alpha.8] - 2026-08-25

### Fixed

- Mock icon resolution in Docker unit tests to avoid external selfh.st requests in CI.

## [0.3.0-alpha.7] - 2026-08-25

### Added

- Disclose AI-assisted development in the README.

### Fixed

- Close mock Docker server connections during test teardown to prevent CI timeouts.

## [0.3.0-alpha.6] - 2026-08-25

- Add an About dialog from the Dashmark logo with version, update, GitHub, and Buy Me a Coffee links.

- **Breaking:** rename `SHOW_RESOURCE_USAGE` and `RESOURCE_USAGE_ACCESS` to `SHOW_METRICS` and `METRICS_ACCESS`.
- Restrict individual metrics with YAML `metrics_access` or `dashmark.metrics_access.<metric>` labels, where dots in the label suffix represent metric-key slashes.

- Allow dashboard settings in the YAML `settings` mapping. YAML values override environment variables, including `port`, and `auth_token` supports environment-variable or secret-file references; `CONFIG_FILE` remains environment-only.

### Added

- Group compatible custom metrics into multi-series charts with `chart_group`.
- Expose semantic CSS hooks for metric tooltips and charts, plus separate chart color variables.

### Changed

- Collect live metrics only in the background and serve tooltip data from the latest collected sample.
- Preserve metric labels while showing per-row loading and unavailable states.
- Show memory usage as a percentage, with bytes and percentage in chart hover details.
- Render area charts with linear, series-color gradients.

### Fixed

- Prevent metric chart Y-axes from displaying `NaN` for padded network-rate domains.
- Render chart data with the metric dialog instead of deferring it after the dialog opens.
- Keep network metrics loading until Docker has enough samples to calculate a rate.

## [0.3.0-alpha.3] - 2026-08-24

### Fixed

- Keep open custom metric charts on their own history instead of replacing them with resource samples.
- Begin metric collection when the server starts and prune expired rows during collection.

## [0.3.0-alpha.2] - 2026-08-24

### Added

- Let numeric custom metrics choose a step, line, area, or no history chart.
- Show selected custom metrics alongside built-in loading rows.

## [0.3.0-alpha.1] - 2026-08-24

### Added

- Store resource metric history in SQLite and display live ticker charts in resource tooltips.
- Configure custom numeric and text metrics from JSON or Prometheus sources.

### Changed

- Remove unused chart, dialog, and progress component APIs.
- Simplify custom metric validation and collection paths.

## [0.2.2] - 2026-08-24

### Fixed

- Prevent card links from opening when dismissing an open tooltip.
- Omit network rates for host-networked containers, where Docker does not expose per-container counters.
- Redirect unmatched live-server routes to the dashboard.

### Changed

- Show static resource metrics on every container in the GitHub Pages demo.
- Label network rates as receiving and sending.

## [0.2.1] - 2026-08-24

### Changed

- Prefetch resource metrics on card hover and show per-metric loading indicators.
- Refine card text spacing and mobile resource-tooltip interactions.
- **Breaking:** replace `ENABLE_ACCESS_GROUPS`, `STATUS_BADGE_GROUPS`, and `RESOURCE_USAGE_GROUPS` with `ENABLE_ACCESS_CONTROL`, `STATUS_BADGE_ACCESS`, and `RESOURCE_USAGE_ACCESS`.
- **Breaking:** replace the `dashmark.access_groups` label and YAML `access_groups` field with `dashmark.access` and `access`. Access entries now match authenticated groups, usernames, and emails.

## [0.2.0] - 2026-08-24

### Added

- CPU, memory, and network resource-usage tooltips for Docker-backed cards, fetched only while open.

## [0.1.19] - 2026-08-24

### Added

- Discover labeled Docker containers across multiple hosts with `DOCKER_HOSTS`.
- Support host-qualified YAML overrides for services with the same name on different hosts.

### Changed

- **Breaking:** replace `DOCKER_HOST` with `DOCKER_HOSTS`. For one Docker host, use its endpoint directly; name each endpoint when configuring multiple hosts.

## [0.1.18] - 2026-08-24

### Changed

- Refine app icon spacing for standard and maskable installs, and update the social-image gradient.
- Use automatically resolved descriptions for demo services.

## [0.1.17] - 2026-08-24

### Changed

- Refresh the brand mark across app icons, the in-app logo, favicon, social image, and README screenshot.

## [0.1.16] - 2026-08-24

### Fixed

- Reject distant automatic icon and description matches.

## [0.1.15] - 2026-08-24

### Added

- Automatic service descriptions from the selfh.st app directory, controlled by `ENABLE_AUTOMATIC_DESCRIPTIONS`.

## [0.1.14] - 2026-08-24

### Fixed

- Avoid automatic icon matches for partial or generic service names.

## [0.1.13] - 2026-08-23

### Fixed

- Avoid status disconnect warnings caused by backgrounded dashboard requests.

## [0.1.12] - 2026-08-23

### Added

- Search dashboard cards by their URLs.

## [0.1.11] - 2026-08-23

### Changed

- Use black for the installed app's browser chrome.

## [0.1.10] - 2026-08-23

### Fixed

- Fetch the web manifest with credentials so an Authentik-protected dashboard remains installable.

## [0.1.9] - 2026-08-23

### Fixed

- Use base-aware manifest, icon, and service-worker URLs so the dashboard remains installable behind a path-prefixed reverse proxy.

## [0.1.8] - 2026-08-23

### Fixed

- Make group overflow tooltips work on touch devices and prevent tooltip taps from activating cards.
- Avoid stale status connection warnings when returning to the dashboard.
- Include the dashboard error panel in the vertically centered result flow and use the standard card entry animation.
- Register the dashboard as an installable web app and provide a PNG icon for desktop shortcuts.
- Show the Dashmark logo in the demo search panel.

## [0.1.7] - 2026-08-22

### Changed

- Tune the theme-toggle hit area and mobile header spacing around group tags.

## [0.1.6] - 2026-08-22

### Changed

- Show the card hover colour while a card is pressed or tapped.
- Deploy the GitHub Pages demo on release tags instead of every `main` commit.
- Reduce the mobile theme-toggle hit area to prevent conflicts with group tags.

## [0.1.5] - 2026-08-22

### Added

- `STATUS_BADGE_GROUPS` to limit card status badges to selected authenticated groups.
- Configurable development group simulation for testing status badge visibility.

### Changed

- Refine responsive dashboard card, search, header, and group-tag layout.

## [0.1.4] - 2026-08-22

### Changed

- Refine dashboard card sizing, spacing, icon treatment, and responsive header layout.
- Restrict the socket-proxy Compose example to the Docker version and container-list endpoints Dashmark needs.

## [0.1.3] - 2026-08-22

### Fixed

- Avoid transient status error toasts during dashboard navigation and recovery.

## [0.1.2] - 2026-08-22

### Added

- Per-service status badge opt-out with `dashmark.show_status=false` or YAML `show_status: false`.

## [0.1.1] - 2026-08-22

### Fixed

- Keep vertically centered dashboard content above virtual keyboards across browsers.

## [0.1.1-alpha.1] - 2026-08-22

### Fixed

- Keep vertically centered dashboard content above virtual keyboards across browsers.

## [0.1.0] - 2026-08-22

### Removed

- Automatic descriptions and the bundled Awesome Selfhosted description index. Configure descriptions explicitly with `dashmark.description` or YAML.

## [0.1.0-alpha.13] - 2026-08-22

### Fixed

- Include the Astro Node adapter and its standalone server dependencies in the production image.

## [0.1.0-alpha.12] - 2026-08-22

### Added

- `CATEGORY_ORDER` for explicitly ordering categories.

### Changed

- Category names now match case-insensitively, preventing separate categories that differ only by casing.

### Fixed

- Remove excess bottom spacing from cards without a status badge.

## [0.1.0-alpha.11] - 2026-08-22

### Fixed

- Account for the mobile software keyboard when calculating dashboard overflow in Chrome and Safari.

## [0.1.0-alpha.10] - 2026-08-22

### Added

- Interactive GitHub Pages demo with mock services, simulated status updates, and share-preview metadata.
- `STATUS_POLL_INTERVAL` to configure container status refresh timing.
- Automatic service descriptions from the bundled Awesome Selfhosted index, controlled by `ENABLE_AUTOMATIC_DESCRIPTIONS`.

### Changed

- Search results now collapse category containers into animated individual cards.
- Development mock services use automatic descriptions when an Awesome Selfhosted match exists.

## [0.1.0-alpha.9] - 2026-08-22

### Changed

- Category containers now fade in lane by lane, from top to bottom.
- User group tags now only show groups configured in accessible link controls.

## [0.1.0-alpha.8] - 2026-08-22

### Changed

- Category-filtered cards and single-category search results now use the flat card grid.
- Flat search-result cards fade in without vertical motion.
- Restored categories to the development mock services.

## [0.1.0-alpha.7] - 2026-08-22

### Added

- Custom stylesheet support through `CUSTOM_STYLESHEET` and semantic `dashmark-*` CSS classes.

### Fixed

- Included `lucide-react` in production dependencies for the standalone server bundle.

### Changed

- Reworked the README for a clearer setup path and more concise configuration guidance.
- Simplified dashboard rendering, status styling, and selfhst icon fetching.

## [0.1.0-alpha.6] - 2026-08-22

### Added

- `selfhst:<slug>` icon references for explicit selfhst icon selection.

### Changed

- Simplified the dashboard search and result rendering into focused components.
- Declared `@tanstack/virtual-core` as a direct dependency.

## [0.1.0-alpha.5] - 2026-08-20

### Changed

- `AUTH_TOKEN` now checks a dedicated `X-Dashmark-Token` header instead of the `Authorization` header.

## [0.1.0-alpha.4] - 2026-08-20

### Added

- `robots.txt` and a `noindex, nofollow` meta tag to keep the dashboard out of search results.
- Open Graph share preview metadata (`og:title`, `og:description`, `og:image`, `og:url`) so shared links show a preview card on platforms like WhatsApp.

## [0.1.0-alpha.3] - 2026-08-20

### Added

- `ACCESS_GROUPS_HEADER=auto` now also detects oauth2-proxy (`X-Forwarded-Groups`) and Keycloak Gatekeeper (`X-Auth-Groups`) group headers, enabling Keycloak, Pocket ID, and Zitadel behind oauth2-proxy.
- Greeting header with the user's name and group tags, shown by default (`SHOW_HEADER`, `SHOW_GROUP_TAGS`).
- `CUSTOM_HEADER` greeting template with `{greeting}`, `{full_name}`, `{first_name}`, `{last_name}`, `{username}`, and `{email}` tags, plus `GREETING_MORNING`/`GREETING_AFTERNOON`/`GREETING_EVENING` to customise the time-of-day greeting.
- YAML config entries can be keyed by compose service name (via `com.docker.compose.service`) in addition to container name.
- `AUTH_TOKEN` optional shared-secret gate; when set, every request must include `Authorization: Bearer <token>`.
- `SHOW_THEME_TOGGLE` to hide the light/dark toggle and always follow the system preference.
- Fuzzy search that tolerates typos when matching titles, categories, and search aliases.
- Card counts in the category dropdown.
- Glow and touch-friendly reveal behaviour on the theme toggle.

### Changed

- Invalid `ACCESS_GROUPS_HEADER` values fall back to `auto` with an error log instead of failing at request time.
- Boolean environment variables now use positive polarity: `DISABLE_SEARCH` -> `SHOW_SEARCH`, `DISABLE_STATUS` -> `SHOW_STATUS`, `DISABLE_BRANDING` -> `SHOW_BRANDING`, `DISABLE_GROUP_TAGS` -> `SHOW_GROUP_TAGS`, `DISABLE_AUTOMATIC_ICONS` -> `ENABLE_AUTOMATIC_ICONS`, and `ACCESS_GROUPS_ENABLED` -> `ENABLE_ACCESS_GROUPS`.
- Selfhst icon references now require a `selfhst:` prefix (e.g. `selfhst:plex`); bare names are treated as custom files.
- YAML config is now a flat map of services; the `services:` wrapper and the unused `settings` key are gone.
- Status badges cover more container states (`paused`, `created`, `restarting`, `removing`).

### Removed

- `ICONS_CDN` environment variable; the selfhst icon CDN is now hardcoded.
- `DASHMARK_LABEL_PREFIX` environment variable; the label prefix is now always `dashmark`.

## [0.1.0-alpha.2] - 2026-08-19

### Added

- App icon next to the search bar.
- Filter icon for the category dropdown.

### Changed

- Removed the placeholder-icon demo container; NZBGet now uses a selfhst icon.
- Placeholder icons match the surrounding card and no longer change on hover.
- Error toast uses the app's defined colours and reports the reason on a second line.

## [0.1.0-alpha.1] - 2026-08-19

### Added

- Automatic discovery of Docker containers into clickable dashboard cards.
- `dashmark.*` labels for title, description, URL, icon, category, order, hidden, access groups, and search aliases.
- Traefik router rule reuse to derive card URLs without a separate `dashmark.url`.
- Custom icons from `ICONS_DIR`, selfhst icon references, and fuzzy image-name matching.
- YAML config file for manually defined services and label overrides.
- Access-group filtering driven by a groups header from Authentik or Authelia.
- Search and category filtering.
- Live container state and health badges with 30-second polling.
- Light, dark, and system themes.
- Progressive web app manifest and app icons for saving to a home screen.
- Mock Docker API and demo containers for local development.
