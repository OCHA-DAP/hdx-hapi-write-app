# CLAUDE.md

`CONTRIBUTING.md` is the single source for how to set up, test, lint, migrate and release HWA. Follow it, and update it rather than this file.

- Don't commit or push. Leave changes uncommitted for the developer to review, commit and push on a branch, with a pull request into `main`. Don't add AI attribution to commit messages or pull request descriptions. See [Branches, commits and pull requests](CONTRIBUTING.md#branches-commits-and-pull-requests).
- Upgrading hapi-schema: follow [Upgrading hapi-schema](CONTRIBUTING.md#upgrading-hapi-schema).
- Dependabot PRs: follow [Dependabot PRs](CONTRIBUTING.md#dependabot-prs).
- `pip`, `alembic`, `pytest` and `ruff` run in the `hwa` Docker container (`docker/docker-compose.yml`), not on the host.
