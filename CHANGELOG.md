# Changelog

All changes follow semantic-style `vMAJOR.MINOR.PATCH` tags. Dates below are milestones observed on **2 December 2026**; exact Git commit times reflect repository preparation, not original production installation times.

## [v1.2.0] - 2026-12-02

- Added fixed read-only homelab probes for PocketOracle, DarkMatter, Blackwall and Calisto.
- Added per-host metrics and optional GPU, Ollama, Docker, K3s and Grafana checks.
- Added `StartHomelabJobIntent` and grounded Alexa summary retrieval.
- Corrected SSH client invocation to use `-F ~/.ssh/config` when a systemd-shipped global config was rejected under user services.
- Verified local background job reported all four machines `online` and Echo spoke the summary.
- Removed retired Earth, Orion and Neptune from the monitoring allowlist.

## [v1.1.0] - 2026-12-02

- Added local `nexus-core` restricted tool router (8770).
- Added SQLite-backed `nexus-queue` and worker (8771).
- Added authenticated `nexus-edge` gateway (8772) and Cloudflare Service Auth jobs route.
- Added Alexa health-job submission/status intents.
- Fixed conflicting curl flags in Stage 3 test and startup readiness checks in Stage 4 test.
- Verified local API security, persistence, Gateway and Echo job execution.

## [v1.0.0] - 2026-12-02

- Integrated Alexa custom skill with Hermes Agent on PocketOracle via AWS Lambda and Cloudflare Access.
- Created Nexus identity, launch response and short-term DynamoDB memory.
- Tested voice conversations on a physical Echo.
- Added encrypted local backup procedure.
