# ADR-004: CI platform and container registry

- **Status**: Accepted
- **Date**: 2026-12-11
- **Jira**: KAN-24

## Context

After experiment 1 both delivery paths start by hand: the image is built on the
developer machine, imported into k3d with `k3d image import`, and then either
deployed with `helm upgrade` (push) or picked up by ArgoCD after a manual tag
change in `config/` (pull). A comparison between an automated pull path and a
manual push path is not the comparison the research question asks for.

Experiment 2 therefore needs a pipeline that starts both paths from the same
commit, and a registry the cluster pulls from instead of a manual import. The
registry also has to work for AKS, where there is no local Docker to import
from. The repository is public and the budget is student credit, so the
pipeline and registry should cost nothing and need no long-lived secrets.

## Decision

GitHub Actions as CI platform and GitHub Container Registry (GHCR) as registry.
The workflow `.github/workflows/ci.yml` runs the tests and pushes the image to
`ghcr.io/allisvirtual/demo-api` on every push to `master` that touches the
application. Deploy jobs will run on a self-hosted runner, because a hosted
runner cannot reach a cluster on the local machine.

## Options considered

- **GitHub Actions** (chosen): the code already lives on GitHub (ADR-001), so CI
  sits next to it with no mirror or extra account. Free for public
  repositories, and it authenticates to GHCR with the built-in `GITHUB_TOKEN`.
  A self-hosted runner can be added for jobs that need to reach k3d.
- **GitLab CI on Fontys GitLab**: named in the original project plan, and I
  have run my own GitLab Runner before. It would need the repository mirrored to
  GitLab, which adds a hop between the push and the pipeline and makes lead time
  harder to interpret.
- **Azure DevOps Pipelines**: integrates well with AKS, but adds a third
  platform and account for a cluster that only exists during short validation
  runs.
- **GHCR** (chosen): free for public images, same account and token as the
  pipeline, reachable from both k3d and AKS.
- **Docker Hub**: free tier, but a separate account with its own token stored as
  a secret, and anonymous pulls are rate limited.
- **Azure Container Registry**: closest to AKS, but it costs money for as long as
  it exists and is destroyed with the rest of the cloud environment after every
  session.
- **No registry, keep `k3d image import`**: works locally, impossible on AKS and
  a manual step on every deployment.

## Consequences

- One string is both the image tag and what `/version` reports:
  `0.0.0-g` plus the short commit SHA. It has to be a valid semantic version,
  because MSBuild reads the `VERSION` build argument as the package version.
- No secrets are stored for CI: the workflow only uses `GITHUB_TOKEN`, with
  `packages: write` granted in the workflow file.
- A new GHCR package is private by default. It has to be made public once, so
  the cluster can pull without an image pull secret.
- The chart and values still point at the locally imported image. Switching
  them to GHCR, and how CI updates the tag in `config/`, are separate steps; the
  tag update strategy gets its own ADR.
- Build and test run on GitHub-hosted runners, where queue time varies. Both
  paths share the same build, so the noise is the same on both sides, but it is
  part of the measured lead time.
