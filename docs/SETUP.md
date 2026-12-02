# Complete installation and deployment guide

This describes how to **recreate** the confirmed v1.2 architecture. It's not a one-command installer for AWS, Cloudflare or Hermes. Start with a non-production/test environment and **do not replace an existing working Lambda or bridge before taking backups**.

## 0. Requirements

- Linux host with Python 3.11+ for Nexus Core/queue/worker/edge; tested on PocketOracle with Python 3.13 and user-systemd services.
- Existing local Hermes Agent gateway and a configured local LLM backend (for example Ollama on a GPU machine).
- `ssh`, `systemctl --user`, `curl`, `ss`, SQLite support in Python standard library, GPG for encrypted backups.
- AWS account with Lambda Python 3.12 runtime, Secrets Manager, DynamoDB, IAM role with scoped permissions, CloudWatch logs.
- Alexa Developer Console skill in English (UK), associated with your Echo's Amazon account.
- Cloudflare zone, active cloudflared tunnel and a Cloudflare Access self-hosted application for each public hostname.
- Verified DNS, TLS and private authentication; no open router port forwards required.

## 1. Confirm Hermes and the Alexa bridge

```bash
systemctl --user is-active hermes-gateway.service hermes-alexa.service
curl -fsS http://127.0.0.1:8642/health
curl -fsS http://127.0.0.1:8765/health
```

The reference bridge source is `alexa/bridge/server.py` and the user-systemd example is next to it. **It is a reconstruction**: do not blindly overwrite an existing working bridge. Set `BRIDGE_HOST` to loopback for a same-host connector or a protected LAN address for remote connector replicas. Maintain a bearer token at the Hermes API and Cloudflare Service Auth at the public edge.

## 2. Cloudflare Access and existing tunnel

Create two published routes on the existing tunnel (replace example addresses and hostname):

| Hostname | Origin | Cloudflare Access |
| --- | --- | --- |
| `alexa.example.com` | `http://<trusted-LAN-address>:8765` | `Service Auth`, dedicated Alexa token |
| `nexus-jobs.example.com` | `http://<trusted-LAN-address>:8772` | `Service Auth`, dedicated Jobs token |

If tunnel replicas run only on the same host, localhost origins can work. For multiple hosts, every replica must reach the origin. Enforce LAN ACLs/firewall for listeners on network interfaces. Check public denial with `curl -o /dev/null -w '%{http_code}\n' https://nexus-jobs.example.com/health` (expect `401`/`403` when unauthorised). Then test with Service Auth headers, without displaying them:

```bash
read -rs -p 'CF Access Client ID: ' CF_ID; echo
read -rs -p 'CF Access Client Secret: ' CF_SECRET; echo
printf 'header = "CF-Access-Client-Id: %s"\nheader = "CF-Access-Client-Secret: %s"\n' "$CF_ID" "$CF_SECRET" \
  | curl --config - -sS --max-time 15 -w '\nHTTP %{http_code}\n' \
      https://nexus-jobs.example.com/health
unset CF_ID CF_SECRET
```

**Expected:** `200` with `nexus-edge` JSON. A `302` redirect to Cloudflare login often means the token is recognised but isn't approved by a `Service Auth` policy. A `502` usually means tunnel-to-origin connectivity failed.

## 3. AWS setup

Create AWS Secrets Manager secret `alexa-hermes/credentials` containing JSON with **six values**. The *keys* are shown below, not the secret values:

```json
{
  "HERMES_API_KEY": "<your-hermes-key>",
  "CF_ACCESS_CLIENT_ID": "<alexa-service-client-id>",
  "CF_ACCESS_CLIENT_SECRET": "<alexa-service-client-secret>",
  "NEXUS_EDGE_TOKEN": "<edge-token-from-pocketoracle>",
  "NEXUS_CF_ACCESS_CLIENT_ID": "<jobs-service-client-id>",
  "NEXUS_CF_ACCESS_CLIENT_SECRET": "<jobs-service-client-secret>"
}
```

Create DynamoDB table `alexa-hermes-sessions` with partition key **`userId` (String)** and TTL field **`ttl`**. It holds recent conversation context and separate job-pointer records. Configure Lambda environment values from `aws/.env.example`, especially `HERMES_URL`, `NEXUS_JOBS_URL`, `SECRET_NAME`, `DYNAMODB_TABLE` and `MODEL`. Deploy `aws/lambda_function.py` in the AWS Lambda console (handler `lambda_function.lambda_handler`, runtime Python 3.12, architecture that supports boto3). `boto3` is provided in the managed runtime, but pin/package dependencies for reproducibility if you distribute widely.

IAM: grant only `secretsmanager:GetSecretValue` for the designated secret ARN; `dynamodb:GetItem`, `dynamodb:PutItem`, `dynamodb:DeleteItem` for this table ARN; and CloudWatch basic execution logging. Use secret rotation and avoid hardcoded tokens in files. Changing Secrets Manager doesn't force Lambda to drop its warm `_cached_credentials`: update the Lambda configuration or redeploy to refresh containers.

Alexa's normal custom-skill reply deadline is considerably shorter than the `HERMES_TIMEOUT_SECONDS=25` backend diagnostic setting. Long tasks should use the queue rather than waiting for a synchronous reply.

