<!-- markdownlint-disable -->

# Hardening Report: appleboy--telegram-action/v1.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **appleboy--telegram-action/v1.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action runs.image references a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/appleboy/telegram-action:1.1.1'`. Pin to an @sha256 digest.

Locations:

- `action.yml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 6b13082..84034bc 100644
--- a/action.yml
+++ b/action.yml
@@ -42,7 +42,7 @@ inputs:
     description: 'unique identifier for the target message thread (topic) of the forum; for forum supergroups only'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/appleboy/telegram-action:1.1.1'
+  image: 'docker://ghcr.io/appleboy/telegram-action:1.1.1@sha256:52f09de7b7a366502f7d50f52e1e0ec91a9e418e682dcba10eeb7ce1e6268cdf'
 
 branding:
   icon: 'message-square'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/appleboy/telegram-action:1.1.1@sha256:52f09de7b7a366502f7d50f52e1e0ec91a9e418e682dcba10eeb7ce1e6268cdf. The digest came from a registry lookup and matches the one the previous harden used. The docker:// scheme and the 1.1.1 tag are both kept. This one change covers both findings.

