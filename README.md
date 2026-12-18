# Ministry of Justice Template Repository

[![Ministry of Justice Repository Compliance Badge](https://github-community.service.justice.gov.uk/repository-standards/api/template-repository/badge)](https://github-community.service.justice.gov.uk/repository-standards/template-repository)

[![Open in Dev Container](https://raw.githubusercontent.com/ministryofjustice/.devcontainer/refs/heads/main/contrib/badge.svg)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/ministryofjustice/template-repository)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/ministryofjustice/template-repository)

Use this repository as a starting point for a Ministry of Justice GitHub repository.

## Start using the template

1. Create your repository from this template.
1. Add a clear repository description and replace this README with documentation for your project.
1. Replace every `template-repository` occurrence in [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json), [`apm.yml`](apm.yml), and this README with your repository name.
1. Grant repository access to GitHub teams rather than individual users. Give at least one team Admin permissions and link it to the appropriate parent team where possible.
1. Update [`.github/CODEOWNERS`](.github/CODEOWNERS) for the teams or users responsible for reviewing changes.
1. Review [`.github/dependabot.yml`](.github/dependabot.yml) and remove or add package ecosystems as needed.
1. Apply the [MOJ GitHub Repository Standards](https://github-community.service.justice.gov.uk/repository-standards/guidance).

## Development

Using a development container or GitHub Codespaces is optional but recommended. The supported development container provides GitHub CLI, the Agent Package Manager (APM), Astral tools such as `uv` and `uvx`, pre-commit, and the recommended VS Code extensions.

For more information, see the [MOJ development container documentation](https://github.com/ministryofjustice/.devcontainer).

When a development container or GitHub Codespace is created:

- `apm install --frozen` installs the pinned agent instructions and tools.
- `uvx pre-commit install` installs the repository's pre-commit hooks.

Before committing, run:

```shell
uvx pre-commit run --all-files
```

If you do not use the development container or GitHub Codespaces, manage pre-commit, APM and GitHub CLI separately. Their installation and maintenance in other environments are outside the scope of this repository.

## Included tooling and standards

- APM configuration through [`apm.yml`](apm.yml) and [`apm.lock.yaml`](apm.lock.yaml).
- Development container configuration in [`.devcontainer/`](.devcontainer/).
- Dependabot coverage for APM, development containers, GitHub Actions and pre-commit dependencies.
- GitHub Actions locked to verified commits in [`.github/workflows/actions.lock`](.github/workflows/actions.lock).
- Gitleaks, YAML and JSON validation, whitespace checks and lockfile maintenance through pre-commit.

The shipped workflows use reusable workflows from [`ministryofjustice/actions`](https://github.com/ministryofjustice/actions):

- CodeQL and Zizmor check pull requests and pushes to the default branch.
- Dependency review and GitHub Actions lockfile verification check pull requests.
- OpenSSF Scorecard runs after changes to the default branch and on a weekly schedule, every Monday at 06:30 UTC.

An optional [Super-Linter workflow](https://github.com/ministryofjustice/actions/tree/main/docs/workflows/super-linter) is available for repositories that need additional linting.