## 4. Alexa developer console

1. Create a Custom Skill and choose `en-GB`.
2. Set the skill name and invocation (`nexus` if accepted; some single-word invocations aren't eligible for public certification).
3. Add the intent definitions from `alexa/interaction-model/en-GB.example.json` or merge them into your existing working model. Check `ChatIntent` slot `query` type `AMAZON.SearchQuery` and retain all existing samples that work.
4. Point your Alexa skill endpoint to your AWS Lambda ARN. If regional endpoints are configured, ensure they match your intended version/alias.
5. Set Test mode to **Development**; test with the Echo on the same Amazon developer account.
6. Test: `Alexa, open Nexus`; `Tell me what Docker is`; `Start a Nexus health check`; `What is the result of my last check`; `Check my homelab` and retrieve again.
7. For public distribution, create an accurate privacy policy, terms, data deletion workflow, rate limits and per-user permissions. Do not publish a private homelab backend to arbitrary users.

## 5. Install Stage 3 restricted tool router

```bash
cd stages/stage3
bash install.sh
bash test.sh
```

Expect `STAGE3_OK`. Local API `127.0.0.1:8770` requires `NEXUS_API_KEY` generated in `~/.config/nexus/core.env`. Do not send it to Alexa/Lambda or add it to Git.

## 6. Install Stage 4 queue and worker

```bash
cd ../stage4
bash install.sh
python3 test.py
```

Expect `STAGE4_OK`, with a completed job in SQLite under `~/.local/state/nexus/jobs.sqlite3`. After a restart, listener readiness can lag behind `systemctl is-active`; the repo's Stage 4 test waits briefly for readiness.

## 7. Install Stage 5 Edge

```bash
cd ../stage5
bash install.sh
python3 test.py
```

Expect `STAGE5_LOCAL_OK`, with Edge on `127.0.0.1:8772`. The installer generates `~/.config/nexus/edge.env` containing independent `NEXUS_EDGE_TOKEN`. This edge is not an unrestricted command proxy. If your tunnel connectors are remote, configure a LAN bind **after** protecting the network, and retest via that LAN IP. The default Stage 5 `test.py` asserts loopback: do not expect that assertion to pass after deliberately moving to a LAN address.

## 8. Install v1.2 monitoring

```bash
cd ../v1.2
bash install.sh
python3 test.py
```

Expect `NEXUS_V12_OK`. The installer deploys the homelab monitor, updates Core/Worker/Queue and creates `~/.config/nexus/hosts.json` from `hosts.example.json` only if absent. Configure real SSH endpoints in **the local** hosts JSON (never commit it):

```json
{
  "pocketoracle": {"enabled": true},
  "darkmatter": {"enabled": true, "ssh_target": "monitor@darkmatter.local"},
  "blackwall": {"enabled": true, "ssh_target": "monitor@blackwall.local"},
  "calisto": {"enabled": true, "ssh_target": "monitor@calisto.local"}
}
```

Set up a verified, passwordless *monitoring* SSH identity on PocketOracle and authorise its public key on the remote hosts. Recommended: dedicated `monitor` users with limited privileges, never passwordless sudo or membership of Docker/root groups solely for monitoring. Place the key path in `~/.ssh/config`; SSH verifies known host keys and runs in BatchMode. The working v1.2 source explicitly uses `ssh -F ~/.ssh/config` to avoid the systemd-proxy-config error observed on PocketOracle. Test the **remote Python probe** under systemd if `ssh hostname` succeeds but queued checks still fail.

**Critical distinction:** `NEXUS_V12_OK` alone does not prove hosts are online. Look for four `online` lines in `=== QUEUED HOMELAB SUMMARY ===`; an entry can return `unavailable` while the test still passes.

## 9. Alexa v1.2 deployment and tests

After verifying local monitoring, back up the live Lambda source. Deploy this repository's `aws/lambda_function.py`, retaining all environment variables and Secrets Manager values. Add `StartHomelabJobIntent` with sample phrases under Alexa's en-GB model; save and Build Model. No slot needed. The existing `CheckJobIntent` retrieves the latest job, whichever type it was.

Run offline Lambda regression tests locally:

```bash
python3 aws/test_lambda.py
```

Expected `LAMBDA_V12_OK`. The test uses mocks and never contacts AWS. Live confirmation on 2026-12-02: Echo successfully started a four-host check and read back that all four hosts responded.

## 10. Rollback and backups

Use `scripts/backup-pocketoracle.sh` to create an encrypted local snapshot; verify GPG passphrase handling. Before upgrading, also back up Lambda code/config, Alexa interaction model and Cloudflare route/Access-policy metadata through their respective consoles; these are **not** captured in the PocketOracle tarball.

`stages/v1.2/rollback.sh` restores the previous Core, Queue and Worker files from the last v1.2 backup directory. Stage 4/5 rollback scripts disable the new services without touching Alexa. Reverting Lambda requires deploying your saved previous version.

**Cost:** Lambda free-tier usage may cover personal requests; Secrets Manager is generally metered and CloudWatch/DynamoDB can incur costs. Configure AWS Budgets alerts. Do not assume all AWS use is free.
