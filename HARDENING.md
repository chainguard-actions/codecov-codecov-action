<!-- markdownlint-disable -->

# Hardening Report: codecov--codecov-action/v7.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **codecov--codecov-action/v7.1.1** was hardened automatically. 11 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) is violated in the 'Set safe directory' step. A GitHub expression is placed straight into the run: script: `git config --global --add safe.directory "${{ github.workspace }}"`. Use the $GITHUB_WORKSPACE env var instead; the next line in the step already does.

Locations:

- `action.yml:220`

### script-injection (severity: high)

Rule (b) is violated: environment variables are expanded without quotes. In the 'Action version' step: `CC_ACTION_VERSION=$(cat ${GITHUB_ACTION_PATH}/src/version)`. In the 'Upload coverage to Codecov' step: `run: ${GITHUB_ACTION_PATH}/dist/codecov.sh`. Quote both as "${GITHUB_ACTION_PATH}/...".

Locations:

- `action.yml:214`
- `action.yml:318`

### github-env-injection (severity: high)

The 'Get and set token' step writes untrusted values to $GITHUB_ENV without the required sanitization. `echo "CC_TOKEN=$CC_OIDC_TOKEN"` uses steps.oidc.outputs.result and `echo "CC_TOKEN=$INPUT_CODECOV_TOKEN"` uses env.CODECOV_TOKEN; neither has newlines stripped. The inputs.token branch uses `echo ... | tr -d '\n'`, which leaves carriage returns in and is not the required `printf '%s' ... | tr -d '\n\r'` pipeline.

Locations:

- `action.yml:258`
- `action.yml:262`
- `action.yml:267`

### github-env-injection (severity: high)

The 'Override branch for forks' step writes `TOKENLESS=$TOKENLESS` and `CC_BRANCH=$CC_BRANCH` to $GITHUB_ENV without sanitization. Both values come from github.event.pull_request.head.label (which the PR author controls) or from inputs.override_branch. A value containing a newline can inject arbitrary environment variables.

Locations:

- `action.yml:286`
- `action.yml:289`

### github-env-injection (severity: high)

The 'Override commits and pr for pull requests' step writes `CC_SHA=$CC_SHA` and `CC_PR=$CC_PR` to $GITHUB_ENV without sanitization. The values come from inputs.override_commit, inputs.override_pr and github.event.* fields.

Locations:

- `action.yml:308`
- `action.yml:309`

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
index 1dd2688..6405f54 100644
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
+        SAFE_DIRECTORY: ${{ github.workspace }}
       run: |
-        git config --global --add safe.directory "${{ github.workspace }}"
+        git config --global --add safe.directory "$SAFE_DIRECTORY"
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
@@ -247,23 +261,24 @@ runs:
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
-            echo "CC_TOKEN=$CC_TOKEN" >> "$GITHUB_ENV"
+            safe_token=$(printf '%s' "$INPUT_TOKEN" | tr -d '\n\r')
+            echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
           fi
         fi
       env:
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
 
-        echo "CC_SH
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-unsanitized-env-write, prior-fix

**Notes:**

Changes in action.yml: the github.workspace expression now reaches the script through a SAFE_DIRECTORY env var instead of sitting in the run: script. The two ${GITHUB_ACTION_PATH} paths are now in double quotes. Every value written to $GITHUB_ENV (CC_TOKEN from all three sources, TOKENLESS, CC_BRANCH, CC_SHA, CC_PR) is now cleaned with printf '%s' | tr -d '\n\r' first. This repeats the previous harden's patch.

### Iteration 2

**Fixes applied:** github-env-injection, static-unsanitized-env-write

**Notes:**

Rewrote the corrupted 'Override branch for forks' step in action.yml to match upstream: TOKENLESS and CC_BRANCH are set from the PR head label on forks. I removed the duplicate unsanitized writes and kept only the writes cleaned with printf '%s' | tr -d '\n\r'. In 'Override commits and pr for pull requests', CC_SHA and CC_PR are now cleaned the same way before being written to $GITHUB_ENV. I also repaired corruption from an earlier pass in 'Get and set token': a truncated 'then' line and a stray 'V"' after "$GITHUB_ENV".

