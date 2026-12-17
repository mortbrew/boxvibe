# Repository setup

This file is the **specification** for how a mortbrew "vibe" repository is set
up. It is not a description of what happened once — it is the checklist that
every repo must satisfy, and the procedure for bringing a new one up to it.

If you are an agent asked to "set up this repo like boxvibe", or to "use
setup.md", follow this file top to bottom and then run the **Verification**
section. Do not skip a step because the repo "looks fine"; every item here
exists because something went wrong without it.

boxvibe is the reference implementation. When this file and a repo disagree,
this file wins and the repo is the thing to fix.

---

## 1. The branch model

Two long-lived branches. Nothing else.

| Branch | Role |
| --- | --- |
| `dev` | **The default branch.** The only branch worked on. Every feature PR targets it. |
| `main` | **A release marker.** Accepts changes only through a pull request. `dev` is merged into it only to cut a release. |

Rules that follow from this:

- `dev` is the repository's default branch, so clones, PRs and the web UI all
  land there by default.
- `main` is protected by the "Protect main" ruleset (§4): no force-push, no
  deletion, no direct push, and `fmt`, `ci`, `msrv` and `CodeQL` must be green.
- A pull request into `dev` needs the same four checks (§4), which is also what a
  Dependabot auto-merge waits on; a direct push still works through the bypass.
- Feature branches are short-lived and deleted after merge. If a branch's work
  is merged, the branch goes.
- Never leave a stale branch on origin. A branch that is not `dev` or `main`
  and has no open PR is either about to be merged or should be deleted.

## 2. Files that must exist

All of these are required. Copy them from boxvibe rather than retyping.

```
.github/workflows/ci.yml
.github/workflows/audit.yml
.github/workflows/udeps.yml
.github/workflows/codeql.yml
.github/workflows/release.yml
.github/workflows/dependabot-auto-merge.yml
.github/codeql/codeql-config.yml
.github/dependabot.yml
.cursor/rules/versioning-and-testing.mdc
docs/setup.md          <- this file
```

### `.github/workflows/ci.yml`

Three jobs, so a formatting failure answers in seconds instead of after a full
build. `msrv` reads `rust-version` from `Cargo.toml` so the README's stated
minimum cannot drift away from what actually builds. It also runs on a daily
timer, because a Dependabot auto-merge raises no event that would start it.

```yaml
# Build, test and lint on Linux for every push and pull request to main or dev,
# and once a day on top of that.
name: ci

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]
  # A Dependabot auto-merge is attributed to `github-actions[bot]`, and a token's
  # work raises no event, so nothing runs on `dev`'s new head. This timer is the
  # net under that: the branch is checked once a day whatever merged it.
  schedule:
    - cron: "47 4 * * *"

permissions:
  contents: read

env:
  CARGO_TERM_COLOR: always

# A newer push to the same branch makes the run in flight pointless.
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # Formatting needs no build, so it answers in seconds.
  fmt:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt
      - run: cargo fmt --check

  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@stable
        with:
          components: clippy
      - uses: Swatinem/rust-cache@v2
      - run: cargo build --release --locked
      - run: cargo test --locked
      - run: cargo clippy --locked --all-targets -- -D warnings

  # The README promises a minimum Rust version, so build on exactly that. The
  # version is read from Cargo.toml's `rust-version` so the two cannot drift.
  msrv:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Read the minimum version from Cargo.toml
        id: msrv
        run: echo "version=$(sed -n 's/^rust-version = "\(.*\)"/\1/p' Cargo.toml)" >> "$GITHUB_OUTPUT"
      - uses: dtolnay/rust-toolchain@master
        with:
          toolchain: ${{ steps.msrv.outputs.version }}
      - uses: Swatinem/rust-cache@v2
      - run: cargo build --locked
```

If the crate needs system libraries to build (ALSA, pkg-config, OpenSSL), add
the `apt-get install` line to **both** the `ci` and `msrv` jobs. A job that
cannot build is a job that silently never runs.

### `.github/workflows/audit.yml`

```yaml
# `cargo audit`: fails when a dependency in Cargo.lock has a known security
# advisory (RustSec). Runs on main, dev, pull requests and weekly.
name: audit

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]
  schedule:
    - cron: "37 4 * * 1"

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@stable
      - uses: Swatinem/rust-cache@v2
      - run: cargo install cargo-audit --locked
      - run: cargo audit
```

