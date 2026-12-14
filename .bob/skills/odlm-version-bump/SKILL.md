---
name: odlm-version-bump
description: Use when the user wants to bump, release, or change the ODLM operator version (e.g. "bump version from 4.5.13 to 4.5.14") in the operand-deployment-lifecycle-manager repo.
---

# ODLM Version Bump

Replace the current ODLM version string with the new one across the repo.

## Step 1 — Determine versions

Get the old and new versions from the user's request (format `X.Y.Z`). If either is missing, read the current one from `version/version.go` (`Version = "..."`) and use `ask_followup_question` for the new one.

## Step 2 — Find every occurrence

Run `grep` for the old version with dots escaped (e.g. `4\.5\.13`) across the repo. Previously the version appeared in these files:

- `version/version.go` (`Version`)
- `Makefile` (`OPERATOR_VERSION`)
- `helm/Chart.yaml` and `helm-cluster-scoped/Chart.yaml` (`version`, `appVersion`)
- `helm/templates/operator-deployment.yaml` (odlm image tag)
- `config/manager/kustomization.yaml` (`newTag`)
- `config/manifests/bases/operand-deployment-lifecycle-manager.clusterserviceversion.yaml` (`containerImage`, `olm.skipRange` upper bound, related image)
- `bundle/manifests/operand-deployment-lifecycle-manager.clusterserviceversion.yaml` (`containerImage`, `olm.skipRange`, CSV `name` `...v<version>`, `version`, image references)

Also confirm the new version does not already appear (grep for it); if it does, stop and ask the user.

## Step 3 — Replace

Limit replacement to the files listed by grep, excluding `.git` and `go.sum`/`go.mod`, since the string could match unrelated dependency versions. Review the grep output first; if any match is clearly not the ODLM version, edit that file manually instead.

```bash
grep -rl 'OLD_ESCAPED' version helm helm-cluster-scoped bundle config Makefile | xargs sed -i 's/OLD_ESCAPED/NEW/g'
```

## Step 4 — Verify

1. Grep for the old version again: expect no matches (`--exclude-dir=.git`).
2. `git status --short` and `git diff --stat`: expect only the files above changed, with equal insertions and deletions.

## Step 5 — Report

List the changed files. Mention that the bundle CSV was edited by hand and that `make bundle` can be run to confirm it matches generated output if the release process requires it.
