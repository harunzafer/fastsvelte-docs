---
description: "Keep your FastSvelte dependencies up to date with Dependabot, and learn when to upgrade and test them yourself."
keywords: "fastsvelte dependencies, dependabot, uv upgrade, npm update, dependency management, major version upgrade"
---

# Upgrading Dependencies

Most dependency updates don’t need to interrupt what you’re working on. FastSvelte already runs checks on every pull request, so you can let Dependabot find routine updates and use those checks to see what’s ready to merge. When an update needs a code change or more testing than CI covers, you can take it over locally.

## Automate routine updates with Dependabot

Dependabot is GitHub’s free tool for opening pull requests that update your dependencies. The useful part isn’t just that it finds newer versions. It puts the changes in a pull request, where FastSvelte’s existing CI workflow (`.github/workflows/ci.yml`) can test them before they reach `main`. You don’t have to check each package for releases or install every proposed update locally just to see whether it builds.

There are two kinds of updates worth enabling:

- Security updates help you respond to known vulnerabilities by proposing a fix when one is available.
- Version updates keep dependencies from falling behind even when there’s no security issue. Making those updates regularly gives you smaller changes to review instead of one big catch-up later.

### Turn on security updates

In your GitHub repository, go to **Settings → Advanced Security** and enable **Dependabot alerts** and **Dependabot security updates**.

Alerts tell you when GitHub finds a known vulnerability in a dependency. Security updates take the next step: when Dependabot can apply a fix, it opens a pull request. Review these ahead of routine updates so a security fix doesn’t sit in the same queue as ordinary version bumps.

### Schedule version updates

Security updates only respond to known vulnerabilities. For everything else, create `.github/dependabot.yml` and push it to `main`. This configuration checks the backend, frontend, and landing page weekly:

```yaml
version: 2
updates:
  - package-ecosystem: uv
    directory: /backend
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
    versioning-strategy: lockfile-only
    groups:
      backend-minor-patch:
        update-types: [minor, patch]
      backend-major:
        update-types: [major]

  - package-ecosystem: npm
    directory: /frontend
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
    groups:
      frontend-minor-patch:
        update-types: [minor, patch]
      frontend-major:
        update-types: [major]

  - package-ecosystem: npm
    directory: /landing
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
    groups:
      landing-minor-patch:
        update-types: [minor, patch]
      landing-major:
        update-types: [major]
```

The weekly schedule controls how often Dependabot checks. The seven-day cooldown controls how new a release can be before Dependabot proposes it. That gives the package community some time to catch a bad release without making you wait for security updates, which aren’t subject to the cooldown.

Within each folder, minor and patch updates are grouped separately from major upgrades. That way, one breaking upgrade doesn’t have to hold up a batch of routine fixes. The backend also uses `lockfile-only` so routine updates can refresh `uv.lock` without raising the minimum versions declared in `pyproject.toml`.

### Use CI to decide what needs a closer look

When a Dependabot pull request comes in, start with the checks at the bottom of the PR. FastSvelte installs the proposed dependencies and runs:

- Frontend and landing: `npm run check` for type checks, `npm run lint` for formatting and lint checks, and `npm run build`.
- Backend: `uv run ruff check .` for linting and `uv run pytest` for tests.

If the checks pass and the diff looks like the update you expect, you can usually merge a routine update without testing it again locally. If a check fails, open the logs to see what failed before deciding whether the update needs a code change or a rerun.

For a major upgrade, treat green CI as a starting point, not the whole review. The workflow doesn’t run the frontend test suite or the backend tests that need a database. Run the relevant tests locally before merging, especially if the upgrade touches a part of the app those CI checks don’t exercise.

## Know what changes when you update a dependency

`pyproject.toml` and `package.json` describe which versions your project allows. The lockfiles, `uv.lock` and `package-lock.json`, record the exact versions an install should use. Committing the lockfiles means your machine and CI can install the same versions.

That distinction explains why some updates change only a lockfile: the newer version already fits the declared range. If the version you want falls outside that range, change the declaration as well and commit it alongside the updated lockfile.

## Upgrade the backend by hand

Use `uv` when you want to update the backend locally, whether you’re refreshing everything or isolating a change to one package:

```bash
cd backend

# Update everything within the declared constraints
uv sync --upgrade

# Or update one dependency
uv lock --upgrade-package package_name
uv sync

# Run the backend tests
uv run pytest
```

The smoke tests in `backend/test/smoke/` cover app startup, database connectivity, and API functionality. Tests that need PostgreSQL skip when it’s unavailable, so a passing run doesn’t necessarily mean the database tests ran. If the change could affect database behavior, start PostgreSQL with `docker compose up db -d` from `backend` before running `uv run pytest`.

## Upgrade the frontend or landing page by hand

Start with `npm outdated` to see what’s behind. Then use `npm update` to move to newer versions within the ranges already declared in `package.json`. This is the manual equivalent of a routine update: refresh the installed versions, then run the checks for the app you changed.

```bash
# Frontend
cd frontend
npm outdated
npm update
npm run build && npm run check && npm run lint && npm run test

# Landing page, which has no test suite by default
cd ../landing
npm outdated
npm update
npm run build && npm run check && npm run lint
```

Commit the updated `package-lock.json` for each app you changed so CI and other contributors install the versions you tested.

### Handle major upgrades one at a time

A major upgrade may change an API your code relies on. If the target version is outside your declared range, `npm update` won’t move you to it. Review the package’s migration notes, then use `npm-check-updates` to preview and apply the change to `package.json`.

```bash
# Install once
npm install -g npm-check-updates

# From the project root, choose the app you're upgrading
cd frontend  # or cd landing

# Preview the proposed change, then apply it
ncu package_name
ncu -u package_name
npm install

npm run build && npm run check && npm run lint
npm run test  # frontend only
```

Replace `package_name` with the dependency you’re upgrading. Leaving it out of `ncu -u` can update multiple declarations at once. For a major upgrade, keeping the change to one dependency and one app makes it easier to tell what broke if a check fails.

The frontend smoke tests live in `frontend/src/tests/smoke/` and run with `npm run test`. They don’t need the backend running. The landing page doesn’t have tests by default; if you want to add them, run `npx sv add vitest` from `landing`. Once you’ve verified the upgrade, commit `package.json` and `package-lock.json` together with any code changes the new version required.