---
name: maintenance
description: Maintainer catch-up for this repo — routine health sweep, or a Keycloak release gap scan.
disable-model-invocation: true
---

# Repo maintenance

Two branches. Pick from the user's words; when unclear, run the **sweep**, then offer the **gap scan**.

- **Sweep** — the routine catch-up below.
- **Gap scan** — a new Keycloak release, or "what are we missing": read [`gap-scan.md`](gap-scan.md).

Work on a `chore/maintenance-<yyyy-mm>` branch. GitHub writes (close, comment, merge, publish a release) go to the user as a list to approve; local changes need no approval.

## Sweep

Each step ends on its criterion. The sweep ends on a **status table**: one row per area, with state and action taken or proposed.

1. **CI health.** `gh run list --limit 20`, then read every `failure` / `startup_failure` with `gh run view <id>`.
   Done when each failing workflow has a named cause.
2. **Inbox.** Open PRs (`gh pr list`), open issues (`gh issue list`), draft releases (`gh release list`), Dependabot alerts (`gh api repos/{owner}/{repo}/dependabot/alerts`).
   Done when every item has a verdict: merge, review, rebase, close, or keep.
3. **Packages.** `dotnet list KeycloakAuthorizationServicesDotNet.slnx package --outdated`.
   Bump patch and minor freely. List major bumps as proposals with what they break; apply one only when the user agrees.
   Done when every outdated row is bumped or listed.
4. **Keycloak image drift.** Latest release: `gh api repos/keycloak/keycloak/releases --jq '.[0].tag_name'`. Find every pin with `rg -n "keycloak/keycloak:|Tag = \"" -g '!node_modules' -g '!docs-reference'` and move all of them to the latest version.
   Done when the `rg` output shows one version.
5. **Kiota client.** On a Keycloak minor (or a patch whose notes touch the Admin API), regenerate with the steps in `src/Keycloak.AuthServices.Sdk.Kiota/README.md` and bump `VersionPrefix` in its csproj.
   Done when `VersionPrefix` matches the Keycloak minor in use.
6. **Verify.** Build, `dotnet cake --target=Test`, then `dotnet cake --target=IntegrationTest` (start the container engine first: `podman machine start`).
   Done when all three pass on every target framework. Report counts per framework.

## New .NET major

When step 3 shows a new .NET major at GA, propose adding it as a target. With the user's agreement, add it in all of these places:

- `TargetFrameworks` in `src/Directory.Build.props` and `tests/Directory.Build.props`
- A conditional `PropertyGroup` for the new TFM in `src/Directory.Packages.props` and `tests/Directory.Packages.props`
- The SDK version in `global.json`
- Both `setup-dotnet` steps in `.github/workflows/build.yml`
- The target-framework line in `AGENTS.md`

Drop the oldest target only when it is out of Microsoft support, and say that this is a breaking change for consumers.
