<!-- markdownlint-disable -->

# Hardening Report: codecov--codecov-action/v7.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **codecov--codecov-action/v7.2.0** was hardened automatically. 11 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Set safe directory' step puts a GitHub expression straight into the run script: `git config --global --add safe.directory "${{ github.workspace }}"`. The next line already does the same thing safely with "$GITHUB_WORKSPACE", so this line should be removed.

Locations:

- `action.yml:221`

### script-injection (severity: high)

Rule (b): unquoted environment variable expansion in the 'Action version' step: `CC_ACTION_VERSION=$(cat ${GITHUB_ACTION_PATH}/src/version)`. The composite action inherits its environment, so this should be quoted: "${GITHUB_ACTION_PATH}/src/version".

Locations:

- `action.yml:214`

### script-injection (severity: high)

Rule (b): unquoted environment variable expansion in the 'Upload coverage to Codecov' step: `run: ${GITHUB_ACTION_PATH}/dist/codecov.sh`. It should be quoted: "${GITHUB_ACTION_PATH}/dist/codecov.sh".

Locations:

- `action.yml:317`

### github-env-injection (severity: high)

The 'Get and set token' step writes values to $GITHUB_ENV without the required `printf '%s' ... | tr -d '\n\r'` sanitization. The sources are untrusted: CC_OIDC_TOKEN (steps.oidc.outputs.result), INPUT_CODECOV_TOKEN (env.CODECOV_TOKEN) and INPUT_TOKEN (inputs.token). The offending lines are `echo "CC_TOKEN=$CC_OIDC_TOKEN" >> "$GITHUB_ENV"` and `echo "CC_TOKEN=$INPUT_CODECOV_TOKEN" >> "$GITHUB_ENV"`, and for INPUT_TOKEN, `echo "$INPUT_TOKEN" | tr -d '\n'`. That last one only strips \n, not \r, and doesn't use the printf form. A newline in any of these values could inject extra environment variables.

Locations:

- `action.yml:257`
- `action.yml:261`
- `action.yml:267`

### github-env-injection (severity: high)

The 'Override branch for forks' step writes untrusted values to $GITHUB_ENV without sanitizing them. TOKENLESS comes from github.event.pull_request.head.label, which the attacker controls in a fork PR, and CC_BRANCH comes from inputs.override_branch or the head label. Offending lines: `echo "TOKENLESS=$TOKENLESS" >> "$GITHUB_ENV"` and `echo "CC_BRANCH=$CC_BRANCH" >> "$GITHUB_ENV"`. Neither is passed through `printf '%s' ... | tr -d '\n\r'` first.

Locations:

- `action.yml:285`
- `action.yml:288`

### github-env-injection (severity: high)

The 'Override commits and pr for pull requests' step writes CC_SHA (inputs.override_commit or github.event.pull_request.head.sha) and CC_PR (inputs.override_pr or github.event.number) to $GITHUB_ENV without sanitizing them. Offending lines: `echo "CC_SHA=$CC_SHA" >> "$GITHUB_ENV"` and `echo "CC_PR=$CC_PR" >> "$GITHUB_ENV"`. Neither is passed through `printf '%s' ... | tr -d '\n\r'` first.

Locations:

- `action.yml:307`
- `action.yml:308`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_OIDC_TOKEN in step "Get and set token" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:257`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $INPUT_CODECOV_TOKEN in step "Get and set token" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:261`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_BRANCH in step "Override branch for forks" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:288`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_SHA in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:307`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_PR in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:308`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-unsanitized-env-write

**Notes:**

action.yml: removed the duplicate safe.directory line that put the github.workspace expression into the script (the $GITHUB_WORKSPACE line is kept). Quoted ${GITHUB_ACTION_PATH} in the Action version step and in the codecov.sh call, which is now run: '"${GITHUB_ACTION_PATH}/dist/codecov.sh"'. Every value written to $GITHUB_ENV (CC_TOKEN from the OIDC token, env token or input token, TOKENLESS, CC_BRANCH, CC_SHA, CC_PR) now goes through printf '%s' | tr -d '\n\r' first. The step's logic and the variable names it sets are unchanged.

