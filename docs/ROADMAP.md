# Roadmap and iterative development

## v1.0.0 — Voice foundation ✅
Alexa custom skill, Lambda, secure public bridge, Hermes AI and short-term context.

## v1.1.0 — Safe background jobs ✅
Restricted tool API, persistent SQLite queue, worker, separate authenticated Edge gateway, Alexa job intents, encrypted backup.

## v1.2.0 — Real homelab monitoring ✅
Four-host allowlist (PocketOracle, DarkMatter, Blackwall, Calisto), local/remote fixed read-only probes, reliable SSH under systemd, Alexa homelab command and results.

## v1.3.0 — Better monitoring (planned)
Per-service status and alerts, accurate detection of missing Docker/Kubernetes permissions, thresholds for disk/memory/GPU, richer spoken summaries and monitoring dashboards.

## v1.4.0 — Long-term memory (planned)
Engram adapter, explicit remembering/forgetting, user-scoped data, privacy controls and retrieval tests.

## v1.5.0 — Smart home (planned)
Home Assistant adapter for approved devices, read-only discovery before actions, narrow permissions and optional secondary approval.

## v1.6.0 — Developer tools (planned)
Read-only Forgejo/GitHub build and deployment status, draft PR creation with human confirmation, audit logs and rollback paths.

## Later
Per-speaker personalization, Telegram status notifications, periodic failure checks, Prometheus/Grafana metrics, improved Alexa conversation model, security audit and publishing readiness.

### Process

- Feature → issue → branch → tests → draft PR → review → merge → tag/release.
- No automatic deployment to live PocketOracle or public Alexa publication without an explicit deployment decision.
- Redact logs and ensure `hosts.json`, `.env`, SSH keys and database archives never enter commits.
- Keep the four-host inventory current: Earth, Orion and Neptune are retired and not present in v1.2 allowlists.
