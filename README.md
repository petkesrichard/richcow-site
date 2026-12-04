# richcow.gg

The Rich Cow website, served by GitHub Pages from the `main` branch of this repo. Every push to
`main` publishes the site. There is no build step: the files are served as they are.

- `index.html`: the home page.
- `404.html`: shown for any address that has no page.
- `app-ads.txt`: the sellers allowed to sell ad space in Rich Cow's apps. Ad networks read it from
  the root of the developer website named in the store listing.
- `fishcraft.png`, `favicon.svg`: pictures used by the pages.
- `.nojekyll`: tells GitHub Pages to serve the files without running Jekyll.
- `CNAME`: the custom domain. GitHub Pages reads it; do not delete it.

## Domain

The domain is registered at GoDaddy, and its DNS stays there. The records that point it here:

| Type  | Name | Value                                                                 |
| ----- | ---- | --------------------------------------------------------------------- |
| A     | @    | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| CNAME | www  | petkesrichard.github.io                                               |

The MX, SPF and other mail records belong to the Microsoft 365 mailbox and must stay as they are.
`fishcraft.richcow.gg` is a separate site on Cloudflare Pages.
