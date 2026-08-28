# Extract Maven Version

Extracts the project version from a `pom.xml` file using Maven. Works correctly even with multi-module projects, parent poms, and properties (e.g. `${revision}`), since resolution is done by Maven itself rather than by text parsing.

## Prerequisites

The calling job must already have Java and Maven available (e.g. via `actions/setup-java`).

## Inputs

| Name       | Description                     | Required | Default     |
|------------|----------------------------------|:--------:|------------|
| `pom-path` | Path to the `pom.xml` file       | No       | `pom.xml`  |

## Outputs

| Name      | Description                          |
|-----------|--------------------------------------|
| `version` | The version extracted from `pom.xml` |

## Usage example

```yaml
steps:
  - uses: actions/checkout@v7.0.1

  - uses: actions/setup-java@v5.7.0
    with:
      distribution: 'temurin'
      java-version: '21'

  - name: Extract version
    id: version
    uses: hopelesscoder/extract-maven-version@0.0.1
    with:
      pom-path: 'pom.xml'

  - name: Print Version
    run: echo "Version: ${{ steps.version.outputs.version }}"
```

## Notes

- In multi-module projects, extraction is run with `--non-recursive`, so only the version of the specified `pom.xml` is read (typically the root/parent).
