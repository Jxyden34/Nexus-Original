# Contributing and releasing Nexus

Use one PR per feature or fix. Branch from `main` using names such as `feat/v1.3-metrics` or `fix/ssh-systemd`. Update the related code, docs, `CHANGELOG.md`, tests and the expected status in `docs/ROADMAP.md`.

Run before opening a PR:

```bash
python3 scripts/validate_repo.py
python3 aws/test_lambda.py
bash -n scripts/backup-pocketoracle.sh
```

Local service integration tests require running PocketOracle services and intentionally are not part of GitHub Actions. Document actual on-device test output in the PR without tokens or addresses.

CI validates syntax, example files, static secret patterns and mocked Lambda behaviour. Passing CI is necessary but not sufficient for a live deployment. Deployments are explicit, and tagged releases must record observed test results.

After merging, create and push a signed or annotated tag `v1.2.1`, `v1.3.0`, etc. New versions are not continuously deployed or worked on in the background unless someone explicitly configures that process.

No licence has been granted by default. Choose a licence separately if you want external reuse and verify compatibility with dependencies.
