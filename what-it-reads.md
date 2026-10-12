# What it reads

The `blog` blueprint barakoCMS ships: `post`, `category`, `author`, `page`. Apply it with
`POST /api/content-types/blueprints/blog`. Field names are PascalCase because that is what the
blueprint creates. The default names live in `src/config.ts`, the blueprint's field map and
`REFERENCE_FIELDS`, and a site's config replaces any of them.

Only published entries of a type opted into public delivery appear. Ordering is asked of the API
rather than applied to the page that came back, because sorting one page of results gives you the
newest of an arbitrary page.


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
