# Status

0.15.0, on npm as `barakopress` and on ghcr as `ghcr.io/baryodev/barako-press`. It renders
barakocms.com and press.baryo.dev against real barakoCMS instances. barakocms.com still runs a
derived image of the engine, with a plugin and a small overlay; #166 to #168 track what it takes to
run it on the published image as configuration. A derived image needs no checkout: each release also
publishes `ghcr.io/baryodev/barako-press-source:<version>` to build `FROM` (see
`examples/derived-image/Dockerfile`). Other open gaps are in the issues, among them
visitor-switchable theme variants (#80) and a generated Open Graph image (#81).

---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
