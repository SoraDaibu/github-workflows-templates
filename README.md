# GitHub Workflows Templates

Reusable GitHub Actions workflows for PR automation.

## Available Workflows

### 1. Auto Label by Commit Prefixes

Automatically labels PRs based on conventional commit prefixes (feat, fix, docs, etc.).

**Usage:**

```yaml
# .github/workflows/auto-label.yml
name: Auto label PRs
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  label:
    uses: SoraDaibu/github-workflows-templates/.github/workflows/reusable-auto-labeling.yml@v1
```

**Customization:**

You can override the default label mappings:

```yaml
jobs:
  label:
    uses: SoraDaibu/github-workflows-templates/.github/workflows/reusable-auto-labeling.yml@v1
    with:
      type_labels: >
        {
          "feat": "feature",
          "fix": "bugfix",
          "docs": "documentation",
          "style": "style",
          "refactor": "refactor",
          "test": "testing",
          "chore": "chore"
        }
```

**Default mappings:**
- `feat` → `enhancement`
- `fix` → `bug`
- `perf` → `performance`
- `docs` → `documentation`
- `test` → `test`
- `ci` → `ci`
- `refactor` → `refactor`
- `breaking` → `breaking change`

### 2. Auto Author Assign

Automatically assigns the PR author as the assignee.

**Usage:**

```yaml
# .github/workflows/auto-assign.yml
name: Auto assign PR author
on:
  pull_request_target:
    types: [opened, reopened]

jobs:
  assign:
    uses: SoraDaibu/github-workflows-templates/.github/workflows/reusable-auto-assign.yml@v1
```

**Note:** This workflow uses `pull_request_target` for security reasons, as it needs write access to PRs from forks.

## Version Pinning

It's recommended to pin to a specific version:

```yaml
# Pin to a specific version
uses: SoraDaibu/github-workflows-templates/.github/workflows/reusable-auto-labeling.yml@v1

# Or use latest from main (not recommended for production)
uses: SoraDaibu/github-workflows-templates/.github/workflows/reusable-auto-labeling.yml@main
```

## Contributing

Feel free to open issues or PRs to improve these workflows.

## License

MIT
