<!-- markdownlint-disable -->

# Hardening Report: codecov--codecov-action/v5.5.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **codecov--codecov-action/v5.5.5** was hardened automatically. 17 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) broken in step 'Check system dependencies': an expression is placed directly in the shell script: `if [ "${{ inputs.skip_validation }}" != "true" ]; then`. Pass it in through an env: variable and use it double-quoted.

Locations:

- `action.yml:191`

### script-injection (severity: high)

Rule (b) broken in step 'Action version': an inherited env var is expanded without quotes: `CC_ACTION_VERSION=$(cat ${GITHUB_ACTION_PATH}/src/version)`. Quote it: "${GITHUB_ACTION_PATH}/src/version".

Locations:

- `action.yml:208`

### script-injection (severity: high)

Rule (a) broken in step 'Set safe directory': an expression is placed directly in the shell script: `git config --global --add safe.directory "${{ github.workspace }}"`. The next line already does the same thing safely with "$GITHUB_WORKSPACE".

Locations:

- `action.yml:214`

### script-injection (severity: high)

Rule (a) broken in step 'Get and set token': several expressions are placed directly in the shell script: `if [ "${{ inputs.use_oidc }}" == 'true' ]`, `elif [ -n "${{ env.CODECOV_TOKEN }}" ]`, `echo "CC_TOKEN=${{ env.CODECOV_TOKEN }}" >> "$GITHUB_ENV"`, `if [ -n "${{ inputs.token }}" ]` and `CC_TOKEN=$(echo "${{ inputs.token }}" | tr -d '\n')`.

Locations:

- `action.yml:248`
- `action.yml:251`
- `action.yml:254`
- `action.yml:256`
- `action.yml:259`

### script-injection (severity: high)

Rule (b) broken in step 'Upload coverage to Codecov': an inherited env var is expanded without quotes: `run: ${GITHUB_ACTION_PATH}/dist/codecov.sh`. Quote it: "${GITHUB_ACTION_PATH}/dist/codecov.sh".

Locations:

- `action.yml:307`

### github-env-injection (severity: high)

Step 'Get and set token' writes untrusted values to $GITHUB_ENV without the printf '%s' ... | tr -d '\n\r' step: `echo "CC_TOKEN=$CC_OIDC_TOKEN"` (from steps.oidc.outputs.result) and `echo "CC_TOKEN=${{ env.CODECOV_TOKEN }}"`, neither of which is cleaned at all. The inputs.token path uses `echo ... | tr -d '\n'`, which leaves carriage returns in and is not the required pipeline.

Locations:

- `action.yml:250`
- `action.yml:254`
- `action.yml:260`

### github-env-injection (severity: high)

Step 'Override branch for forks' writes values taken from inputs.override_branch and github.event.pull_request.head.label (an attacker-controlled fork label) to $GITHUB_ENV without cleaning them: `echo "TOKENLESS=$TOKENLESS" >> "$GITHUB_ENV"` and `echo "CC_BRANCH=$CC_BRANCH" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:275`
- `action.yml:278`

### github-env-injection (severity: high)

Step 'Override commits and pr for pull requests' writes values taken from inputs.override_commit, inputs.override_pr, github.event.pull_request.head.sha and github.event.number to $GITHUB_ENV without cleaning them: `echo "CC_SHA=$CC_SHA" >> "$GITHUB_ENV"` and `echo "CC_PR=$CC_PR" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:297`
- `action.yml:298`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.skip_validation }}" appears directly in run: block of step "Check system dependencies"; move to env: map

Locations:

- `action.yml:191`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.use_oidc }}" appears directly in run: block of step "Get and set token"; move to env: map

Locations:

- `action.yml:248`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.token }}" appears directly in run: block of step "Get and set token"; move to env: map

Locations:

- `action.yml:256`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.token }}" appears directly in run: block of step "Get and set token"; move to env: map

Locations:

