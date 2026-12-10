---
"@contextualio/astro-core": patch
---

fix(sign-in): keep a signed-in visitor's redirect on the site

A `redirect` such as `.//example.com` normalized to the path `//example.com`, which a browser follows to another host. Such a redirect now goes to `/`.
