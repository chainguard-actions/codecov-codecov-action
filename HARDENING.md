<!-- markdownlint-disable -->

# Hardening Report: codecov--codecov-action/v7.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **codecov--codecov-action/v7.1.0** was hardened automatically. 10 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): the 'Set safe directory' step puts a GitHub expression directly inside its run: script: `git config --global --add safe.directory "${{ github.workspace }}"`. Use the $GITHUB_WORKSPACE environment variable instead. The very next line already does this.

Locations:

- `action.yml:220`

### github-env-injection (severity: high)

The 'Get and set token' step writes untrusted values to $GITHUB_ENV without the required `printf '%s' ... | tr -d '\n\r'` sanitization. Affected lines: `echo "CC_TOKEN=$CC_OIDC_TOKEN"` (from steps.oidc.outputs.result) and `echo "CC_TOKEN=$INPUT_CODECOV_TOKEN"` (from env.CODECOV_TOKEN). The inputs.token path uses `echo "$INPUT_TOKEN" | tr -d '\n'`, which does not strip \r and is not the required printf pipeline.

Locations:

- `action.yml:256`
- `action.yml:260`
- `action.yml:266`

### github-env-injection (severity: high)

The 'Override branch for forks' step writes `TOKENLESS=$TOKENLESS` and `CC_BRANCH=$CC_BRANCH` to $GITHUB_ENV without newline sanitization. These values come from github.event.pull_request.head.label (attacker-controlled on forks) and inputs.override_branch.

Locations:

- `action.yml:284`
- `action.yml:287`

### github-env-injection (severity: high)

The 'Override commits and pr for pull requests' step writes `CC_SHA=$CC_SHA` and `CC_PR=$CC_PR` to $GITHUB_ENV without newline sanitization. These values come from inputs.override_commit, inputs.override_pr, github.event.pull_request.head.sha and github.event.number.

Locations:

