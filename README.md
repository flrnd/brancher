# Brancher

## Overview

**Brancher** is a CLI tool that creates Git branches from tasks managed in external project management systems such as GitHub Issues, Jira and GitLab.

The goal is to streamline the developer workflow by allowing developers to start work on tasks directly from their project management system while automatically generating clean, consistent branch names.

Example:

```bash
brancher start 42
```

Result:

```text
branch 42-something-does-not-work created
```

Branch names are derived from provider task data using configurable naming strategies.

## Goals

### Primary Goals

- Simple CLI workflow
- Clean and consistent branch naming from provider tasks
- Extensible provider system
- Team-friendly repository configuration
- Secure token handling
- Provider-independent branch naming strategies

### Non-Goals (v1)

- Complex project board workflows
- OAuth authentication
- Plugin systems
- Interactive TUI interfaces

## Core Features

- Initialize repository configuration
- Automatically detect repository information from Git remotes
- Fetch tasks from a configured provider
- List available tasks
- Create Git branches from provider task data
- Generate consistent branch names using configurable strategies
- Provider abstraction for future integrations
- Shell autocompletion

## CLI Commands

```text
Create git branches from project tasks

Usage:
  brancher [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  init        Initialize brancher configuration
  start       Create a branch from a task
  tasks       List available tasks from the provider

Flags:
  -h, --help   help for brancher

Use "brancher [command] --help" for more information about a command.
```

### Initialize Repository

```bash
brancher init
```

Creates repository configuration in:

```text
.brancher/config.yml
```

Brancher detects repository information from the Git remote and prompts the user to configure the provider and project details.

### List Tasks

```bash
brancher tasks
```

Lists available tasks from the configured provider.

Example:

```text
12  Fix login bug
15  Something does not work
22  Improve caching
```

### Start Work on a Task

```bash
brancher start <task-id>
```

Retrieves the selected task from the configured provider and creates a local Git branch using the configured branch naming strategy.

Example:

```bash
brancher start 15
```

Generated branch:

```text
15-something-does-not-work
```

### Shell Completion

Brancher provides shell autocompletion scripts through the `completion` command.

```bash
brancher completion --help
```

## Repository Configuration

Brancher stores project configuration inside the repository.

```text
.brancher/
  config.yml
```

Example:

```yaml
provider: github
project:
    owner: flrnd
    repo: brancher
branch:
    strategy: title
```

| Field | Description |
| --- | --- |
| `provider` | Task provider identifier |
| `project.owner` | Repository owner or organization |
| `project.repo` | Repository name |
| `branch.strategy` | Branch naming strategy |

All four fields are required.

This configuration is safe to commit and intended to be shared across teams.

## Token Handling

Brancher **does not store authentication tokens in repository configuration files**.

Authentication credentials are provided through environment variables.

For GitHub:

```bash
export BRANCHER_GITHUB_TOKEN=xxxx
```

Provider environment variables follow this naming convention:

```text
BRANCHER_<PROVIDER>_TOKEN
```

Brancher also supports loading environment variables from `.env` files.

Example:

```dotenv
BRANCHER_GITHUB_TOKEN=xxxx
```

Do not commit `.env` files containing authentication credentials to version control.

If a required environment variable is missing, Brancher exits with an error.

Example:

```text
Error: missing required environment variable: BRANCHER_GITHUB_TOKEN
```

## Configuration Philosophy

Configuration is separated into two concerns:

| Type | Location | Purpose |
| --- | --- | --- |
| Repository configuration | `.brancher/config.yml` | Shared project settings |
| Secrets | Environment variables | Authentication |

This separation helps prevent accidental credential leaks while allowing repository configuration to be versioned and shared across teams.

## Supported Providers

Brancher currently supports GitHub.

| Provider | Identifier | Status |
| --- | --- | --- |
| GitHub | `github` | Implemented |
| Jira | `jira` | Not implemented |
| GitLab | `gitlab` | Not implemented |

### GitHub

The GitHub provider uses the GitHub Issues API to retrieve tasks.

Current functionality:

- List open issues
- Retrieve individual issues by ID
- Exclude pull requests from task listings
- Reject pull requests when retrieving individual tasks

Task listings are currently limited to the first 100 open issues.

## Provider Architecture

Brancher uses a **provider abstraction** to support multiple project management systems without coupling the CLI or branch generation logic to a specific provider.

Providers convert their API data into a common internal task representation.

```text
Task
 ├─ ID
 ├─ Title
 ├─ Labels
 ├─ State
 └─ URL
```

Example:

