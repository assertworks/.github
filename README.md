# Assertworks community

Shared standards for test-first, evidence-driven open source software.

[Assertworks](https://assertworks.com) · [Projects](https://github.com/assertworks?tab=repositories) · [Contact](mailto:contact@assertworks.com)

## Start here

| Resource | Purpose |
| --- | --- |
| [Contributing](CONTRIBUTING.md) | Propose a focused change and provide reproducible evidence. |
| [Code of conduct](CODE_OF_CONDUCT.md) | Participate respectfully and report concerns. |
| [Security policy](SECURITY.md) | Report suspected vulnerabilities privately. |
| [Bug report](.github/ISSUE_TEMPLATE/bug_report.yml) | Record observed behavior, expected behavior, and reproduction steps. |
| [Feature request](.github/ISSUE_TEMPLATE/feature_request.yml) | Describe a user problem, measurable success, and the smallest useful change. |
| [Pull request template](PULL_REQUEST_TEMPLATE.md) | Explain the change, validation, compatibility, and limitations. |

## How these defaults work

GitHub uses the supported community files in this public `.github` repository for Assertworks repositories that do not supply their own equivalents. Repository-specific guidance takes precedence. Local issue templates or template configuration replace the shared issue-template set.

These files are presented by GitHub; they are not copied into every repository or included in its clone. Build commands, required checks, branch protection, supported versions, and release policies remain project-specific.

## Starting a new project

1. Write a short README explaining the problem, intended users, project status, installation, and a working example.
2. Add an explicit license to that repository. Check the licenses of imported code and dependencies.
3. Define observable acceptance criteria and the smallest meaningful test that proves the intended behavior.
4. Document the exact development and test commands. Record limits and checks that have not run.
5. Configure relevant CI and branch rules around checks that actually exist. Require passing evidence for the commit being merged.
6. Configure dependency alerts, secret protection, and private vulnerability reporting where available.
7. Publish releases with versioned changes and support information appropriate to the project.

## License

The original text and templates in this community repository are available under the [MIT License](LICENSE). This does not license other Assertworks repositories; each project must contain its own license. Assertworks names and brand marks are not granted as trademarks by this license.
