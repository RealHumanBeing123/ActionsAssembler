# ActionsAssembler

Like cURL Craft, but for GitHub Actions workflows, and still offline. The HTML file is all that you need.

Pick a job, choose your options, and get a ready-to-use workflow file (YAML) that updates as you go. Nothing is sent anywhere: the page makes no network requests.

Workflows covered:
- Testing your code: Node.js (npm, Yarn or pnpm), Python (pytest or unittest, optional Ruff), Go, Java (Maven or Gradle), .NET and Rust (format, Clippy, tests), each with optional versions lists and a "run on Linux, Windows and macOS" switch.
- Shipping things: build and push a Docker image (GitHub's registry or Docker Hub, optional ARM builds and build caching), publish a website to GitHub Pages, create a GitHub release when you push a tag, publish to npm, and publish to PyPI.
- Housekeeping: close stale issues and pull requests, auto-merge small Dependabot updates, or run your own commands on a schedule.
- Triggers for all of them: pushes (with branch and tag filters), pull requests, published releases, a cron schedule, the manual "Run workflow" button, and cancelling older runs.

<img width="812" height="966" alt="aa1" src="https://github.com/user-attachments/assets/a57d20e1-de77-40b0-8864-8e7a7f1cd506" />

Beyond the options themselves:

- Explanation panel: it breaks the file into parts and says what each one does. Optional comments inside the file itself help you learn.

- Quick-start recipes: 13 examples such as tests on three operating systems, pytest on two Python versions, a Docker image on ghcr.io, Pages, releases, npm and PyPI publishing, stale issues and a nightly script.

- Safer defaults: the workflow token is read-only unless a job really needs more, action versions are pinned to an exact commit with the version in a comment (or plain version tags if you prefer), the checkout doesn't keep the access token on disk, and every job has a time limit.

- Warnings and setup notes: secrets typed into the file, bad cron schedules, unknown machine names, missing lock files or `packageManager` lines, and the one-time steps outside the file (Pages source setting, npm token, PyPI Trusted Publisher, Docker Hub secrets, allowing auto-merge).

Action versions and commit IDs were looked up on 3 December 2026. They will age, so let Dependabot (version updates for GitHub Actions) keep them current once the file is in your repository. I ran every combination I could think of through `actionlint` and checked each action's inputs against its own `action.yml`. I could not run the workflows on GitHub itself, so read the file before you commit it.

Less common things (reusable workflows, container jobs, services, deployment environments with approvals, self-hosted runner labels, many third-party actions) are left out. Edit the YAML for those.

Just open `ActionsAssembler.html` in any browser. It works with no internet connection. Save the result as `.github/workflows/<name>.yml` in your repository.
