<!-- markdownlint-disable -->

# Hardening Report: gradle--gradle-build-action/v3.4.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **gradle--gradle-build-action/v3.4.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite step references an action by a mutable tag instead of a full 40-character commit SHA: `uses: gradle/actions/setup-gradle@v3.4.2`. Pin it to a commit SHA, with the tag kept as a comment.

Locations:

- `action.yml:223`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned gradle/actions/setup-gradle@v3.4.2 to dbbdc275be76ac10734476cc723d82dfe7ec6eda (# v3.4.2) in action.yml line 223.