### `.github/workflows/udeps.yml`

`cargo udeps` on nightly: fails when `Cargo.toml` lists a crate nothing in the
tree uses. Same trigger as `ci` (push and PRs to `main`/`dev`). Like `audit`,
it is **not** a required status check on the "Protect main" ruleset.

```yaml
# `cargo udeps`: fails when Cargo.toml lists a crate nothing in the tree uses.
# Would have caught the unused rustfft dependency. Not a required status check.
name: udeps

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  udeps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dtolnay/rust-toolchain@nightly
      - uses: Swatinem/rust-cache@v2
      - run: sudo apt-get update && sudo apt-get install -y libasound2-dev pkg-config
      - uses: taiki-e/install-action@v2
        with:
          tool: cargo-udeps
      - run: cargo +nightly udeps --locked
```

If the crate needs system libraries to build, keep the same `apt-get install`
line as in `ci.yml`.

### `.github/workflows/codeql.yml`

```yaml
# CodeQL code scanning for Rust (no build needed) on main, dev, pull requests and weekly.
name: codeql

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]
  schedule:
    - cron: "17 4 * * 1"

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v7
      - uses: github/codeql-action/init@v4
        with:
          languages: rust
          build-mode: none
          config-file: ./.github/codeql/codeql-config.yml
      - uses: github/codeql-action/analyze@v4
        with:
          category: "/language:rust"
```

### `.github/codeql/codeql-config.yml`

```yaml
# What CodeQL reads.
#
# The tests are excluded. They are not compiled into the shipped binary, and
# they trip two queries that have nothing to say about them:
#
# - `rust/cleartext-logging`: a test that fails prints what it was looking at,
#   `assert!(cond, "{}", app.status)`. `status` can hold the account name
#   ("Signing in as …"), so the taint chain is real, but the sink is a panic
#   message in a test binary, not a log file.
# - `rust/hard-coded-cryptographic-value`: the fake Pandora server's fixtures
#   carry a made-up password for the stub to expect.
#
# Rust has no inline suppression (`// codeql[...]` needs an AlertSuppression
# query that Rust does not have yet: github/codeql#21637), so a whole-file
# ignore is the only way to say this once instead of dismissing each alert as
# line numbers move. That is why every `mod tests` lives in its own file.
name: boxvibe
paths-ignore:
  - "**/tests.rs"
```

### `.github/workflows/release.yml`

On every `v*` tag: write the release body from `CHANGELOG.md`, build the Linux
archives and attach them to the GitHub release. File names carry no version, so
links can point at `https://github.com/mortbrew/<repo>/releases/latest/download/<file>`.

The body comes from the changelog section for the tag, not from
`--generate-notes`: that writes the commit list, which collapses a whole `dev`
cycle into one "Release X by @user in #N" line. A version with no section falls
back to `--generate-notes` with a warning, so a release still happens.

