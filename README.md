# container13.com

A single page for CONTAINER13, the company behind SEE DIFFERENT, which helps leaders and teams implementing AI see what they've already decided, before AI scales it.

Order: the 13 mark and the doing/seeing line → Seeing First (the one action) → Open to anyone (Odyssey, The Perception Space) → the thirteen (seven open, six waiting) → the name → footer.

- `public/index.html` is the whole page, with its styles inline (Suede foundation, inverted: black field, white ink, one hairline frame, amber `#aa6600` used twice, square corners, Google Sans).
- `public/favicon.svg` is the 13 mark: 13 in an open-top container (space for what emerges). White only; no fill, no gradient.
- `wrangler.jsonc` serves `public/` as static assets on Cloudflare Workers and attaches `container13.com` and `www.container13.com` as custom domains.

There is no build step. Cloudflare deploys on every push to `main`.

To edit a link or a line, change `public/index.html` and push.
