# Alexa interaction model and Lambda

## Intents required for v1.2

| Intent | Slots | Example after opening Nexus |
|---|---|---|
| `ChatIntent` | `query`: `AMAZON.SearchQuery` | `Tell me what Docker is` |
| `ClearHistoryIntent` | None | `Clear my conversation` |
| `StartHealthJobIntent` | None | `Start a Nexus health check` |
| `CheckJobIntent` | None | `What is the result of my last check` |
| `StartHomelabJobIntent` | None | `Check my homelab` |
| `AMAZON.HelpIntent`, `AMAZON.StopIntent`, `AMAZON.CancelIntent`, `AMAZON.FallbackIntent` | Built in | `Help`, `Stop` |

`ChatIntent` uses **carrier phrases** ending in `{query}`. Without a match, Alexa invokes `AMAZON.FallbackIntent`, speaking “I didn't catch that”, even though the language model itself is fine. Don't expect every free-form phrase to work. You can add tested samples, then save/build the en-GB language model. Profile personalization is optional and does **not** automatically provide the speaker's name to Hermes.

## Test examples

- `Alexa, open Nexus` → Nexus welcome.
- `Tell me what Docker is` → answer through Hermes.
- `Start a Nexus health check` → queues check of Hermes gateway and Alexa bridge.
- `What is the result of my last check` → reads the result.
- `Check my homelab` → queues an approved four-host check.
- `What is the result of my last check` → reports online/unavailable hosts and warnings.

The job responses are grounded in actual results; failure to authenticate over SSH is not equivalent to a server outage.

## Runtime

Lambda receives `LaunchRequest`, `IntentRequest` and `SessionEndedRequest`. The code uses Secrets Manager to obtain tokens and DynamoDB for a 10-minute conversation context and a latest-job pointer. Each job submission uses a *fixed* tool name, never arbitrary voice-transcribed shell commands.

The Alexa skill needs the correct regional Lambda ARN and an AWS `Alexa Skills Kit` invocation permission for that skill. The model's displayed name and invocation are separate from the Lambda `SYSTEM_PROMPT` persona name.
