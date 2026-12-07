<!-- markdownlint-disable -->

# Hardening Report: heyhusen--archlinux-package-action/v3.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **heyhusen--archlinux-package-action/v3.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Sub-rule (b): Unquoted shell variable expansions of user-controlled inputs in entrypoint.sh. (1) `gpg --keyserver $INPUT_PGPKEYSERVER --recv-keys $key` — both $INPUT_PGPKEYSERVER and $key (derived from $INPUT_PGPKEYS) are unquoted, allowing shell word-splitting and glob expansion on attacker-controlled values. (2) `cd $INPUT_PATH` — unquoted expansion of the user-supplied path input. (3) `makepkg $INPUT_FLAGS` — unquoted expansion of the user-supplied flags input, allowing injection of arbitrary makepkg arguments or shell metacharacters. These variables are set from action inputs (passed as Docker args) and must be double-quoted.

Locations:

- `entrypoint.sh:15`
- `entrypoint.sh:24`
- `entrypoint.sh:78`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 0d5701e..1cc5e36 100755
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -12,7 +12,7 @@ cd gh-action
 if [[ -n $INPUT_PGPKEYS ]]; then
   echo "::group::Loading PGP keys"
   for key in ${INPUT_PGPKEYS//,/$'\n'}; do
-    gpg --keyserver $INPUT_PGPKEYSERVER --recv-keys $key
+    gpg --keyserver "$INPUT_PGPKEYSERVER" --recv-keys "$key"
   done
   echo "::endgroup::"
 fi
@@ -22,7 +22,7 @@ fi
 # tree the output will be incorrect.
 if [[ -n $INPUT_PATH ]]; then
   cp -rTfv "$GITHUB_WORKSPACE"/ ./
-  cd $INPUT_PATH
+  cd "$INPUT_PATH"
 else
   # Without a custom path though, we can just grab the .git directory and the PKGBUILD.
   cp -rfv "$GITHUB_WORKSPACE"/.git ./
@@ -87,7 +87,9 @@ fi
 # Run makepkg
 if [[ -n $INPUT_FLAGS ]]; then
     echo "::group::Running makepkg with flags"
-    makepkg $INPUT_FLAGS
+    # shellcheck disable=SC2206
+    read -ra makepkg_flags <<< "$INPUT_FLAGS"
+    makepkg "${makepkg_flags[@]}"
     echo "::endgroup::"
 fi
 

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

entrypoint.sh: $INPUT_PGPKEYSERVER and $key are now double-quoted in the gpg call, and $INPUT_PATH in the cd. $INPUT_FLAGS is a list of flags, so it is split into an array with an unquoted assignment and expanded as "${makepkg_flags[@]}". That splits and globs exactly as upstream's unquoted expansion did. I didn't use the previous harden's read -ra form because it never globs. The script already starts with #!/bin/bash and runs on an Arch Linux base image, so the array syntax works. Nothing in the script was run or tested.

