# pgsereno/workflows

Shared reusable GitHub Actions workflows for psg2 projects — Blacksmith CI +
Vercel deploy. **Public on purpose:** GitHub Free blocks private→private
reusable-workflow access across an org, and public reusable workflows are
callable by private repos for free. Only workflow _logic_ lives here; every
secret stays in the caller's private repo and is passed at runtime.

## Workflows

### `ci-pnpm.yml`

pnpm/Turbo monorepo CI on Blacksmith, in one job (Blacksmith bills each job
rounded up to the minute): secrets scan (gitleaks binary), lint, format,
type-check, knip, Postgres test and build, one install, Turbo cache. Every check
runs even after an earlier one fails.

```yaml
name: CI
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
  workflow_dispatch:
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    # The Dependabot batch routine re-runs CI on its own batch PR.
    if: github.actor != 'dependabot[bot]'
    uses: pgsereno/workflows/.github/workflows/ci-pnpm.yml@main
    # Optional overrides for repos that drift from the template:
    # with:
    #   node-version: "22"     # tuneline
    #   run-test: false        # promos (no test job)
    #   run-knip: false        # promos (no knip)
    #   postgres-image: "postgres:18"   # fga4postgres wants PG18
    #   test-db-schema: migrate         # migrations carry SQL push can't see
    #   runner: blacksmith-2vcpu-ubuntu-2404-arm   # ARM: 37% cheaper per minute, but
    #   # tests ran 2x slower in Nov 2026 (splitz 166s vs 82s), so it billed about the same
```

No `push` trigger: PRs are rebased on `main` before merging and Vercel builds
`main`, so a second full run after the merge mostly repeats the PR's.

### `deploy-vercel.yml`

Deploys from CI via the Vercel CLI (build runs on Vercel, so Neon preview
branching + migrations behave exactly like a Git-triggered deploy). PR → preview,
push to `main` → production. Uploads a single tarball (`--archive=tgz`).

The deploy logic lives in the composite action [`.github/actions/vercel-deploy`](.github/actions/vercel-deploy) (`deploy.sh`, plus [sticky-pull-request-comment](https://github.com/marocchino/sticky-pull-request-comment) for the PR comment), which a job can also use directly after checkout and installing the CLI. The job fails as soon as Vercel reports a final state other than `READY` (e.g. `BLOCKED`: the commit author is not on the Vercel team, see [Troubleshoot project collaboration](https://vercel.com/docs/deployments/troubleshoot-project-collaboration)), or after `ready-timeout-minutes`.

```yaml
name: Deploy
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true
jobs:
  deploy:
    uses: pgsereno/workflows/.github/workflows/deploy-vercel.yml@main
    with:
      vercel-org-id: team_xxx       # from .vercel/project.json (not secret)
      vercel-project-id: prj_xxx
    secrets:
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}   # synced from 1Password via env-sync
```

## Prerequisites in each caller repo

- Repo lives in the `pgsereno` org with the **Blacksmith GitHub App** installed.
- `VERCEL_TOKEN` repo secret — synced from 1Password: `env-sync github-secrets`.
- A `bun` variant (`ci-bun.yml`) will be added when the first bun repo
  (finances-tracker) is migrated.
