# container13.com

A single page for CONTAINER13, the company behind SEE DIFFERENT: a container for what emerges in Bill Fox's work, with one link to each site it holds.

- `public/index.html` is the whole page, with its styles inline (Suede foundation, inverted: black field, white ink, one hairline frame, amber `#aa6600` used twice, square corners, Google Sans).
- `public/favicon.svg` is the 13 mark.
- `wrangler.jsonc` serves `public/` as static assets on Cloudflare Workers and attaches `container13.com` and `www.container13.com` as custom domains.

There is no build step. Cloudflare deploys on every push to `main`.

To edit a link or a line, change `public/index.html` and push.
