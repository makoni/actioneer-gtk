---
name: Maintain dependencies
description: Run a full dependency maintenance round - survey and merge the open Dependabot PRs, cargo update the rest of the semver-compatible tree, regenerate the Flatpak vendored-sources manifest, validate locally (clippy -D warnings, tests, the UI batch), push, dispatch and watch CI, run cargo audit, and decide whether the round warrants a release. Use this whenever the user asks to update dependencies, merge or review Dependabot PRs, do a dependency round, clean up Cargo.lock, or asks whether dependency updates need a release.
metadata:
  opencode/autoinvoke: true
---

# Running a dependency maintenance round

Everything happens on `develop`; no branch, no release PR. A round is: merge the
open Dependabot PRs, move the rest of the tree with `cargo update`, keep the
Flatpak manifest in sync, validate locally, push, dispatch CI, run `cargo audit`,
and end with a release verdict. The validation commands and their rationale live
in `AGENTS.md`; this skill is the order of operations and the traps.

Start clean: `git checkout develop && git pull`, `git status` must be empty.

## 1. Survey the Dependabot PRs

```bash
gh pr list --repo makoni/actioneer-gtk --author app/dependabot --state open
gh pr view <num> --json title,body,labels,files
```

For each PR, read the **commit body**, not just the title: it names the version
bump and Dependabot's planned update type (`semver-patch`, `semver-minor`, …).
Check the labels (`dependencies`, `rust`, `github-actions`). A PR whose body
says the bump is a security update gets merged first and called out in the final
report. Also check the repo's open alerts directly:

```bash
gh api repos/makoni/actioneer-gtk/dependabot/alerts?state=open
```

Open security alerts take priority over everything else; if any exist, update
those dependencies before merging the routine PRs.

Traps from `.github/dependabot.yml`:

- gtk-rs-core crates (`gtk4`, `glib`, `gio`, `gdk4`, `gsk4`, `pango`,
  `cairo-rs`, `graphene-rs`, `libadwaita`) are grouped because they are
  co-released: if several such PRs are open, merge them **together**, never one
  in isolation, or two versions of the shared types land in the graph.
- Major bumps of those crates are blocked in dependabot.yml on purpose. If one
  appears anyway (or the user asks), it is a coordinated manual migration,
  typically alongside a GNOME Platform SDK bump - not a routine merge.
- The limit is `open-pull-requests-limit: 5`; rounds accumulate, expect a batch.

## 2. Merge the routine PRs

Merge each with squash and branch deletion, keeping the `chore(deps): bump ...`
title:

```bash
gh pr merge <num> --squash --delete-branch
```

GitHub creates the merge commit on `develop`; `git pull` afterwards. Merge every
planned PR before the next step - the local validation below runs once on the
combined tree, which is a strict superset of each PR alone.

## 3. Update the rest of the tree

```bash
cargo update
```

This moves everything still within its semver range that Dependabot's per-crate
PRs did not cover (and dedups duplicate crate versions). Record what moved for
the commit body. Expect and accept these leftovers, do not chase them:

- `target-lexicon` pinned by `cfg-expr 0.20`'s exact `=0.13.5` requirement.
- `rand 0.8.x` in the lockfile: a phantom entry from keyring's optional
  `secret-service` dep, never compiled (see the comment in dependabot.yml).
- Anything `cargo update` refuses to move without `--breaking`: leave it, note
  it, and let a human decide.

## 4. Regenerate the Flatpak manifest

Any `Cargo.lock` change requires the vendored-sources manifest to be regenerated
and committed **in the same commit** (`AGENTS.md`, lock-sync rule):

```bash
FLATPAK_CARGO_GENERATOR=/tmp/opencode/fcg-venv/bin/flatpak-cargo-generator \
  scripts/regenerate-flatpak-sources.sh
```

If the venv is missing, recreate it:
`uv venv /tmp/opencode/fcg-venv && uv pip install --python /tmp/opencode/fcg-venv/bin/python flatpak-cargo-generator`.

Verify with `scripts/check-flatpak-lock-sync.sh` - it must print **"content
verified"**. The git-diff heuristic fallback false-positives on version-only
bumps and misses real drift; only "content verified" counts.

## 5. Validate locally (CI will not do it for you)

Run all of these on the final tree, before pushing:

```bash
cargo fmt --all
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace
env -u WAYLAND_DISPLAY -u GDK_SCALE -u GDK_FRACTIONAL_SCALE -u GDK_DPI_SCALE \
  GDK_BACKEND=x11 GSK_RENDERER=cairo xvfb-run -a -s "-screen 0 1920x1080x24" \
  dbus-run-session -- bash -lc 'RUST_TEST_THREADS=1 cargo test --workspace -- --ignored --test-threads=1 --skip test_token_storage_lifecycle'
```

- `-D warnings` is not optional: CI exports `CARGO_BUILD_WARNINGS=deny`, so a
  local run without it proves nothing.
- The scale must be unset (HiDPI sessions resize the test windows and produce
  fake failures). `test_token_storage_lifecycle` must stay skipped - it writes
  the real keyring.
- Known local-only failures, green on CI: the three `*_released_once_closed`
  release tests and anything needing the a11y bus under the private
  `dbus-run-session`. Re-run the batch once; if only those remain failing,
  proceed - CI is the arbiter. Never run the keyring test to "check".

## 6. Commit, push, dispatch CI

Commit the remainder as one commit, e.g.
`chore(deps): update the rest of the semver-compatible tree`, with a body that
lists what moved, what was left on purpose and why, states that nothing is a
security update (or calls out the security ones), and notes the manifest was
regenerated and content-verified. Push to `develop`.

CI runs only on `workflow_dispatch` - nothing triggers on push or PR:

```bash
gh workflow run ci.yml --ref develop   # a ref, never a sha
gh run watch <id> --exit-status
```

Wait for all jobs green (lock-sync, fmt/clippy, build+test on both arches, UI
tests, smoke, Flatpak builds).

## 7. cargo audit

```bash
cargo audit
```

Triage: a real vulnerability means an update PR (or a manual update in step 3)
before finishing the round. "unmaintained" warnings with no fix available
(`chrono`, `unsafe-libyaml`, the `zbus_names`/`zvariant` family) are
pre-existing at the last release - note them in the report, do not chase them.

## 8. Release verdict

A dependency-only round does **not** warrant a release. The evidence:

```bash
git diff <last-tag>..HEAD -- src/ data/ po/
```

If that is empty, there is no user-facing change, no metainfo entry to write,
and the updates ride along with the next feature release. Report the verdict
with this evidence. If a dependency bump forced code changes (non-empty
`src/`), the round is no longer dependency-only: hand over to the
**Prepare release** skill for the release part.