```yaml
# On every `v*` tag: build Linux (x86_64, aarch64) and attach the archives to
# the GitHub release. File names carry no version, so links can point at
# https://github.com/mortbrew/<repo>/releases/latest/download/<file>.
name: release

on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      tag:
        description: "Existing tag to (re)build, e.g. v0.1.0"
        required: true

permissions:
  contents: write

env:
  CARGO_TERM_COLOR: always
  TAG: ${{ inputs.tag || github.ref_name }}

jobs:
  create:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ env.TAG }}
      # The body is the changelog section for this tag. `--generate-notes` writes
      # the commit list instead, which collapses a whole `dev` cycle into one
      # "Release X by @user in #N" line. The version below ours in the file is
      # the release this one follows, for the compare link.
      - name: Release notes from CHANGELOG.md
        run: |
          version="${TAG#v}"
          awk -v want="## $version" '
            index($0, want) == 1 && (length($0) == length(want) || substr($0, length(want) + 1, 1) == " ") { inside = 1; next }
            inside && /^## / { exit }
            inside { print }
          ' CHANGELOG.md | sed '/./,$!d' > section.md
          prev=$(awk -v want="## $version" '
            index($0, want) == 1 { found = 1; next }
            found && /^## [0-9]/ { print $2; exit }
          ' CHANGELOG.md)
          if [ -s section.md ]; then
            { printf "## What's changed in %s\n\n" "$version"; cat section.md
              if [ -n "$prev" ]; then
                printf '\n**Full Changelog**: https://github.com/%s/compare/v%s...%s\n' "$GITHUB_REPOSITORY" "$prev" "$TAG"
              fi
            } > notes.md
          else
            echo "::warning::CHANGELOG.md has no section for $version; using the commit list"
          fi
      - name: Release (once; the builds below add their files to it)
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          if gh release view "$TAG" -R "$GITHUB_REPOSITORY" >/dev/null 2>&1; then
            exit 0
          fi
          if [ -s notes.md ]; then
            gh release create "$TAG" -R "$GITHUB_REPOSITORY" --verify-tag --notes-file notes.md --title "<repo> $TAG"
          else
            gh release create "$TAG" -R "$GITHUB_REPOSITORY" --verify-tag --generate-notes --title "<repo> $TAG"
          fi

  linux:
    needs: create
    strategy:
      fail-fast: false
      matrix:
        include:
          # The oldest supported runners: the binary then runs on older glibc too.
          - arch: x86_64
            runner: ubuntu-22.04
          # GitHub's arm64 runners (free for public repositories).
          - arch: aarch64
            runner: ubuntu-22.04-arm
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ env.TAG }}
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo test --locked
      - run: cargo build --release --locked
      - name: Package
        run: |
          mkdir -p dist/<repo>
          cp target/release/<repo> README.md dist/<repo>/
          tar -C dist -czf dist/<repo>-${{ matrix.arch }}-linux.tar.gz <repo>
      - uses: softprops/action-gh-release@v3
        with:
          tag_name: ${{ env.TAG }}
          fail_on_unmatched_files: true
          files: dist/<repo>-${{ matrix.arch }}-linux.tar.gz
```

Replace `<repo>` with the crate name.

### `.github/dependabot.yml`

Dependabot PRs target `dev`, never `main`.

Grouped, not one PR per crate: every merge costs a full CI round, so four patch
bumps belong in one review. A group takes minor and patch bumps only. Cargo
majors are ignored outright — a major bump can change behaviour — while action
majors still arrive, because `actions/checkout@v8` is how an action is upgraded.

```yaml
# Weekly pull requests for newer crates and newer GitHub Actions.
#
# One pull request per ecosystem per week, grouped, instead of one per crate:
# every merge costs a full CI round. A group carries minor and patch bumps only,
# and cargo majors are ignored outright — a major bump can change behaviour, and
# `dependabot-auto-merge.yml` leaves one open for a person anyway. Action majors
# still arrive, because `actions/checkout@v8` is how an action is upgraded.
version: 2
updates:
  - package-ecosystem: cargo
    directory: /
    schedule:
      interval: weekly
    target-branch: "dev"
    groups:
      cargo-weekly:
        applies-to: version-updates
        patterns: ["*"]
        update-types: ["minor", "patch"]
    ignore:
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    target-branch: "dev"
    groups:
      actions-weekly:
        applies-to: version-updates
        patterns: ["*"]
        update-types: ["minor", "patch"]
```

### `.github/workflows/dependabot-auto-merge.yml`

Turns on auto-merge for a Dependabot PR, so it lands by itself once `fmt`, `ci`,
`msrv` and `CodeQL` are green. A major bump is left open for a person.

It has to be `pull_request_target`: a Dependabot-triggered run gets a read-only
token, so `pull_request` could not enable anything. That event runs with a write
token, which is why the job never checks out the pull request and only calls the
API, and why it is gated on the author being `dependabot[bot]`.

GitHub blocks `pull_request_target` by default in public repositories, so §3
creates a repository Actions policy allowing it for this workflow file only.

The merge it enables is attributed to `github-actions[bot]`, and GitHub raises no
event for a token's work — not a `push`, and not a `closed` pull request, so no
job of ours can react to it. `ci.yml`'s daily timer is the net under that. A
user or app token in place of `GITHUB_TOKEN` would make the merge look like that
actor and raise the `push`; that needs a stored secret, which is why it is not
done here.

