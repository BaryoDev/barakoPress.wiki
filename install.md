# Install

```bash
npm install barakopress
```

Needs Next 16.3.8 or later, React 19 or later, and Node 20.9 or later. Next and React are peer
dependencies, so your app's copies are the ones that run.

**No consumer build configuration.** The package ships compiled JavaScript and type declarations, so
there is no `transpilePackages` line to add and nothing to configure in `next.config.ts`. If you are
coming from 0.1.0, which shipped TypeScript sources, you can delete the
`transpilePackages: ["barakopress"]` line when you upgrade. Leaving it in does no harm, it just does
nothing.


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
