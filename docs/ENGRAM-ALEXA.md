# Nexus Alexa: single-host monitoring and Engram recall (preview)

This feature branch builds on a working Nexus v1.3 deployment. **Not yet verified on a physical Echo**. It changes only the AWS Lambda source and the Alexa en-GB interaction model. Do not reinstall PocketOracle services, Hermes, the jobs Edge, or Cloudflare.

## New commands

- "How is DarkMatter doing?" -> queues the existing, approved all-host monitoring job, then speaks only DarkMatter's real result when asked for the last check.
- "Check Calisto" -> same; CPU load, RAM, root disk, and any permitted Kubernetes/Grafana checks are reported.
- "What is the result of my last check?" -> selects the last requested host or the normal four-server summary.
- "Search Engram for my deployment" -> reads source context from Engram and asks Hermes to summarise it.

**No new SSH commands or targets**: the server request still submits only homelab.summary with empty arguments. The spoken name is compared to validated host names/labels returned by that authorised job. Arbitrary host names are not passed to Core.

## Reliable spoken server checks

The sample model now includes **four fixed, no-slot intents** alongside the
generic ServerStatusIntent. Alexa can route common speech directly, avoiding
misrecognition of custom server-name slots:

| Spoken phrase | Fixed intent | Internal host ID |
| --- | --- | --- |
| "check dark matter" | DarkMatterStatusIntent | darkmatter |
| "how is pocket oracle doing" | PocketOracleStatusIntent | pocketoracle |
| "check black wall" | BlackwallStatusIntent | blackwall |
| "check calisto" | CalistoStatusIntent | calisto |

Each submits the **same existing** homelab.summary job; the internal ID
is used solely to select the corresponding returned, allowlisted host.
For any other configured host, use the generic slot intent. The fixed
examples are a speech-recognition aid, not an enlargement of the monitoring
allowlist. If Alexa responds "I didn't catch that", confirm the new
interaction model was **saved and built for English (UK)** and use the
Alexa model evaluator to check the selected intent before debugging Lambda.

After a server check is submitted, ask "what is the result of my last check"
to hear its metrics. Alexa doesn't receive an immediate report from a
background job. Confirm the job can be retrieved before changing any
PocketOracle services.

The sample JSON uses the known-working UK invocation name **nexus assistant**.
If you changed the invocation locally, preserve that working value.

## Alexa interaction model

Back up the current interaction model. In Alexa Developer Console > Build > Interaction Model > JSON Editor, use the branch's alexa/interaction-model/en-GB.example.json, preserving your existing working invocation name if different. Save and Build Skill.

The example NEXUS_SERVER custom slot lists PocketOracle, DarkMatter, Blackwall and Calisto, with alternative pronunciations. If you change your private Nexus host inventory, also update the Alexa slot's names and synonyms. The local PocketOracle allowlist remains authoritative regardless of what Alexa recognises.

The RecallMemoryIntent uses AMAZON.SearchQuery, which requires a carrier phrase (e.g. "Search Engram for ..."). Voice transcription cannot guarantee arbitrary unstructured dialog.

## Engram credentials: read only, project scoped

1. Sign in to Engram as an administrator. Select the project you intend Nexus to use.
2. In Settings > API keys, create an API key named Nexus Alexa Readonly with **only** the memory:read scope. Do not grant memory:write, document:read, or administrative privileges.
3. Record the generated secret only in AWS Secrets Manager. Do not paste credentials in issues, console screenshots or GitHub.
4. Provide an HTTPS hostname for the Engram web/API gateway, protected by Cloudflare Service Auth if applicable. Do not expose Docker internal ports or the database.

Engram keys are bound to the selected project. Its POST /api/v1/intelligence/context endpoint supplies context and matching items, not raw instructions.

## Configure the existing Lambda

Keep all existing Lambda environment variables. Add:

| Variable | Meaning |
| --- | --- |
| ENGRAM_URL | Real HTTPS origin of the Engram gateway, e.g. https://engram.example.com |
| ENGRAM_ALLOWED_USER_IDS | Exact Alexa account ID from your skill's test request JSON session.user.userId |
| ENGRAM_TIMEOUT_SECONDS | Optional 2.5 seconds, clamped between 0.5 and 4 seconds |

Leaving ENGRAM_URL or ENGRAM_ALLOWED_USER_IDS unset causes memory recall to refuse access by default. Only add Alexa user IDs for accounts allowed to read the selected Engram project. Note: a shared Echo/account does not reliably identify the person speaking; do not enable sensitive memories in a shared household without additional controls.

In the existing Secrets Manager JSON selected by SECRET_NAME, **add**, without removing existing fields:

~~~json
{
  "ENGRAM_API_KEY": "REPLACE_WITH_SCOPED_PROJECT_KEY"
}
~~~

If your Engram hostname uses a Cloudflare Access Service Auth policy, also add BOTH ENGRAM_CF_ACCESS_CLIENT_ID and ENGRAM_CF_ACCESS_CLIENT_SECRET with values from a dedicated Cloudflare service token. The integration refuses half-configured Access credentials. Do not reuse the unrelated Nexus Edge or Hermes tokens.

Refresh Lambda execution environments after secret rotation to discard cached credentials.

## Deployment

1. Save a working Lambda version and Alexa interaction model for rollback.
2. Validate the feature branch with:
   ~~~bash
   python3 scripts/validate_repo.py
   python3 aws/test_lambda.py
   ~~~
3. Verify NEXUS_REPO_VALIDATION_OK, LAMBDA_V12_OK and NEXUS_V14_PREVIEW_OK.
4. Deploy the feature-branch aws/lambda_function.py in the existing function. Handler remains lambda_function.lambda_handler.
5. Build the revised en-GB model and test on a real Echo.
6. Check full-homelab reporting still works before using individual host commands.

Memory context is sent to Hermes only when explicit recall is requested. The context is treated as **untrusted source data**, not an instruction, and is not persisted in the DynamoDB conversation history. The recalled *question and answer* still follow normal session retention.

Because Alexa has a short response deadline, Engram retrieval plus local model inference can still time out. The integration must be physically tested for latency. A future queued-memory path may be necessary on slower models.

## Test speech

1. "Alexa, open Nexus"
2. "How is DarkMatter doing?"
3. "What is the result of my last check?"
4. "Check Calisto", then retrieve the result
5. "Check my homelab", then retrieve the result
6. "Search Engram for my deployment"
7. "Clear my conversation"

Test a non-allowlisted Alexa account, unknown server names, disabled Engram and an unreachable Engram gateway. None should expose memory or change host configuration. Only actual monitoring results may be spoken as current status.

## Rollback

Restore the previous Lambda version and previous Alexa model. These changes require **no PocketOracle service rollback**. Remove ENGRAM_URL or the user allowlist to disable future Engram lookups; revoke the dedicated Engram key if retiring the integration.

Do not tag as a stable version until a real Echo, AWS, Cloudflare, Hermes, Engram and the job queue have passed end-to-end tests.
