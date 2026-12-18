<!-- markdownlint-disable -->

# Hardening Report: gradle--gradle-build-action/v3.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **gradle--gradle-build-action/v3.4.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite step references an action by a mutable version tag rather than a 40-character commit SHA: `uses: gradle/actions/setup-gradle@v3.4.1`.

Locations:

- `action.yml:223`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

In action.yml line 223, I pinned gradle/actions/setup-gradle@v3.4.1 to its full commit SHA, 31ae3562f68c96d481c31bc1a8a55cc1be162f83, and kept a '# v3.4.1' comment so the version stays readable. lookup_action_sha supplied the SHA. I haven't run a new analysis pass to confirm the finding is cleared. The README.md examples also have tag references, but I left them alone because they are documentation and not part of the finding.