```yaml
# Dependabot's patch and minor updates merge themselves once the four checks
# pass. A major bump stays open to be read: that is the one where behaviour
# changes, and merging it is a decision rather than a chore.
#
# Note what this workflow cannot do: the merge it enables is attributed to
# `github-actions[bot]`, and GitHub raises no event for a token's work, so not
# even a `closed` trigger would fire afterwards. `ci.yml`'s daily timer is the
# net under that, not a reaction to the merge.
#
# `pull_request_target` is blocked by default in public repositories, so this
# workflow is named in the repository's Actions event policy (docs/setup.md §3).
name: dependabot-auto-merge

on:
  pull_request_target:
    branches: [dev]

permissions:
  contents: write
  pull-requests: write

# One run per pull request: a newer push makes the earlier decision stale.
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  # `pull_request_target` runs with a write token, so it must never run the pull
  # request's own code. This job only calls the API, and the login check is what
  # keeps every other author out of it.
  auto-merge:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Read the update type
        id: meta
        uses: dependabot/fetch-metadata@v3
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: A major bump waits for a person
        if: steps.meta.outputs.update-type == 'version-update:semver-major'
        run: echo "::notice::${{ steps.meta.outputs.dependency-names }} is a major bump; leaving #${{ github.event.pull_request.number }} open."

      - name: Ask GitHub to merge it once the checks pass
        if: steps.meta.outputs.update-type != 'version-update:semver-major'
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PR: ${{ github.event.pull_request.number }}
        run: |
          # Already on: enabling it twice is an error, not something to report.
          state=$(gh pr view "$PR" -R "$GITHUB_REPOSITORY" --json autoMergeRequest --jq '.autoMergeRequest != null')
          if [ "$state" = "true" ]; then
            echo "auto-merge is already on for #$PR"
            exit 0
          fi
          gh pr merge "$PR" -R "$GITHUB_REPOSITORY" --auto --merge
```

### `.cursor/rules/versioning-and-testing.mdc`

The agent-facing framing of this file: never test outside the repo, keep builds
under `target/`, don't "fix" the version, read every check before merging, and
ask before anything outward-facing. Copy boxvibe's and change the crate name.

## 3. Repository settings

Set these with `gh api -X PATCH repos/mortbrew/<repo>`. The values are not
preferences; they are what makes the branch model hold.

| Setting | Value | Why |
| --- | --- | --- |
| `default_branch` | `dev` | Clones and PRs land on the branch that is worked on. |
| `has_issues` | `true` | Somewhere to report bugs that is not a PR. |
| `has_wiki` | `true` | Matches the other repos. |
| `has_projects` | `true` | Matches the other repos. |
| `has_discussions` | `false` | Not used. |
| `allow_squash_merge` | `true` | |
| `allow_merge_commit` | `true` | |
| `allow_rebase_merge` | `true` | |
| `allow_auto_merge` | `true` | A Dependabot PR turns it on for itself, see §2. |
| `allow_update_branch` | `false` | |
| `delete_branch_on_merge` | `false` | Branches are deleted deliberately, see §6. |
| `homepage` | `""` | Never point at an upstream project's site. |
| `description` | one line, what it is | |
| `topics` | as appropriate | |

```sh
gh api -X PATCH repos/mortbrew/<repo> \
  -f default_branch=dev \
  -F has_issues=true -F has_wiki=true -F has_projects=true -F has_discussions=false \
  -F allow_squash_merge=true -F allow_merge_commit=true -F allow_rebase_merge=true \
  -F allow_auto_merge=true -F allow_update_branch=false -F delete_branch_on_merge=false \
  -f homepage=''
```

### Actions policy: allow `pull_request_target` for the auto-merge workflow

GitHub blocks `pull_request_target` by default in public repositories. The
Dependabot auto-merge workflow needs it because a `pull_request` run gets a
read-only token for a Dependabot PR and cannot enable auto-merge. This policy
allows only that event, only on that one workflow file; every other workflow
keeps the default policy.

