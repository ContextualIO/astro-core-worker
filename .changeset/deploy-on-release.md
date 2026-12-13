---
"@contextualio/astro-core": patch
---

fix(publish): deploy on release for Worker-only Sites

- the Publish workflow's `deploy` job starts its condition with `!cancelled()`; without a status function GitHub required every job up the chain to succeed, and `legacy-build` is always skipped when `CONTEXTUAL_DEPLOYMENT_TYPE` is `WORKER`, so deploy on release never ran
- "Deploy a release" deploys the latest release when its `release` input is left empty
