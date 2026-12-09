# CI/CD: Course Notes

**CI/CD** = **Continuous Integration** + **Continuous Delivery / Continuous Deployment**

> The YAML examples use **GitHub Actions** syntax. GitLab CI/CD uses the same ideas with different keywords.

---

## CI: Continuous Integration

- Developers merge their changes into a shared branch (like `main`) often, and every push or pull request is verified automatically: **install → lint → test → build**, on a clean machine every time.
- The goal is to make sure the new code works with the code already on the shared branch, doesn't break anything, and can be merged safely.

## CD: Continuous Delivery / Continuous Deployment

- **Continuous Delivery:** everything that passes CI is packaged and ready to ship. A human still decides when it goes to production (for example, by pressing a button).
- **Continuous Deployment:** everything that passes CI goes to production **automatically**, with no human step.

## Why CI/CD?

The idea of CI/CD is to avoid human mistakes and questions like:

- Who will deploy?
- Does the deployer's machine have the same configuration needed to build the new release?
- Are there mismatches between dependency versions?

We also don't want to depend on one person's machine. The pipeline runs the same steps on a clean machine every time, so problems are caught on every change instead of at release time.

---

## A pipeline, end to end

```
Trigger  ──▶  Runner  ──▶  Jobs / Steps  ──▶  Artifact
```

---

## Triggers

**When should the pipeline run?** On push, pull request, tag, schedule, or by hand (`workflow_dispatch`).

| Trigger | When it runs |
|---|---|
| `push` | Every push to a branch you care about (one run per push, even if the push has several commits) |
| `pull_request` | Verifies a change **before** it's merged. The highest-value trigger |
| Tags | When a version tag like `v1.4.0` is pushed. In GitHub Actions this is `push` with a `tags:` filter; there's no separate `tag` event |
| `schedule` | On a timer, written as a cron expression in UTC: nightly builds, dependency audits |
| `workflow_dispatch` | A human presses the **Run workflow** button to start the pipeline |

### Syntax example

```yaml
on:
  push:
    branches: [main, dev]
    tags: ['v*']            # also run when a tag like v1.4.0 is pushed
  pull_request:
  schedule:
    - cron: '0 2 * * *'     # every night at 02:00 UTC
  workflow_dispatch:
```

> **Note:** `pull_request:` with nothing after it runs for pull requests to **any** branch, whenever a PR is opened, reopened, or gets new commits. It runs **before** the merge, not after.

---

## Runners

**Whose computer runs the pipeline?**

### Hosted runners

The platform gives you a fresh virtual machine for every job (Ubuntu, Windows, or macOS). Zero setup. Free on public repos; on private repos you get free minutes every month, then you're billed per minute. Examples: GitHub-hosted runners (GitHub Actions), GitLab-hosted runners (GitLab CI/CD).

```yaml
runs-on: ubuntu-latest      # this is the syntax
```

### Self-hosted runners

You install the runner program on your own machine, and it registers itself with GitHub or GitLab. Useful for private networks, big caches, or special hardware (like GPUs). You set up and maintain the machine yourself.

```yaml
runs-on: [self-hosted, gpu]   # these are labels, not machine names
```

- `self-hosted` is a label every self-hosted runner gets automatically; `gpu` is a custom label you give your runner.
- The job runs on a runner that has **all** the listed labels.
- **Warning:** don't use self-hosted runners on public repos. Anyone who opens a pull request could run code on your machine.
- In GitLab, you pick runners with `tags:` instead of `runs-on:`.

---

## Jobs

- Units of work. By default, jobs run **in parallel**.
- Each job gets its own machine, so files from one job don't exist in another (use artifacts to pass them).
- `needs:` chains jobs when order matters, by making one job depend on another. For example, `test` waits for `build`:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "building..."

  test:
    needs: build            # starts only after build succeeds
    runs-on: ubuntu-latest
    steps:
      - run: echo "testing..."
```

If a job listed in `needs` fails, the jobs that depend on it are skipped.

---

## Steps

- The commands inside a job. They run **in order**, on the same machine, so they share the same files.
- You can write your own steps with `run:`, or use ready-made ones (called **actions**) from the GitHub Marketplace with `uses:`.

```yaml
steps:
  - uses: actions/checkout@v4       # ready-made action: get the repo's code
  - uses: actions/setup-node@v4     # ready-made action: install Node.js
    with:
      node-version: 24
  - run: npm ci                     # your own command: install dependencies
  - run: npm test                   # your own command: run the tests
```

> Pin each action to a version (like `@v4`), and check the action's Marketplace page for the latest one.

---

## Secrets

- Passwords, API keys, and tokens are **never** written in the code or the pipeline file. You store them encrypted in the platform's settings (for the repo, organization, or environment).
- They're injected at runtime, only where the pipeline references them:

```yaml
- run: ./deploy.sh
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
```

- The platform hides secrets in the job logs (they show up as `***`). This isn't perfect: if a secret is changed (for example, base64-encoded), it can leak, so never print secrets.
- Pull requests from forks don't get your secrets.

---

## Artifacts

- The files you choose to keep after the pipeline finishes: build outputs (binaries, packages), test results, coverage reports.
- On hosted runners, the machine is deleted when the job ends, and every file on it goes with it. Anything you need later must be uploaded as an artifact or pushed somewhere else.
- Artifacts are also how you pass files from one job to another, since each job has its own machine.
- They're kept for a limited time (90 days by default on GitHub; you can change it).
- Docker images are usually pushed to a container registry (like Docker Hub or GitHub Container Registry), not saved as pipeline artifacts.
- The run's logs and any caches you save also stay after the pipeline ends.

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: dist
    path: dist/
```
