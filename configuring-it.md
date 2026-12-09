# Configuring it

`press.config.ts` is the one file a site owns, and the seam the whole package turns on.

```ts
export const config = defineConfig({
  types:  { post: "article", author: undefined, category: undefined },
  fields: { title: "Headline", slug: "Permalink", body: "Story", publishedAt: "RunDate" },
  routes: { post: "/writing" },
  site:   { name: "Client Three", url: "https://clientthree.example" },
});
```

That is a test, not an illustration. CI installs the packed tarball into a separate app, points it at
a content type called `article` with none of the blueprint's field names, no authors and no
categories, and asserts the site renders, links to `/writing`, and produces a feed carrying the
client's own identity.

Only `title` and `body` are required in `fields`. Anything you leave out is a feature the site does
without: the engine never asks the API for that data and never renders an empty slot for it. Naming a
reference type you do not have is worse than useless, because `include=Author` is a 400 from the API
for a post type with no such field.

| Key | Default | Tenant setting | What |
| --- | --- | --- | --- |
| `site` | required | `Name`, `Tagline`, `Url` and one per field | Name, tagline and absolute origin. Every absolute link is built from the origin. `analyticsScript` and `analyticsWebsiteId` (`AnalyticsScript`, `AnalyticsWebsiteId`) put a Umami script in the head, from an origin in `PRESS_SCRIPT_ORIGINS` |
| `types` | `post`, `author`, `category` | operator only | The content type names |
| `fields` | the blueprint's PascalCase names | operator only | Which field holds what |
| `pageFields` | the blueprint's PascalCase names | operator only | Which field on the page type holds what |
| `routes` | `/blog`, `/authors`, `/categories` | operator only | Where you mounted each route |
| `pageSizes` | 20, 50, 1000, 50 | `PageSizes` | Index, feed, sitemap, archive. The sitemap one bounds the entries one collection contributes, and is not a page size: the sitemap pages to that number at whatever size the API allows |
| `cacheTag` | `cms` | operator only | The tag this site purges. Two sites on one server need two tags |
| `backstopSeconds` | 300 | operator only | How long a cached read may live with no webhook. 0 disables it |
| `cmsTimeoutMs` | 5000 | operator only | How long any one call to the CMS may take, a share link redemption included. Past it the call has failed, and a request-time site answers from its last good copy |
| `locale` | `en-GB` | `Locale` | Passed to `toLocaleDateString` |
| `currency` | none | `Currency` | The ISO code a `money` binding formats with. Unset, an amount renders as a plain number |
| `embedHosts` | seven player hosts | `EmbedHosts` | The hosts an `embed` block may frame |
| `presets` | none | `Presets` | Named blocks saved as arrangements of primitives. See [Presets](blocks#presets) |
| `cmsUrl` | `CMS_URL`, or `http://localhost:5005` | operator only | Where the CMS is, from this server. The variable is read when the CMS is called, not when this file runs |
| `tenant` | `CMS_TENANT` | operator only | Tenant slug, for a multi-tenant deployment. On a request-time site, pins every host to it. The variable is read when the CMS is called, not when this file runs |
| `sites` | off | operator only | Request-time identity and theme from the tenant's site settings. See [One build, many sites](sites#one-build-many-sites) |
| `pages` | off | operator only | Where the Pages module's pages are mounted. `""` is the site root. It has to match a route file on disk, which is why it is not a tenant's to set |
| `reservedSlugs` | the routes and the engine's files | `ReservedSlugs`, added to them | First path segments a root-mounted page may not take. Adds to the defaults |
| `regions` | off | `HeaderPath`, `HeaderTone`, `FooterPath`, `FooterTone` | The header and the footer as block regions |
| `collections` | the blog's `post`, `author` and `category` | `Collections` | Content types rendered as lists and detail pages, with each index's copy, index page and default byline. See [Collections](collections) |
| `optionStyles` | none | `OptionStyles` | Tone, icon and label by `type.field` and option, for `colorBy` |
| `optionColors` | none | `OptionColors` | The same, when a tone is all an option has. Read as `optionStyles` |
| `labels` | English | `Labels` | The words the screens print for a visitor. See [Sites](sites) |
| `store` | in process | operator only | Where the state a fleet has to agree on is kept: kept answers, the host map, the replay guard, the generation of each cache tag. Needed only when more than one container serves the site. See [Running more than one container](caching#running-more-than-one-container) |
| `home` | the post index | `HomePath`, `HomeCollection` | What `createHome` serves at `/`. See [Sites](sites) |
| `structuredData` | on | operator only | `false` leaves out the JSON-LD block barakoCMS 4.8 sends with an entry. See [Collections](collections) |
| `theme` | the barakoCMS palette | `Colors`, `Fonts`, `Radii`, `Layout`, `Space`, `Text`, `Tokens`, `Tones`, `StyleRecipes` | Colours, faces, radii, column widths, a site's own named values and tones, and the looks its blocks can name. See [The look](look) |

The third column is the whole of the split. A key marked operator only is one the image decides for
every tenant it serves, and each is that for a reason you can name: `types`, `fields`, `pageFields`
and `routes` are what the blog factories compile against, `cacheTag`, `backstopSeconds`,
`cmsTimeoutMs`, `cmsUrl`, `tenant`, `sites` and `store` are facts about the deployment rather than
the site,
and `pages` has to match a route file on disk. Everything else is that tenant's data, edited in
barakoBrew, and wins over what this file said. A tenant that sets nothing renders exactly as the
file says.


### A second sign-in step for viewers

An account with a second factor finishes signing in with a code, on the password path and on the
Google, GitHub and Facebook path. Nothing more is mounted: the code goes to the same
`app/api/viewer/login/route.ts` as the password, and the `viewerSignIn` block draws the code form by
itself. Press keeps the CMS's challenge in an encrypted, `HttpOnly` cookie and needs `PRESS_SECRET`
for it. See [pages](pages#a-second-sign-in-step).

### The environment

Every environment value this package reads goes through one reader, `readEnv` in `src/env.ts`, and
every one of them is read on the call that uses it. None is read when `press.config.ts` runs. That
used to differ per variable: `CMS_URL` and `CMS_TENANT` were read inside `defineConfig`, the rest
per request, so when a value was read depended on which value it was.

| Variable | What it sets |
| --- | --- |
| `CMS_URL` | Where the delivery API is. `cmsUrl` in the config wins |
| `CMS_TENANT` | Pins the process to one tenant. `tenant` in the config wins |
| `CMS_DEFAULT_TENANT` | The tenant for a host the CMS does not know. `sites.defaultTenant` wins |
| `CMS_TRUSTED_HTTP_HOSTS` | Host names, separated by commas or spaces, whose plain http `CMS_URL` may carry the renderer key, viewer sign-in, viewer token reads and share link keys. Each has to equal the host of `CMS_URL` exactly (no wildcard or suffix, port ignored). Unset, off, so only https and loopback do. Set it only for a host on a private network you control. The shipped `compose.yml` uses `api` unless `.env` sets it, and an empty value turns it off |
| `CMS_RENDERER_KEY` | Sent to the CMS as `X-Barako-Renderer-Key` on every delivery read when the CMS URL is https, loopback or a host named in `CMS_TRUSTED_HTTP_HOSTS`, and when a share link is redeemed, so the CMS rate limits by renderer. Viewer sign-in calls also send the visitor's address, user agent and device id (when the browser request has one) when it is set, so the CMS counts each viewer on their own. See [Share links](sites#one-build-many-sites) |
| `CMS_VIEWER_MINT_TOKEN` | Server only. A CMS bearer token whose account holds `manage_public_delivery`. A gated `createViewerPage` route uses it to mint a viewer token for the signed-in viewer and read `Members` content. Never sent to a browser. Unset, those reads stay anonymous. See [Viewer tokens](pages#reading-members-content) |
| `PRESS_CONSOLE_ORIGINS` | Browser origins allowed to read the block schema, comma separated |
| `PRESS_SECRET` | The HMAC key for everything this renderer signs. See [One secret](caching#one-secret) |
| `REVALIDATE_SECRET` | The webhook key before `PRESS_SECRET`, read only while that is unset |
| `PRESS_PREVIEW_SECRET` | The share key before `PRESS_SECRET`, read only while that is unset |
| `PRESS_SHARE_IMAGE_FONT` | Path to a font file (ttf, otf or woff) the generated share images draw with. Unset, none is generated. With it set, mount `createShareImage(config)` at `app/share-image/route.ts` for pages and `createPostShareImage(config)` at `app/%5Fshare/post-image/[slug]/route.ts` for posts. A post then advertises `/_share/post-image/<slug>?v=<updated time>`, its title and category on the site card, unless its SEO fields name an image. See [Share image for a post](collections#share-image-for-a-post) |
| `PRESS_FONT_ORIGINS` | The origins a font stylesheet may be linked from. Unset, Google Fonts only. See [One build, many sites](sites#one-build-many-sites) |
| `BASE_PATH` | A path prefix to serve the whole site under, such as `/kape-ana`. Empty by default, which is the root. Written with or without the leading or trailing slash, it is read as a leading slash and no trailing one. Next reads it at build time, so it is also a build argument. See [Serving under a path](deploying#serving-under-a-path) |
| `PRESS_SCRIPT_ORIGINS` | The origins a site's Umami script (`AnalyticsScript`) may be loaded from. Unset, none, so no script is rendered. Read when a page renders, so a cached page keeps its tag until it renders again. See [One build, many sites](sites#one-build-many-sites) |
| `PRESS_MEDIA_ORIGINS` | The browser-facing http origins images and media may load from, separated by commas or spaces, such as `http://api.localhost:8080` when `CMS_URL` is an internal name. Only `localhost`, `127.0.0.1` and `*.localhost` are read, and https origins need no entry. Unset, none. Read when a page renders. Behind the bundled Caddyfile its own policy still allows only https media |
| `PRESS_CSP` | `off` stops a page sending its own Content-Security-Policy meta tag. Anything else, or unset, leaves it on. Sent only when `NODE_ENV` is `production`. Read when a page renders, so a build-time site needs it set at build. See [The page's own Content-Security-Policy](sites#one-build-many-sites) |

Values are used exactly as the environment has them, untrimmed. A secret with a trailing space is a
different HMAC key, so trimming one here would stop a webhook that verifies today.

The reference app's `Dockerfile` also takes three build arguments, read when the image is built and
not by the package: `PRESS_DEPLOY` names a directory under `deploy/` to lay over the reference app,
`PRESS_TRAILING_SLASH=true` sets Next's `trailingSlash` in `next.config.ts`, and `BASE_PATH` sets Next's `basePath` (it is also read at runtime, so set it in both places). See
[The reference deployment](deploying#the-reference-deployment-in-this-repository).

**A site is build time or request time.** Without `sites`, identity is build time: the index, the
feed, the sitemap and robots are prerendered, so anything *your own* `press.config.ts` reads from the
environment is baked when you build, not when the server starts. Write per-site values as literals in
that file. Getting this wrong is how a client site ships with the vendor's name in its masthead. With
`sites`, identity is data in the CMS and read per request: see
[One build, many sites](sites#one-build-many-sites).


---

Generated from [the README](https://github.com/BaryoDev/barakoPress/blob/master/README.md) by `scripts/wiki-sync.sh`. Edit the repository, not this page.