```sh
gh api -X POST repos/mortbrew/<repo>/actions/policies --input - <<'JSON'
{
  "name": "Allow pull_request_target for dependabot-auto-merge",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/dependabot-auto-merge.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": {
        "allowed_events": ["pull_request_target"]
      }
    }
  ]
}
JSON
```

## 4. The rulesets

Two rulesets. "Protect main" is the safety net on the release branch. "Protect
dev's checks" is what makes a Dependabot auto-merge mean something: with no
required check on `dev`, auto-merge would merge on nothing at all.

Both are **rulesets**, not legacy branch protection, and both name their branch
**explicitly** — never `~DEFAULT_BRANCH`. The default branch is `dev`, so a
`~DEFAULT_BRANCH` ruleset would protect the wrong branch the moment the default
changes. That mistake has already happened once.

### Protect main

Create it with:

```sh
gh api -X POST repos/mortbrew/<repo>/rulesets --input - <<'JSON'
{
  "name": "Protect main",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["refs/heads/main"], "exclude": [] }
  },
  "rules": [
    { "type": "non_fast_forward" },
    { "type": "deletion" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "required_reviewers": [],
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false,
        "require_extra_approval_for_unattributed_changes": true,
        "allowed_merge_methods": ["merge", "squash", "rebase"]
      }
    },
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          { "context": "fmt" },
          { "context": "ci" },
          { "context": "msrv" },
          { "context": "CodeQL" }
        ]
      }
    }
  ]
}
JSON
```

To change an existing ruleset, `PUT` the same body to
`repos/mortbrew/<repo>/rulesets/<id>`.

What each rule buys:

- `non_fast_forward` — no force-push over published history.
- `deletion` — `main` cannot be deleted.
- `pull_request` — no direct push to `main`; it only moves by PR.
- `required_status_checks` — `fmt`, `ci`, `msrv` and `CodeQL` must pass first.

**`CodeQL` is required; `audit` is not.** CodeQL is the one check that reads
the code for security problems, so a pull request that introduces an alert
should not be mergeable. It is slow (about five minutes) but it does not flake:
it either finds something or it does not.

The context is `CodeQL`, not `analyze`. `analyze` is the workflow's job name and
only says the scan ran; `CodeQL` is the check GitHub's code scanning reports,
and it is the one that fails when there are new alerts. Requiring the wrong one
would gate merges on a job that passes even with alerts open.

`audit` and `udeps` stay out: `audit` fails on a RustSec advisory in a
dependency, which is usually fixed by a version bump rather than by the pull
request at hand, and a required check that blocks on someone else's CVE stops
releases for reasons the author cannot fix; `udeps` needs nightly and is a
hygiene signal, not a merge gate. §7 still says to read every check.

### Protect dev's checks

One rule and one bypass. `required_status_checks` is the gate a Dependabot
auto-merge waits on, and it is the same four checks as `main`. The admin bypass
keeps `dev` pushable by hand, which is how work lands today; Dependabot has no
bypass, so it can only merge green.

`strict_required_status_checks_policy` stays `false` so a stale Dependabot PR is
not stranded — nothing rebases it. The gap that leaves is closed on the other
side: `ci.yml`'s daily timer tests `dev`'s head whatever merged it.

```sh
gh api -X POST repos/mortbrew/<repo>/rulesets --input - <<'JSON'
{
  "name": "Protect dev's checks",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": { "include": ["refs/heads/dev"], "exclude": [] }
  },
  "bypass_actors": [
    { "actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always" }
  ],
  "rules": [
    {
      "type": "required_status_checks",
      "parameters": {
        "strict_required_status_checks_policy": false,
        "do_not_enforce_on_create": false,
        "required_status_checks": [
          { "context": "fmt" },
          { "context": "ci" },
          { "context": "msrv" },
          { "context": "CodeQL" }
        ]
      }
    }
  ]
}
JSON
```

`actor_id` 5 is the repository admin role. Without the bypass, a ruleset's
`required_status_checks` also blocks a plain push to `dev`, because a new commit
has no checks yet — and that would stop the one thing `dev` is for.

## 5. Security settings

All of these must be **on**:

| Setting | How |
| --- | --- |
| Secret scanning | on by default for public repos; verify |
| Secret scanning push protection | on |
| Dependabot alerts | `gh api -X PUT repos/mortbrew/<repo>/vulnerability-alerts` |
| Dependabot security updates | `gh api -X PUT repos/mortbrew/<repo>/automated-security-fixes` |
| CodeQL | the `codeql.yml` workflow in §2 |

