# Security policy and operational boundaries

**Do not publish live infrastructure secrets.** Files that must never be committed include:

- `~/.hermes/.env` and `~/.config/nexus/core.env`, `edge.env`
- Cloudflare service token Client IDs and Secrets, Hermes bearer tokens, SSH private keys
- AWS Secrets Manager plaintext, Lambda environment secrets, GPG backup passphrases
- Backup archives, job SQLite DB, private host inventory and public IP addresses

## Known action

An active Nexus Edge token was pasted into a chat during development. **Rotate it before treating this deployment as hardened.** Update `NEXUS_EDGE_TOKEN` in PocketOracle Edge env and the AWS secret, restart Edge and refresh Lambda warm instances/configuration, then verify both voice job types still work. Do not reuse that token.

Cloudflare Access alone doesn't prevent direct LAN connections to a LAN-bound `nexus-edge`; use network firewall restrictions for trusted connector hosts. The Edge also requires its independent token for job operations. Avoid any Internet router port forwarding to the private service.

The `nexus-core` and `nexus-queue` services must remain bound to loopback. Workers execute only fixed, allowlisted tools with bounded input arguments. Avoid using powerful personal SSH accounts for routine monitoring; prefer `monitor`-only accounts and no sudo/Docker control permissions.

Alexa should **not** directly trigger service restarts, deployments, credential updates, data deletion or arbitrary shell commands. Add separate out-of-band confirmation and audit controls before future write operations.

Cloudflare Bot Fight Mode was involved in an AWS request challenge during initial setup. Do not permanently weaken zone-wide bot protection merely to make the skill work; use supported service authentication and a verified deployment path.

Public skill release additionally needs abuse controls, access separation per user, user data retention/deletion process, and a policy accurately explaining Alexa/AWS/Cloudflare processing.

## Reporting

Use a private security advisory on the repository for vulnerabilities; do not include keys or sensitive logs in public issues.