- `action.yml:259`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_OIDC_TOKEN in step "Get and set token" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:250`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_BRANCH in step "Override branch for forks" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:278`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_SHA in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:297`

### static-unsanitized-env-write (severity: medium)

unsanitized write to $GITHUB_ENV: variable $CC_PR in step "Override commits and pr for pull requests" comes from a ${{...}} expression and should be sanitized with printf/tr before writing

Locations:

- `action.yml:298`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 54c8195..6563cba 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 # yamllint disable rule:line-length
 name: 'Codecov'
 description: 'GitHub Action that uploads coverage reports for your repository to codecov.io'
@@ -167,16 +166,33 @@ inputs:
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
+      env:
+        SKIP_VALIDATION: ${{ inputs.skip_validation }}
       run: |
         missing_deps=""
 
@@ -188,7 +204,7 @@ runs:
         done
 
         # Check for gpg only if validation is not being skipped
-        if [ "${{ inputs.skip_validation }}" != "true" ]; then
+        if [ "$SKIP_VALIDATION" != "true" ]; then
           if ! command -v gpg >/dev/null 2>&1; then
             missing_deps="$missing_deps gpg"
           fi
@@ -210,10 +226,11 @@ runs:
     - name: Set safe directory
       if: ${{ inputs.disable_safe_directory != 'true' }}
       shell: bash
+      env:
+        GIT_WORKSPACE: ${{ github.workspace }}
       run: |
-        git config --global --add safe.directory "${{ github.workspace }}"
+        git config --global --add safe.directory "$GIT_WORKSPACE"
         git config --global --add safe.directory "$GITHUB_WORKSPACE"
-
     - name: Set fork
       shell: bash
       run: |
@@ -228,9 +245,8 @@ runs:
         GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL: ${{ github.event.pull_request.head.label }}
         GITHUB_EVENT_PULL_REQUEST_HEAD_REPO_FULL_NAME: ${{ github.event.pull_request.head.repo.full_name }}
         GITHUB_REPOSITORY: ${{ github.repository }}
-
     - name: Get OIDC token
       uses: actions/github-script@60a0d83039c74a4aee543508d2ffcb1c3799cdea # v7.0.1
       id: oidc
       with:
         script: |
@@ -241,29 +257,32 @@ runs:
       env:
         CC_OIDC_AUDIENCE: ${{ inputs.url || 'https://codecov.io' }}
         CC_USE_OIDC: ${{ inputs.use_oidc }}
-
     - name: Get and set token
       shell: bash
       run: |
-        if [ "${{ inputs.use_oidc }}" == 'true' ] && [ "$CC_FORK" != 'true' ];
+        if [ "$INPUT_USE_OIDC" == 'true' ] && [ "$CC_FORK" != 'true' ];
         then
-          echo "CC_TOKEN=$CC_OIDC_TOKEN" >> "$GITHUB_ENV"
-        elif [ -n "${{ env.CODECOV_TOKEN }}" ];
+          safe_token=$(printf '%s' "$CC_OIDC_TOKEN" | tr -d '\n\r')
+          echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
+        elif [ -n "$CODECOV_TOKEN" ];
         then
           echo -e "\033[0;32m==>\033[0m Token set from env"
-            echo "CC_TOKEN=${{ env.CODECOV_TOKEN }}" >> "$GITHUB_ENV"
+          safe_token=$(printf '%s' "$CODECOV_TOKEN" | tr -d '\n\r')
+          echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
         else
-          if [ -n "${{ inputs.token }}" ];
+          if [ -n "$INPUT_TOKEN" ];
           then
             echo -e "\033[0;32m==>\033[0m Token set from input"
-            CC_TOKEN=$(echo "${{ inputs.token }}" | tr -d '\n')
-            echo "CC_TOKEN=$CC_TOKEN" >> "$GITHUB_ENV"
+            safe_token=$(printf '%s' "$INPUT_TOKEN" | tr -d '\n\r')
+            echo "CC_TOKEN=$safe_token" >> "$GITHUB_ENV"
           fi
         fi
       env:
         CC_OIDC_TOKEN: ${{ steps.oidc.outputs.result }}
         CC_OIDC_AUDIENCE: ${{ inputs.url || 'https://codecov.io' }}
-
+        INPUT_USE_OIDC: ${{ inputs.use_oidc }}
+        INPUT_TOKEN: ${{ inputs.token }}
+        CODECOV_TOKEN: ${{ env.CODECOV_TOKEN }}
     - name: Override branch for forks
       shell: bash
       run: |
@@ -272,16 +291,17 @@ runs:
           echo -e "\033[0;32m==>\033[0m Fork detected, setting branch to $GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
           TOKENLESS="$GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
           CC_BRANCH="$GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL"
-          echo "TOKENLESS=$TOKENLESS" >> "$GITHUB_ENV"
+          safe_tokenless=$(printf '%s' "$TOKENLESS" | tr -d '\n\r')
+          echo "TOKENLESS=$safe_tokenless" >> "$GITHUB_ENV"
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, static-unsanitized-env-write, prior-fix

**Notes:**

Moved inputs.skip_validation, github.workspace, inputs.use_oidc, inputs.token and env.CODECOV_TOKEN into env: blocks and referenced them as quoted variables. Put quotes around ${GITHUB_ACTION_PATH} in the version step and the codecov.sh step. Every value written to GITHUB_ENV (CC_TOKEN from all three sources, TOKENLESS, CC_BRANCH, CC_SHA, CC_PR) now goes through printf '%s' | tr -d '\n\r' first. This re-applies the previous harden's patch.

### Iteration 2

**Fixes applied:** github-env-injection, script-injection, static-unsanitized-env-write, static-inline-injection

**Notes:**

Fixed the two steps that the last pass broke.

'Override branch for forks': fixed the cut-off TOKENLESS line and restored upstream's CC_BRANCH="$GITHUB_EVENT_PULL_REQUEST_HEAD_LABEL" line. Removed the stray quote and the extra fi. Removed the unsafe CC_BRANCH write, so only the cleaned write is left.

'Override commits and pr for pull requests': removed the broken 'ech' fragment and put back the missing env: key. The expressions are now an env mapping again instead of shell text inside run:. Both GITHUB_ENV writes have newlines stripped first.

