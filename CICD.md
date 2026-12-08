
# CI/CD Workflow Documentation

## 1. Overview

This repository uses GitHub Actions to automate the continuous integration (CI) process for Apache Commons Lang. The workflow is defined in `.github/workflows/ci.yml` and is named **Apache Commons Lang CI**.

Its main purpose is to automatically build the project and run its test suite whenever changes are pushed or a pull request targets the `master` branch.

## 2. Workflow Triggers

The workflow runs automatically on:

- **Push:** when commits are pushed to the `master` branch.
- **Pull request:** when a pull request targets the `master` branch.

This allows changes to be checked continuously before they are integrated.

## 3. Execution Environment

The workflow runs on a GitHub-hosted `ubuntu-latest` runner.

It performs the following setup operations:

1. Checks out the repository source code using `actions/checkout`.
2. Installs and configures Eclipse Temurin JDK 17 using `actions/setup-java`.
3. Enables Maven dependency caching to reduce download time in subsequent workflow runs.

Each GitHub-hosted job runs in an isolated environment, helping prevent dependencies on the developer's local machine.

## 4. Build and Test

The workflow executes:

```bash
mvn --batch-mode -Duser.timezone=UTC clean test
```

This command:

- `clean`: removes previous build output.
- `test`: compiles the project and executes its automated tests.
- `--batch-mode`: runs Maven without interactive prompts.
- `-Duser.timezone=UTC`: sets the JVM timezone to UTC for consistent test execution.

The explicit UTC setting addresses timezone-dependent test differences observed in the local development environment.

## 5. Reproducibility and Code Quality

Automated testing provides fast feedback when a change introduces a regression. The workflow uses a defined JDK version and a consistent timezone to make test execution more predictable.

Maven dependency caching improves efficiency without replacing the build or test process.

The workflow uses the minimum repository permission required for this task:

```yaml
permissions:
  contents: read
```

If a build or test step fails, GitHub Actions marks the workflow run as failed, allowing the developer to inspect the logs and investigate the problem.

## 6. Verification

The custom **Apache Commons Lang CI** workflow was successfully executed on GitHub Actions after commit `d9b42a3`.

The successful run confirms that the workflow can check out the repository, configure JDK 17, and complete the Maven build and test command.
