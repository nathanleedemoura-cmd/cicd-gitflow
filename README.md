# wxO CI/CD — git-flow (branch per environment)

A watsonx Orchestrate HR agent (`cicd_gf_hr_agent`) that ships **dev → uat → prod**, with one
long-lived branch per environment. GitHub Actions deploys each branch to its own wxO instance
and runs the ADK evaluations (`orchestrate evaluations`) as the tests.

## How a change moves

| Step | You do | The pipeline does | wxO instance |
|---|---|---|---|
| 1 | Branch `feature/x` off `dev`, bump `VERSION`, open a **PR into `dev`** | deploy + **full test suite** (required check, results posted on the PR) | dev |
| 2 | Merge the PR | deploy again so dev matches the `dev` branch | dev |
| 3 | Open a **PR `dev` → `uat`** and merge it | promotion check (only `dev`, and only if it passed) → deploy + **full test suite** | UAT |
| 4 | Open a **PR `uat` → `prod`** and merge it | promotion check (only `uat`, only if it passed, new `VERSION`) → creates a **draft release** | — (nothing deployed yet) |
| 5 | **Publish the draft release** | waits for **approval** → deploy + smoke tests | prod |

Why prod is two steps: in wxO, tools go live as soon as they are imported (only agents have
draft/live). So nothing is imported into prod until a person publishes the release and approves it.

## Ship only some of what's in UAT (`release/*`)

When UAT holds several changes and only some are ready:

1. `git checkout -b release/1.2.0 origin/prod` — start from what prod has now.
2. Bring in only what's ready: `git cherry-pick <commit>` for each change, or
   `git checkout origin/uat -- <file>` for whole files. Bump `VERSION`.
3. Open a **PR into `prod`**. It is deployed to the UAT instance and fully tested on its own.
4. Merge → draft release → publish + approve → prod. Then merge the back-merge PRs
   (`prod` → `uat`, `prod` → `dev`) linked in the run summary.

Works best when each change lives in its own commits (and ideally its own files).

## Hotfix

1. Branch `hotfix/x` off **`prod`**, fix, bump `VERSION` (patch), open a **PR into `prod`**.
2. The PR is deployed to the UAT instance and fully tested before it can merge.
3. Merge → draft release → publish + approve → prod.
4. The run summary links two PRs to merge the fix back down: `prod` → `uat` and `prod` → `dev`.

## Rollback

Run **3 · Prod** by hand on the `prod` branch with an earlier tag (e.g. `v1.0.0`).

## Layout

```
agents/      agent YAML                  tests/        full evaluation suite
tools/       Python tools + mock data    tests/smoke/  smoke tests (run in prod)
scripts/     login, deploy, warm-up, gate VERSION      the version the next release gets
.github/workflows/  1-dev.yml · 2-uat.yml · 3-prod.yml · _deploy-and-evaluate.yml (shared steps)
```

## Setup

- Branches `dev` (default), `uat`, `prod`, each protected: changes only by pull request, with a required check.
- GitHub Environments `dev`, `uat`, `production`, each with secrets `WXO_URL` and `WXO_API_KEY`
  for its own wxO instance. `production` requires a reviewer.
