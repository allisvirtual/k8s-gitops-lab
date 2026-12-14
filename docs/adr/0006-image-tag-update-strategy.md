# ADR-006: Image tag update strategy

- **Status**: Accepted
- **Date**: 2026-12-14
- **Jira**: KAN-31

## Context

Since ADR-004, CI builds every change to `demo-api/` and pushes it to GHCR
with the tag `0.0.0-g` plus the short commit SHA. Nothing then tells the
cluster about that tag: it is copied into `config/values/local.yaml` by hand.
That is the last manual step between a commit and a running release.

For the pull path the tag has to end up in Git, because `config/` on `master`
is what ArgoCD follows. For the push path it has to end up in the
`helm upgrade` call. How that happens decides what pull-side lead time
measures (see [quality criteria](../quality-criteria.md)), so the choice is
made before the deploy jobs are built, not after.

Requirements:

- Git stays the single source of truth for the pull path.
- Both paths are triggered by the same CI run, at the same moment, with the
  same tag, so the comparison stays fair.
- No cluster credentials in CI for the pull path; that is what makes it pull.
- No new long-lived secrets.

## Decision

The CI workflow writes the tag itself. After the image job, two jobs start in
parallel from the same run:

- **Pull path:** a job on a GitHub-hosted runner sets `image.tag` in
  `config/values/local.yaml` to the new tag and commits it to `master` with
  the built-in `GITHUB_TOKEN`. ArgoCD picks the commit up as usual.
- **Push path:** a job on the self-hosted runner runs `helm upgrade` with the
  same values file and `--set image.tag=` the new tag.

## Options considered

- **CI commits the tag to `config/`** (chosen): Git stays the source of truth,
  the change is visible and revertible in history, and no extra component is
  added. Both paths start from the same workflow run.
- **ArgoCD Image Updater**: a separate controller that polls the registry and
  updates the tag. It adds a second polling loop (registry, then Git) on the
  pull side only, so pull lead time would measure two delays against one on the
  push side. In its default mode it also overrides the tag inside ArgoCD rather
  than in Git, which breaks the source of truth.
- **CI sets the tag on the ArgoCD Application** (`argocd app set`): CI would need
  access to the cluster, which turns the pull path into a push path.
- **A mutable tag such as `latest`**: ArgoCD sees no change in Git, `/version`
  can no longer be traced to a commit, and `git revert` has nothing to revert.
- **Flux image automation**: built for exactly this, but ADR-005 chose ArgoCD.
- **Keep the manual tag change**: the pull path would stay manual while the
  push path is automated, which is not the comparison the research question
  asks for.

## Consequences

- The tag commit job needs `contents: write` in the workflow; the image job
  keeps `packages: write`. Still no stored secrets.
- No CI loop: commits made with `GITHUB_TOKEN` do not start new workflow runs,
  and the path filter in `ci.yml` ignores `config/` anyway.
- Every release adds a bot commit to `master`. On the pull path, recovering
  from a bad release means reverting that commit.
- If a person pushes between the code commit and the tag commit, the tag push
  is rejected. The job pulls with rebase and retries before failing.
- The `master` ruleset only blocks deletion and force pushes, so the bot can
  push directly. If a pull request rule is ever added, this needs a bypass for
  the workflow.
- For a short time the push release runs the new tag while
  `config/values/local.yaml` still holds the old one. Both paths end on the same
  tag once the commit lands.
- Pull-side lead time includes the commit job plus the ArgoCD polling interval
  (up to about 3 minutes). The polling interval stays the known bias it already
  was; this choice adds no second one.
