# Operations, tests and backups

## Day-to-day health

```bash
systemctl --user is-active hermes-gateway.service hermes-alexa.service nexus-core.service nexus-queue.service nexus-worker.service nexus-edge.service
curl -fsS http://127.0.0.1:8770/health
curl -fsS http://127.0.0.1:8771/health
curl -fsS "http://$(grep '^NEXUS_EDGE_HOST=' ~/.config/nexus/edge.env | cut -d= -f2):8772/health"
```

Health endpoint responses show that an HTTP listener is alive, not that every downstream dependency is healthy. Job/auth tests are more meaningful.

## Local regression tests

```bash
cd stages/stage3 && bash test.sh
cd ../stage4 && python3 test.py
cd ../stage5 && python3 test.py   # loopback only
cd ../v1.2   && python3 test.py
```

All four tests are **integration tests** and need running Nexus services; they are not CI tests. In CI run `python3 aws/test_lambda.py` and syntax checks only.

## Log inspection

```bash
journalctl --user -u nexus-core.service -n 60 --no-pager
journalctl --user -u nexus-queue.service -u nexus-worker.service -n 60 --no-pager
journalctl --user -u nexus-edge.service -n 60 --no-pager
```

Never paste bearer tokens, secret values or raw log URLs containing authentication codes into public issues.

## Backups

- Run `scripts/backup-pocketoracle.sh` and store the GPG passphrase separately.
- Copy its encrypted archive off the Pi; a local backup alone does not cover device failure.
- Export the existing AWS Lambda source, env *keys* (not secret values), Alexa interaction model and Cloudflare route/policy settings before deployment.
- Retain `~/.local/state/nexus/rollbacks/` for rollback and `~/.local/state/nexus/jobs.sqlite3` for job persistence. Both are local-only.

## Upgrades

1. Back up, branch and test locally.
2. Open PR; run CI on the branch.
3. Merge tested code, create a version tag/release.
4. Deploy Core/Queue/Edge selectively, avoiding unnecessary restarts of Alexa/Hermes.
5. Verify both local tests and an actual Echo command; restore from previous commit/source if regression occurs.