```sh
gh api -X PUT repos/mortbrew/<repo>/vulnerability-alerts
gh api -X PUT repos/mortbrew/<repo>/automated-security-fixes
```

Verify with:

```sh
gh api repos/mortbrew/<repo> -q '.security_and_analysis'
```

`dependabot_security_updates` must read `enabled`, and `secret_scanning` and
`secret_scanning_push_protection` must both read `enabled`.

## 6. Branch hygiene

- Only `dev` and `main` live on origin between releases.
- A merged feature branch is deleted, locally and on origin.
- Before deleting a branch, record its SHA somewhere recoverable. Deleting a
  branch is a history rewrite from the reader's point of view, so it needs
  Toby's approval first (§8).
- After deleting branches, prune the local remote-tracking refs and remove the
  stale `branch.*` sections from `.git/config`:

```sh
git fetch origin --prune
git remote prune origin
for b in <deleted branches>; do git config --remove-section "branch.$b"; done
```

## 7. Before merging or releasing, read every check

The rulesets require `fmt`, `ci`, `msrv` and `CodeQL` on both branches. A pull
request can still merge with `audit` red, and it can merge with any check that is
not in that list. That has happened: a release PR merged while CodeQL was
failing, before it was required, because only the required three were looked at.

- Run `gh pr checks <n>` and read **all** of it, not just the required contexts.
  Anything not `pass` is a blocker until it is understood.
- A Dependabot PR merges itself, so no one reads its checks first. That is why it
  is capped at minor and patch bumps and a major one is left open — read a major
  exactly as you would read a hand-written PR.
- `codeql` failing means new code-scanning alerts. Read them with
  `gh api repos/mortbrew/<repo>/code-scanning/alerts?state=open` and fix or
  dismiss each one with a reason. Do not merge on top of them.
  Test-only alerts should not appear at all: `.github/codeql/codeql-config.yml`
  ignores `**/tests.rs`, which is why every `mod tests` lives in its own file.
  An alert in a `tests.rs` means the ignore stopped matching, not that the test
  needs changing.
- `audit` failing means a RustSec advisory in `Cargo.lock`. Bump the dependency;
  do not ignore it.

## 8. Ask before anything outward-facing

Anything a third party can see needs Toby's approval **before** it happens, not
after. Show the exact text or the exact command and wait.

- Public comments on issues and pull requests, and closing, reopening, labeling
  or assigning them. "Can we post a response to that issue?" is permission to
  *draft* one, not to publish it.
- Releases, tags, and pushes to `main`.
- Force-pushes, branch deletion, and anything that rewrites published history.

Local work — editing files, running tests, committing and pushing to `dev` —
does not need this approval.

## 9. Versions

`dev` carries a **prerelease** version: the number of the next release with a
`-dev` suffix, so `Cargo.toml` says `0.6.3-dev` rather than `0.6.2`. That is
deliberate: the version string is drawn on screen, so seeing `v0.6.3-dev`
confirms at a glance that the running binary is a build from source rather than
a released one.

The suffix is what lets one string do both jobs:

- Semver orders a prerelease *below* its release, so `0.6.2-dev < 0.6.2 < 0.6.3-dev`.
- The updater compares only the numeric core (`vibekit::update::version` strips
  everything after `-`), so `0.6.2-dev == 0.6.2`: no spurious "update available"
  on a source build.
- The number moves forward at each release instead of being reconciled after it.

### Which number to bump

After a release, `dev` goes up by **one patch** (`0.6.2` → `0.6.3-dev`). That is
the default and covers fixes and small features.

Bump the **minor** instead only when the release carries a big feature worth
announcing (`.6.x` → `.7.0-dev`). Bump the **major** only when an
on-disk format breaks — `config.toml`, the theme store, the pinned list — since
that needs migration code whatever semver says.

The rule exists so the number means something: a patch release that quietly
carried a headline feature makes the version lie about what is in it.

### Cutting a release

`dev` is always ahead of `main`, and that is the point: you code and commit on
`dev`, and `main` only ever holds what has shipped. Releasing does not touch
`dev` at all.

