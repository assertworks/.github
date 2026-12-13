# Contributing to Assertworks

Useful contributions include reproducible bug reports, focused code changes, tests, clearer documentation, and feedback grounded in actual use. Read the project's README and repository-specific guidance first.

## Propose a change

Search existing issues. Describe the problem, who it affects, and the observable result that would count as success. For substantial changes, discuss scope and compatibility in an issue before implementation.

## Develop a focused change

1. Start from the current default branch.
2. Keep the change focused on one problem.
3. For behavior changes, add or update a meaningful test. For bug fixes, demonstrate that the regression test fails before the fix and passes afterward where practical.
4. Implement the smallest clear solution.
5. Refactor while preserving the intended behavior.

Choose tests according to risk. Use end-to-end tests when correctness depends on the complete workflow. Documentation-only changes generally need a content and link review, rather than new automated tests.

Follow the project's conventions. Avoid unrelated formatting, speculative abstractions, and unnecessary dependencies.

## Open a pull request

Explain the problem, what changed, and why. Link the relevant issue. List the checks you ran and their results, including the tested commit when available.

Call out checks you could not run, known limitations, and compatibility or migration requirements. Distinguish observed results from assumptions.

Remove credentials, personal data, and confidential information from examples, logs, screenshots, and fixtures. Report suspected vulnerabilities through [the security policy](https://github.com/assertworks/.github/blob/main/SECURITY.md).

## Review

Keep discussion respectful and respond with evidence. Reviewers should be able to understand the change and reproduce the relevant checks. Maintainers may request smaller scope or additional evidence before merging.

## Licensing

Follow the license in the repository receiving your contribution. Do not copy material that you do not have permission to contribute. This community repository's license does not determine the license of other Assertworks projects.
