# Keycloak gap scan

Find what Keycloak shipped since the version this repo tests against, and decide what the library should do about each item. The output is a **gap table**; nothing gets built in this branch.

## Steps

1. **Range.** Baseline: the image tag in `tests/Keycloak.AuthServices.IntegrationTests/KeycloakFixture.cs`. Target: the latest release (`gh api repos/keycloak/keycloak/releases`) plus the next announced major.
   Done when you have both versions.
2. **Read the sources** for every release in the range:
   - Release notes: `https://www.keycloak.org/docs/latest/release_notes/index.html`
   - Release announcements and breaking-change posts on `https://www.keycloak.org/blog.html`
   - Upgrade guide: `https://www.keycloak.org/docs/latest/upgrading/index.html`

   Done when every release in the range has its items listed, each with a source link.
3. **Map each item to a library surface**, or to none:

   | Surface | Where |
   |---|---|
   | JWT Bearer / OIDC authentication | `src/Keycloak.AuthServices.Authentication` |
   | RBAC, `[ProtectedResource]`, RPT, UMA | `src/Keycloak.AuthServices.Authorization*` |
   | Token introspection | `src/Keycloak.AuthServices.Authorization.TokenIntrospection` |
   | Admin / Protection API | `src/Keycloak.AuthServices.Sdk`, `src/Keycloak.AuthServices.Sdk.Kiota` |
   | Organizations, multi-tenancy | Authorization + `samples/OrganizationAuthorization` |
   | Aspire hosting (image tag, env vars, features) | `src/Keycloak.AuthServices.Aspire.Hosting` |
   | Realm exports used by tests, samples, templates | `rg -l '"realm"' -g '*.json' tests samples src` |
   | Docs | `docs/` |

   Done when every item has a surface or "none".
4. **Classify** each mapped item:
   - **Break**: a removal or default change that breaks the library, its tests, or its samples. Prove it with `rg` hits.
   - **Gap**: a new capability the library should expose (an SDK endpoint, a grant, a claim, an option).
   - **Drift**: docs, samples, or defaults that name a deprecated thing.

   Check open issues for each item first (`gh issue list --search <term>`) and link any match.
5. **Gap table**: item, class, surface, evidence (file:line or issue), proposed action, size (S/M/L). Order: breaks, then gaps by user value, then drift.
   Done when every item from step 2 is in the table or marked "none".

Then offer the user three choices: fix **drift** now, open issues for **gaps**, or prove **breaks** early by running the integration tests against `quay.io/keycloak/keycloak:nightly`.
