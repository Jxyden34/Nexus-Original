# Architecture and service inventory

| Component | Location | Port / service | Responsibility |
|---|---|---|---|
| Alexa custom skill | Amazon cloud | Skill `Nexus` | Speech intents / voice responses |
| Alexa Lambda | AWS | `lambda_function.lambda_handler` | Secure conversation and job dispatch |
| AWS Secrets Manager | AWS | JSON secret | Hermes bearer and Cloudflare/Nexus tokens |
| DynamoDB | AWS | `userId` table + TTL | Recent dialogue and latest job pointer |
| Cloudflare Access | Cloudflare | Two service-token apps | HTTPS machine-to-machine authorisation |
| Cloudflare Tunnel | Linux connector(s) | existing tunnel | Route to Alexa bridge and Nexus Edge |
| Alexa bridge | PocketOracle | `hermes-alexa.service` / 8765 | Forward authenticated Hermes requests |
| Hermes | PocketOracle | `hermes-gateway.service` / 8642 | Agent and local-model orchestration |
| Nexus Core | PocketOracle | `nexus-core.service` / 127.0.0.1:8770 | Allowed read-only tools |
| Nexus Queue | PocketOracle | `nexus-queue.service` / 127.0.0.1:8771 | Accept and store job requests |
| Nexus Worker | PocketOracle | `nexus-worker.service` | Execute allowlisted jobs |
| Nexus Edge | PocketOracle | `nexus-edge.service` / 8772 | Authenticated forwarding to queue |
| Ollama / GPU | DarkMatter | local inference | Model execution |
| Homelab monitoring | Remote SSH | fixed hosts | DarkMatter, Blackwall, Calisto plus local PocketOracle |

**Host inventory in tested v1.2:** PocketOracle, DarkMatter, Blackwall, Calisto. Earth, Orion and Neptune are retired and deliberately excluded.

## Privilege boundaries

1. Alexa recognition is not privileged authentication. The job intents supply fixed tool IDs and `{}` arguments only.
2. Lambda authenticates to a *separate* Cloudflare Service Auth app for jobs, then uses a separate high-entropy Nexus Edge token.
3. Nexus Edge delegates to the local-only queue using the internal core token.
4. Queue and core both enforce tool/argument allowlists, rejecting arbitrary shell strings and unknown hosts/services.
5. The homelab monitor runs fixed Python probes with SSH batch mode and host-key verification. Use dedicated low-permission monitoring users for a production deployment.
6. Sensitive write operations should require out-of-band approval and are not present in v1.2.

No new tunnel is necessary: use an existing tunnel's additional published hostname. With multiple connectors, origin must be reachable from all connector hosts. Loopback will only work for a connector on the same host. Restrict any LAN-bound listener to trusted connector IPs where possible.
