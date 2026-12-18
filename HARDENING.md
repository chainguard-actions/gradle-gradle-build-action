<!-- markdownlint-disable -->

# Hardening Report: gradle--gradle-build-action/v3.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **gradle--gradle-build-action/v3.5.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite action step uses a mutable version tag instead of a full 40-character commit SHA: `uses: gradle/actions/setup-gradle@v3.5.0`. Pin it to a commit SHA, with the tag in a comment (e.g. `@<sha> # v3.5.0`).

Locations:

- `action.yml:223`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned gradle/actions/setup-gradle@v3.5.0 to d9c87d481d55275bb5441eef3fe0e46805f9ef70 (resolved via lookup) with the tag kept in a comment in action.yml line 223.