1. Pull request `dev` into `main` and merge it.
2. Tag the merge commit on `main` with the version you are shipping:
   `git tag -a v0.6.3 -m "boxvibe v0.6.3" <merge-sha> && git push origin v0.6.3`.
3. `release.yml` builds from that tag and sets `Cargo.toml` to the tag's
   version, so the binary reports `0.6.3` even though `dev` says `0.6.3-dev`.
4. Back on `dev`, bump by one patch (`0.6.3-dev` → `0.6.4-dev`) when you next
   touch the version, or leave it until the next release is in sight.

The tag must not carry a suffix: `release.yml` rejects one, because an archive
named `v0.6.3-dev` would ship a binary claiming to be a source build.

- Keep every bump in `Cargo.toml` only; `env!("CARGO_PKG_VERSION")` propagates it.
- Update `Cargo.lock` with `cargo update --workspace --offline`, never by hand.
- `CHANGELOG.md` sections are historical records of shipped releases, so they
  keep the version that shipped, without the suffix.
- Dependabot writes no changelog section, so the bumps worth mentioning are one
  Internal line in the next release, added by hand with the tag.
- The literal `"0.4.0"` in `src/snapshot.rs` is fabricated update data for the
  screenshots; leave it.
- A source build reporting no update available is expected, not a bug.

## 10. Verification

Run all of this. Every line must pass before the repo counts as set up.

```sh
# 1. Exactly two branches, and dev is the default.
gh api repos/mortbrew/<repo>/branches --paginate -q '.[].name'   # dev, main
gh api repos/mortbrew/<repo> -q '.default_branch'                # dev
gh api repos/mortbrew/<repo> -q '.allow_auto_merge'              # true

# 2. The rulesets protect main, and gate dev on the four checks.
gh api repos/mortbrew/<repo>/rulesets -q '.[].id' | while read id; do
  gh api repos/mortbrew/<repo>/rulesets/$id \
    -q '{name:.name, include:.conditions.ref_name.include, rules:[.rules[].type],
         required:[.rules[]|select(.type=="required_status_checks")|.parameters.required_status_checks[].context]}'
done
# expect: main -> pull_request and required_status_checks, required
#         ["fmt","ci","msrv","CodeQL"]; dev -> required_status_checks only,
#         the same four contexts, and a bypass for the repository admin role

# 3. The Actions policy allows pull_request_target only for the auto-merge workflow.
gh api 'repos/mortbrew/<repo>/actions/policies?has_parents=true' \
  -q '.policies[] | {name, enforcement, conditions, rules}'
# expect one active policy: workflow_path .github/workflows/dependabot-auto-merge.yml,
# restrict_action_events allowing pull_request_target

# 4. Security settings are on.
gh api repos/mortbrew/<repo> -q '.security_and_analysis'

# 5. Every workflow is valid YAML and passes actionlint.
actionlint .github/workflows/*.yml

# 6. The four checks are green on dev.
gh run list --branch dev --limit 4

# 7. No open code-scanning alerts.
gh api 'repos/mortbrew/<repo>/code-scanning/alerts?state=open' -q 'length'   # 0

# 8. The tree passes the checks locally, on the declared MSRV too.
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo +$(sed -n 's/^rust-version = "\(.*\)"/\1/p' Cargo.toml) build --locked

# 9. Nothing local is unpushed.
git log --oneline --all --not --remotes=origin | wc -l           # 0
```

## 11. Bringing a new repo up to this

1. Create the repo, then set the settings in §3, including the Actions policy
   that allows `pull_request_target` for the auto-merge workflow.
2. Push `dev` and `main`. Make `dev` the default **before** creating the
   ruleset, so the ruleset's explicit `refs/heads/main` is unambiguous.
3. Add the files in §2. Fix the crate name in `release.yml`.
4. Create both rulesets in §4.
5. Turn on the security settings in §5.
6. Push to `dev` and wait for `ci`, `audit` and `codeql` to go green. Fix
   whatever they find — a new repo almost always has formatting and clippy
   drift, and the declared `rust-version` is usually wrong.
7. Run §10. Do not call the repo set up until every line passes.
