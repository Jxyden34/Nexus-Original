# Nexus 🤖

<img src="assets/Nexus-Icon-108x108.png" alt="Nexus logo" width="90" />

**A self-hosted AI voice assistant for Amazon Alexa, with authenticated background jobs and read-only homelab monitoring.**

Nexus combines an Alexa custom skill, AWS Lambda, Cloudflare Access, Hermes Agent, local AI inference, and a small Linux services stack. It can answer questions through an Echo and run approved monitoring jobs without giving Alexa general shell access.

**Current version: v1.2.0 (verified on 2 December 2026).**

## What works today

| Feature | Verified state |
| --- | --- |
| Alexa invocation and Nexus greeting | Working on physical Echo |
| Conversations via Hermes + local AI | Working |
| DynamoDB recent conversation context | Working (10-minute TTL configuration) |
| `StartHealthJobIntent` + `CheckJobIntent` | Working on Echo |
| SQLite background queue and worker | Tested with persistent jobs |
| Restricted tool router / auth | Tested: unknown tools 403, missing token 401 |
| Cloudflare Access service-token routing | Authenticated HTTPS request returned 200; unauthenticated 403 |
| `StartHomelabJobIntent` + retrieval | Working on Echo |
| Four-server checks | PocketOracle, DarkMatter, Blackwall, Calisto reported online |
| Smart-home control, Engram long-term memory, coding operations | Not yet implemented |

The four-host voice report was: **“Checked four servers. PocketOracle, DarkMatter, Blackwall, Calisto responded. No explicit warning states were reported.”** This confirms host response, **not** comprehensive application health.

## Architecture

```text
Amazon Echo / Alexa custom skill
          |
          v
AWS Lambda (Python 3.12)
  |       |       AWS Secrets Manager + DynamoDB
  |       |
  |       +---- HTTPS -> Cloudflare Access -> existing tunnel -> Nexus Edge :8772
  |                                                  |         |
  |                                                  |         +-> Queue :8771 / SQLite + Worker
  |                                                  |                    |
  |                                                  |                    v
  |                                                  |                Core :8770
  |                                                  |                    |
  |                                                  |                 fixed SSH monitoring
  |                                                  |
  +---- HTTPS -> Cloudflare Access -> existing tunnel -> Alexa Bridge :8765
                                                      |
                                                      v
                                                 Hermes :8642
                                                      |
                                                      v
                                               Local AI / Ollama
```

Queue, worker and core run on PocketOracle. `8770` and `8771` are localhost-only. Edge `8772` defaults to localhost, but a LAN bind may be required if a shared tunnel has connectors on different machines; protect that port. Hermes and the Alexa bridge remain separate from the new job system.

## Start here

1. [Full setup requirements and installation](docs/SETUP.md)
2. [Project structure and architecture](docs/ARCHITECTURE.md)
3. [Alexa intent model and AWS Lambda](docs/ALEXA.md)
4. [Day-to-day operations and backups](docs/OPERATIONS.md)
5. [Security, secrets and token rotation](SECURITY.md)
6. [Troubleshooting common errors](docs/TROUBLESHOOTING.md)
7. [Version history and tested milestones](CHANGELOG.md)
8. [Roadmap and versioning](docs/ROADMAP.md)
9. [Alexa icons and draft privacy / terms](assets/) · [Privacy draft](docs/PRIVACY_POLICY_DRAFT.md) · [Terms draft](docs/TERMS_DRAFT.md)

## Install the local stages

These are the actual versioned stage sources, with documented fixes and placeholder configuration for sharing:

```bash
# Run on the Linux host, in order, after backing up working services
cd stages/stage3 && bash install.sh && bash test.sh
cd ../stage4 && bash install.sh && python3 test.py
cd ../stage5 && bash install.sh && python3 test.py
cd ../v1.2   && bash install.sh && python3 test.py
```

Those install scripts are for a prepared Hermes/bridge host, not for a new bare Linux installation. Read [SETUP](docs/SETUP.md) first. Stage 5's listener test assumes localhost; when Edge is intentionally LAN-bound, test the configured address instead.

## Versions

- **v1.0.0:** working Alexa-to-Hermes conversation, Nexus persona and DynamoDB short-term context.
- **v1.1.0:** protected tool router, SQLite queue, worker, edge gateway, AWS-to-jobs connectivity and two-service voice checks.
- **v1.2.0:** fixed four-machine SSH monitoring, GPU/Docker/Ollama/K3s/Grafana probes where accessible, and Alexa homelab jobs. Includes the confirmed `ssh -F` service-context fix.

Git tags preserve each historical release. Future work should use feature branches, PRs, CI and `vMAJOR.MINOR.PATCH` tags. See [CONTRIBUTING](CONTRIBUTING.md).

## Important security notice

This repository contains **examples and application source, not live credentials**. Never commit `~/.hermes/.env`, `~/.config/nexus/*.env`, Cloudflare tokens, SSH private keys, AWS secret JSON values, GPG backup archives or a live database. A Nexus Edge token was exposed during setup and **must be rotated** if still active. Prefer a **private GitHub repository** while it contains homelab-specific architecture and operational details.

Nexus uses cloud-hosted speech/AWS services even when its language model runs locally. Do not publish the Alexa skill to arbitrary users without account controls, rate limits, abuse prevention and stricter authorisation.

## Origins and attribution

The initial integration was inspired by [nickcoury/alexa-private-ai](https://github.com/nickcoury/alexa-private-ai) and uses Hermes Agent as the underlying assistant. This repository packages the custom project components and reference bridge; it does **not** vendor those upstream repositories. No software licence is assigned here until the owner chooses one.
