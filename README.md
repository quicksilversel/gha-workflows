# Reusable GitHub Actions Workflows

A collection of reusable GitHub Actions workflows for NPM and Python (uv) projects.

## Workflows

### NPM Workflows

#### npm-build.yml

General TypeScript/JavaScript build workflow.

```yaml
jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-build.yml@main
    with:
      node-version: '20'           # optional, default: '20'
      working-directory: '.'       # optional, default: '.'
      build-command: 'npx tsc --noEmit'  # optional, default: 'npx tsc --noEmit'
```

#### npm-lint.yml

Parallel linting with ESLint, Stylelint, and Prettier.

```yaml
jobs:
  lint:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-lint.yml@main
    with:
      node-version: '20'     # optional, default: '20'
      working-directory: '.' # optional, default: '.'
      eslint: true           # optional, default: true
      stylelint: false       # optional, default: false
      prettier: true         # optional, default: true
```

#### npm-jest.yml

Jest testing with caching.

```yaml
jobs:
  test:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-jest.yml@main
    with:
      node-version: '20'       # optional, default: '20'
      working-directory: '.'   # optional, default: '.'
      test-args: '--coverage'  # optional, default: ''
```

#### npm-vitest.yml

Vitest testing with caching.

```yaml
jobs:
  test:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-vitest.yml@main
    with:
      node-version: '20'                  # optional, default: '20'
      working-directory: '.'              # optional, default: '.'
      test-command: 'npx vitest run'      # optional, default: 'npx vitest run'
```

#### next-build.yml

Next.js build with `.next/cache` caching.

```yaml
jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/next-build.yml@main
    with:
      node-version: '20'     # optional, default: '20'
      working-directory: '.' # optional, default: '.'
```

---

### Python (uv) Workflows

#### python-uv-build.yml

Python build using uv.

```yaml
jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-build.yml@main
    with:
      python-version: '3.12'     # optional, default: '3.12'
      working-directory: '.'     # optional, default: '.'
      build-command: 'uv build'  # optional, default: 'uv build'
```

#### python-uv-lint.yml

Parallel linting with Black, Flake8, and Mypy.

```yaml
jobs:
  lint:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-lint.yml@main
    with:
      python-version: '3.12'  # optional, default: '3.12'
      working-directory: '.'  # optional, default: '.'
      black: true             # optional, default: true
      flake8: true            # optional, default: true
      mypy: true              # optional, default: true
```

#### python-uv-pytest.yml

Pytest testing using uv.

```yaml
jobs:
  test:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-pytest.yml@main
    with:
      python-version: '3.12'         # optional, default: '3.12'
      working-directory: '.'         # optional, default: '.'
      test-command: 'uv run pytest'  # optional, default: 'uv run pytest'
```

---

## Full Example

### NPM Project

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-build.yml@main

  lint:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-lint.yml@main
    with:
      eslint: true
      prettier: true

  test:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-jest.yml@main
    with:
      test-args: '--coverage'
```

### Next.js Project

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/next-build.yml@main

  lint:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-lint.yml@main

  test:
    uses: quicksilversel/gha-workflows/.github/workflows/npm-vitest.yml@main
```

### Python Project

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-build.yml@main

  lint:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-lint.yml@main
    with:
      black: true
      flake8: true
      mypy: false

  test:
    uses: quicksilversel/gha-workflows/.github/workflows/python-uv-pytest.yml@main
    with:
      test-command: 'uv run pytest --cov'
```
