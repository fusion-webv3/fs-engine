# FUSION Static Runtime

This project is the FUSION-branded static runtime based on the supplied reference project.

## Architecture

- `embed.svg` is the CDN-origin bootstrap used by FUSION.
- `embed.html` is the runtime document fetched by `embed.svg`.
- `assets/embed-*.js` initializes the proxy runtime and communicates with the parent using the `fusion-embed` message protocol.
- `assets/resolver-*.js` contains the resolver/relay/controller logic.
- `s.js` and `_f/s.js` are the Service Worker entry points.
- `vendor/` contains third-party runtime dependencies and is intentionally left functionally unchanged.
- `fusion.svg` is the standalone single-file build of the main FUSION application.
- `index.html` is the normal multi-file FUSION application entry point.

## FUSION CDN origins

The embed bootstrap uses these FUSION CDN mirrors:

1. `https://cdn.jsdelivr.net/gh/fusion-webv3/fs-static@main`
2. `https://testingcf.jsdelivr.net/gh/fusion-webv3/fs-static@main`
3. `https://gcore.jsdelivr.net/gh/fusion-webv3/fs-static@main`
4. `https://cdn.statically.io/gh/fusion-webv3/fs-static@main`
5. `https://esm.sh/gh/fusion-webv3/fs-static@main`

The Wisp endpoint list from the supplied project is retained because no FUSION-owned Wisp list was included in the upload. Changing those endpoints without replacements would break the transport layer.
