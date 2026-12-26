<!-- The title is the commit on main: `type: short summary`, a Conventional Commit (feat, fix, docs, refactor, ci, chore…). -->

## What and why

<!-- What changes, and the reason. Link the issue: Closes #123 -->

## How I checked it

<!-- Tests added or changed, commands run, and, for a screen, what you clicked through. -->

- [ ] `cargo test --all` passes
- [ ] `python3 scripts/check-l10n.py` passes (new text is in `en` and `fr`)
- [ ] For a change in `app/`, `ffi/` or `scripts/`: `./scripts/build-app.sh` and `swift test --package-path app` pass
- [ ] No token, kubeconfig content or private cluster name in the diff, the logs or the screenshots
