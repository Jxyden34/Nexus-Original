# Troubleshooting history (confirmed 2 December 2026)

| Symptom | Cause | Correct action |
|---|---|---|
| GPG: `Inappropriate ioctl for device` | Pinentry/agent prompt didn't work over SSH | Use fixed interactive backup script with loopback passphrase handling; do not put passwords in command arguments. |
| `curl` complains `--fail` and `--fail-with-body` both selected | Stage 3 test used `--fail-with-body -fsS` | Replace with `--fail-with-body -sS`. Fixed in this repo. |
| Queue test `ConnectionRefusedError` immediately after systemd restart | Listener not ready despite systemd reporting active | Wait for `/health`; patched Stage 4 test retries. |
| Cloudflare `502` | A tunnel connector couldn't reach a localhost-bound service on another host | Use a reachable and protected LAN origin or colocate connector with service. |
| Unauthenticated Cloudflare `403` | Correct Access protection | Do not turn off authentication. |
| Cloudflare valid service-token headers return `302` login | Access application selected service token but policy was `Allow` | Change action to **Service Auth**. Confirm `200` for valid service token. |
| Alexa opens skill but says `Hello! I'm Hermes` | Old Lambda code deployed | Update greeting and SYSTEM_PROMPT in the correct Lambda `$LATEST`, then **Deploy**; compare Alexa endpoint ARN if still old. |
| Alexa says `I didn't catch that` after free-form questions | FallbackIntent triggered; no matching sample utterance | Add `ChatIntent` carrier phrases for `AMAZON.SearchQuery`, save and Build Model in en-GB. |
| Alexa writes `Nexxus` | Speech recognition spelling | If skill launches normally, it need not affect invocation. |
| Manual SSH to hosts works but queued checks say `ssh_auth_or_connection_failed` | Systemd SSH environment loads a bad global client config file | Run `ssh -F ~/.ssh/config` in monitoring subprocess. Confirmed fix for `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`. |
| `NEXUS_V12_OK` but remote hosts say unavailable | Tests validate response schema, not that all hosts are healthy | Inspect all host reachability results; diagnose with exact SSH probe. |

**Practical SSH diagnostic:**

```bash
systemd-run --user --pipe --wait --collect -p NoNewPrivileges=yes -p PrivateTmp=yes \
  /usr/bin/ssh -F "$HOME/.ssh/config" -T -o BatchMode=yes \
  -o StrictHostKeyChecking=yes monitor@darkmatter.local hostname
```

Do not change `/etc/ssh/ssh_config.d` or disable host-key validation without understanding the wider effect. The `-F` workaround was verified for this setup.