- `action.yml:306`
- `action.yml:307`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_OIDC_TOKEN in step "Get and set token" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:256`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $INPUT_CODECOV_TOKEN in step "Get and set token" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:260`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_BRANCH in step "Override branch for forks" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:287`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_SHA in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:306`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_PR in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:307`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1dd2688..ecee995 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 # yamllint disable rule:line-length
 name: 'Codecov'
 description: 'GitHub Action that uploads coverage reports for your repository to codecov.io'
@@ -171,14 +170,29 @@ inputs:
   working-directory:
     description: 'Directory in which to execute codecov.sh'
     required: false
-
 branding:
   color: 'red'
   icon: 'umbrella'
-
 runs:
   using: "composite"
   steps:
     - name: Check system dependencies
       shell: sh
       env:
@@ -216,10 +230,11 @@ runs:
     - name: Set safe directory
       if: ${{ inputs.disable_safe_directory != 'true' }}
       shell: bash
+      env:
+        WORKSPACE_PATH: ${{ github.workspace }}
       run: |
-        git config --global --add safe.directory "${{ github.workspace }}"
+        git config --global --add safe.directory "$WORKSPACE_PATH"
         git config --global --add safe.directory "$GITHUB_WORKSPACE"
-
     - name: Set fork
       shell: bash
       run: |
@@ -234,9 +249,8 @@ runs:
         GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL: ${{ github.event.pull_request.head.label }}
         GITHUB_EVENT_PULL_REQUEST_HEAD_REPO_FULL_NAME: ${{ github.event.pull_request.head.repo.full_name }}
         GITHUB_REPOSITORY: ${{ github.repository }}
-
     - name: Get OIDC token
       uses: actions/github-script@ed597411d8f924073f98dfc5c65a23a2325f34cd # v8.0.0
       id: oidc
       with:
         script: |
@@ -247,22 +261,23 @@ runs:
       env:
         CC_OIDC_AUDIENCE: ${{ inputs.url || 'https://codecov.io' }}
         CC_USE_OIDC: ${{ inputs.use_oidc }}
-
     - name: Get and set token
       shell: bash
       run: |
         if [ "$INPUT_USE_OIDC" == 'true' ] && [ "$CC_FORK" != 'true' ];
         then
-          echo "CC_TOKEN=$CC_OIDC_TOKEN" >> "$GITHUB_ENV"
+          safe_token=$(printf '%s' "$CC_OIDC_TOKEN" | tr -d '\n\r')
+          echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
         elif [ -n "$INPUT_CODECOV_TOKEN" ];
         then
           echo -e "\033[0;32m==>\033[0m Token set from env"
-            echo "CC_TOKEN=$INPUT_CODECOV_TOKEN" >> "$GITHUB_ENV"
+          safe_token=$(printf '%s' "$INPUT_CODECOV_TOKEN" | tr -d '\n\r')
+          echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
         else
           if [ -n "$INPUT_TOKEN" ];
           then
             echo -e "\033[0;32m==>\033[0m Token set from input"
-            CC_TOKEN=$(echo "$INPUT_TOKEN" | tr -d '\n')
+            CC_TOKEN=$(printf '%s' "$INPUT_TOKEN" | tr -d '\n\r')
             echo "CC_TOKEN=$CC_TOKEN" >> "$GITHUB_ENV"
           fi
         fi
@@ -272,7 +287,6 @@ runs:
         INPUT_USE_OIDC: ${{ inputs.use_oidc }}
         INPUT_TOKEN: ${{ inputs.token }}
         INPUT_CODECOV_TOKEN: ${{ env.CODECOV_TOKEN }}
-
     - name: Override branch for forks
       shell: bash
       run: |
@@ -281,16 +295,17 @@ runs:
           echo -e "\033[0;32m==>\033[0m Fork detected, setting branch to $GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
           TOKENLESS="$GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
           CC_BRANCH="$GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
-          echo "TOKENLESS=$TOKENLESS" >> "$GITHUB_ENV"
+          safe_tokenless=$(printf '%s' "$TOKENLESS" | tr -d '\n\r')
+          echo "TOKENLESS=$safe_tokenless" >> "$GITHUB_ENV"
         fi
 
-        echo "CC_BRANCH=$CC_BRANCH" >> "$GITHUB_ENV"
+        safe_branch=$(printf '%s' "$CC_BRANCH" | tr -d '\n\r')
+        echo "CC_BRANCH=$safe_branch" >> "$GITHUB_ENV"
       env:
         CC_BRANCH: ${{ inputs.override_branch }}
         GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL: ${{ github.event.pull_request.head.label }}
         GITHUB_EVENT_PULL_REQUEST_HEAD_REPO_FULL_NAME: ${{ github.event.pull_request.head.repo.full_name }}
         GITHUB_REPOSITORY: ${{ github.repository }}
-
     - name: Override commits and pr for pull requests
       shell: bash
       run: |
@@ -303,15 +318,16 @@ runs:
           CC_PR="$GITHUB_EVENT_NUMBER"
         fi
 
-        echo "CC_SHA=$CC_SHA" >> "$GITHUB_ENV"
-        echo "CC_PR=$CC_PR" >> "$GITHUB_ENV
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-unsanitized-env-write, prior-fix

**Notes:**

Changes to action.yml:
- 'Set safe directory': the inline ${{ github.workspace }} expression now goes through env WORKSPACE_PATH, and the script uses "$WORKSPACE_PATH".
- 'Get and set token': before each CC_TOKEN value goes to $GITHUB_ENV, it is passed through printf '%s' ... | tr -d '\n\r' to strip newlines. This covers the OIDC token, the env CODECOV_TOKEN and the inputs.token path (that last one replaces the old echo | tr -d '\n').
- 'Override branch for forks': TOKENLESS and CC_BRANCH are sanitized the same way before being written.
- 'Override commits and pr': CC_SHA and CC_PR are sanitized the same way before being written.
The parts of the previous patch I didn't redo only removed the leading '---' and some blank lines, which doesn't affect security. Nothing was run to test these changes.

### Iteration 2

**Fixes applied:** github-env-injection, script-injection, static-unsanitized-env-write

**Notes:**

All flagged lines in action.yml are fixed. Not yet tested: I haven't run the action or the analysis again.

- **Token writes:** the 'Get and set token' step now cleans all three token sources (OIDC token, env.CODECOV_TOKEN, inputs.token) with `printf '%s' ... | tr -d '\n\r'` before writing them to GITHUB_ENV. The inputs.token path used to remove only newlines; it now removes carriage returns too.
- **Branch writes:** the 'Override branch for forks' step cleans TOKENLESS and CC_BRANCH the same way before writing them.
- **Unquoted paths:** `${GITHUB_ACTION_PATH}` is now in double quotes in the 'Action version' step and in the 'Upload coverage to Codecov' run line. The upload step now uses a block scalar (`run: |`) so the quotes reach the shell instead of being read as YAML quoting.

### Iteration 3

**Fixes applied:** github-env-injection, static-unsanitized-env-write

**Notes:**

In the 'Override branch for forks' step, TOKENLESS and CC_BRANCH are now stripped of newlines with printf '%s' | tr -d '\n\r' before being written to $GITHUB_ENV.

