# The look check

Before a site's domain moves to this stack, the look check proves the rebuilt pages look like the
design that was approved. It takes pairs, a reference and a rebuilt page, screenshots both at 390px
and 1280px in the same run, and fails the page whose pixels moved more than that page allows,
handing back the reference, the rebuilt screenshot and a diff image.

The reference is either a prototype file on disk with a page state, or the live URL of the site
being replaced. The pages themselves are data the site owns, so adding a page, or a whole site,
never means editing the job:

```yaml
jobs:
  look:
    uses: BaryoDev/barakoPress/.github/workflows/look-check.yml@master
    with:
      pairs: look/pairs.json
      variables: '{"REBUILT_BASE":"https://staging.rckoronadal.org"}'
```

The pair list format, the per page threshold and the list of things that would otherwise make a run
flake are in [docs/look-check.md](look-check). `npm run look:selftest` runs the check twice
over fixture pages, once green and once against a deliberate colour change, which is how anyone can
see for themselves that it fails when it should.


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
