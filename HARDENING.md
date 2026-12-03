<!-- markdownlint-disable -->

# Hardening Report: appleboy--telegram-action/v1.1.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **appleboy--telegram-action/v1.1.2** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action pulls its image by a tag that can change, not by a SHA digest: `image: 'docker://ghcr.io/appleboy/telegram-action:1.1.2'`. Whoever controls that tag can point it at a different image. Pin it as ghcr.io/appleboy/telegram-action@sha256:<digest> # 1.1.2.

Locations:

- `action.yml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5e8bd3f..8a52b60 100644
--- a/action.yml
+++ b/action.yml
@@ -42,7 +42,7 @@ inputs:
     description: 'unique identifier for the target message thread (topic) of the forum; for forum supergroups only'
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/appleboy/telegram-action:1.1.2'
+  image: 'docker://ghcr.io/appleboy/telegram-action:1.1.2@sha256:64d32cc2b1fe4c7792c849fa84d42f959cc95041d73d605ff92585fda8ddb2b0'
 
 branding:
   icon: 'message-square'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/appleboy/telegram-action:1.1.2@sha256:64d32cc2b1fe4c7792c849fa84d42f959cc95041d73d605ff92585fda8ddb2b0 (digest resolved via registry, matches the prior harden), keeping docker:// scheme and inline tag.

