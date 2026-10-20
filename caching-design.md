# The caching design, which is the whole point

A static site reads content at build time, so an edit is invisible until someone rebuilds and
redeploys. A naive dynamic site reads the database on every page view. This does neither.

```
request  ->  Next cache  ->  HTML                        (no database)
publish  ->  signed webhook  ->  revalidate  ->  next render reads once
```

Every read in `src/delivery.ts` is tagged with your `cacheTag`. `POST /api/revalidate` drops that tag
the moment barakoCMS says something changed, so a publish is live in one request and the steady state
is no database reads. [Caching and the webhook](caching) has the rest: what a publish
drops, the render cache, running more than one container, and wiring the webhook.
Running more than one container takes a `store` you supply over whatever you already run; the engine
ships no backend and no Next `cacheHandler`.


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
