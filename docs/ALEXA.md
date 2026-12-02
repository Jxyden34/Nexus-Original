# Alexa intents and voice testing

Nexus uses an Alexa custom skill with a Lambda backend. The skill forwards conversations to Hermes Agent and sends **fixed jobs** to Nexus Edge.

| Intent | Slots | Example phrase |
|---|---|---|
| ChatIntent | query (AMAZON.SearchQuery) | Tell me about Docker |
| ClearHistoryIntent | None | Clear my conversation |
| StartHealthJobIntent | None | Start a Nexus health check |
| StartHomelabJobIntent | None | Check my homelab |
| CheckJobIntent | None | What is the result of my last check |
| ServerStatusIntent | server (NEXUS_SERVER custom slot) | How is DarkMatter doing |
| RecallMemoryIntent | topic (AMAZON.SearchQuery) | Search Engram for my deployment |
| Standard Help/Stop/Fallback | Built in | Help |

The [sample en-GB interaction model](../alexa/interaction-model/en-GB.example.json) includes carrier phrases for SearchQuery. Build the model in the Alexa Developer Console after changing any intents.

## Read-only monitoring job

The voice command submits only **homelab.summary** with empty arguments. Host IDs, labels, SSH targets, tools and secrets are not sourced from Alexa utterances. Nexus Core loads a local host allowlist. The Lambda code in the v1.3 development branch accepts a variable number of hosts and speaks the labels returned by the monitoring job.

CheckJobIntent distinguishes queued, failed and completed jobs. Its result report differentiates responding, unreachable and disabled hosts. If a check is unavailable, Alexa should not claim that the host is definitely offline.

## Testing

The offline regression test is:

~~~bash
python3 aws/test_lambda.py
~~~

It uses mocked AWS and HTTP responses; it does not touch real skills, Cloudflare, SSH, DynamoDB or model services. Before a stable release, perform a physical Echo test with the exact Lambda version and interaction model deployed.

Nexus depends on AWS and Alexa even when its language model runs locally. Public skill distribution requires user security, privacy, retention and abuse controls beyond this personal deployment model.

## Experimental Alexa additions

The optional server and memory intents are documented in [Engram/Alexa upgrade guide](ENGRAM-ALEXA.md). Individual-server requests queue the existing allowlisted homelab.summary tool, then speak one matched server from the real returned inventory. Engram recall is read-only, project-scoped, and disabled until a Lambda URL, key and Alexa user allowlist are configured. Do not mistake this feature branch for a verified public release.