```text
ID: 42
Title: Something does not work
Labels: bug
State: open
URL: https://github.com/myorg/myrepo/issues/42
```

Providers are registered through a provider registry and instantiated through a provider factory.

This allows additional providers to be introduced without modifying the core CLI workflow.

For details about provider interfaces, registration and implementation, see the [technical specification](docs/spec.md).

## Branch Naming

Branch names are generated from provider task data using a configurable, provider-independent strategy.

### Supported Strategies

| Strategy | Format |
| --- | --- |
| `title` | `<task-id>-<title-slug>` |

The `title` strategy is currently the only implemented branch naming strategy.

### Title Strategy

The strategy combines the task identifier with a normalized version of the task title.

Example:

```text
Task ID: 42
Task title: Something does not work
```

Generated branch:

```text
42-something-does-not-work
```

The naming strategy is designed to work with different task identifier formats.

For example, a provider using prefixed task identifiers could produce:

```text
proj-123-implement-github-task-provider
```

### Generation Rules

The task title is normalized according to the following rules:

1. Convert to lowercase.
2. Normalize Unicode characters.
3. Treat common separators as word boundaries.
4. Collapse repeated separators into a single hyphen.
5. Trim leading and trailing separators.

The task identifier is also normalized to lowercase.

Example:

```text
Task ID: 28
Task title: bug(cli): Start command doesnt parse issue naming properly
```

Generated branch:

```text
28-bug-cli-start-command-doesnt-parse-issue-naming-properly
```

### Task Title Conventions

Brancher does not require teams to follow a specific task title convention.

However, teams that want more expressive and consistent branch names may benefit from structured task titles:

```text
type(scope): summary
```

Examples:

```text
feat(provider): implement GitHub task provider
fix(cli): print each task on its own line
refactor(branch): separate parsing from slug generation
```

These conventions are optional and are not interpreted as structured metadata by the current naming strategy.

## Git Integration

Brancher uses the `go-git` library to perform Git operations.

Git operations are implemented in Go without requiring an external dependency on the system Git binary.

The Git driver abstracts repository operations from the rest of the application, allowing Git functionality to be developed and tested independently.

## Initialization Workflow

```bash
brancher init
```

Steps:

1. Detect the Git repository.
2. Detect the `origin` remote.
3. Parse the repository owner and name from the remote URL.
4. Prompt the user for provider and project details.
5. Create `.brancher/config.yml`.

Remote autodetection is currently required. Fully manual repository configuration during initialization is not implemented yet.

## Example Workflow

Clone a repository:

```bash
git clone https://github.com/myorg/myrepo.git
cd myrepo
```

Configure the authentication token:

```bash
export BRANCHER_GITHUB_TOKEN=xxxx
```

Initialize Brancher:

```bash
brancher init
```

List available tasks:

```bash
brancher tasks
```

Start working on a task:

```bash
brancher start 42
```

Generated branch:

```text
42-something-does-not-work
```

Once initialized, the repository configuration can be committed and shared with other developers. Each developer provides their own authentication credentials.

## Development

Build the project:

```bash
make build
```

Run the tests:

```bash
make test
```

The project uses GitHub Actions to validate builds and tests on pull requests and pushes to `main`.

## Future Enhancements

### Provider Expansion

Support additional project management systems:

- Jira
- GitLab
- Linear
- Trello

### Branch Strategies

Introduce additional naming strategies that support different team conventions and workflows.

For example:

```text
feature/provider/42-implement-github-task-provider
fix/28-payment-timeout
```

Structured naming strategies may interpret task titles following the `type(scope): summary` convention.

### Interactive Task Selection

Explore integration with fuzzy search tools such as `fzf` to allow developers to select tasks interactively.

### Smart Commit Messages

Generate commit messages from provider task data.

Example:

```text
fix: login timeout (#42)
```

### Authentication Helpers

Explore additional authentication mechanisms, including OAuth and operating system keychains.

### Repository Initialization

Support fully manual repository configuration when remote information cannot be detected.

## Design Principles

Brancher is built around the following principles:

- **Simplicity first**
- **Extensible architecture**
- **Secure credential handling**
- **Minimal dependencies**
- **Provider-independent workflows**
- **Unix-style CLI design**

## Documentation

- [Technical specification](docs/spec.md) — Architecture, design decisions and implementation contracts.
- [Current implementation](docs/current.md) — Implementation status and known limitations.

## Status

Brancher is under active development.

The current implementation supports repository initialization, GitHub issue retrieval, task listing, branch name generation and Git branch creation.

Additional providers, naming strategies and workflow improvements are planned.
