# What it renders

Each of these is its own page in `docs/`, because npm shows only the first 64 KiB of a README.

- [Collections](collections): any content type as a list and a detail page, with
  references, related items, a long-form article layout, and a collection drawn as a docs tree with
  sections, products, search and an in-page index.
- [Pages](pages): the Pages module's page tree and menus at a mount, reserved slugs,
  and pages built from blocks: layout and content primitives, lists and groups, the block budget.
- [Bindings](bindings): `{{site.X}}`, `{{page.X}}`, `{{item.X}}` and `{{query.X}}`
  in a block's props, sources that read a collection, repeats, counts, sums and groups.
- [Presets, the block library and plugins](blocks): named arrangements of primitives,
  the blocks every site gets, and plugin packages built into a derived image.
- [Sites and the header](sites): one image serving many sites, identity and theme from
  each tenant's settings, labels, holding mode and share links, and the built-in header.
- [The look](look): the theme, tokens and tones, style recipes, inline marks, and assets
  used exactly as supplied.
- [Caching and the webhook](caching): what a publish drops, running more than one
  container, the render cache, the one secret, and a key per tenant.
- [Deploying](deploying): the reference app, its container image, the compose stack and
  the BaryoVM release manifests.


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
