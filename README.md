# Nebula Proxy (single file)

A one-page version of [Nebula Proxy](https://github.com/Lego611091/Scramjet-App),
a web proxy powered by [Scramjet](https://github.com/MercuryWorkshop/scramjet).

Everything lives in **`index.html`**: the page, styles and code. The proxy
engine (Scramjet, bare-mux and the libcurl transport) loads from
[jsDelivr](https://www.jsdelivr.com/), pinned to exact versions.

The only other file is **`sw.js`**, about 50 lines. Browsers only run a
service worker from a file on the site itself, never from a CDN or from inside
an HTML page, so it can't be folded into `index.html`. It also loads Scramjet
from jsDelivr.

## Use it

Put `index.html` and `sw.js` in the same folder on any HTTPS host:

- **GitHub Pages:** Settings → Pages → Source: **Deploy from a branch**,
  branch **main**, folder **/ (root)**. The site appears at
  `https://<username>.github.io/nebula-proxy/`.
- Netlify, Cloudflare Pages, Vercel, or any static host also work.

Opening `index.html` straight from your computer (`file://`) won't work,
because browsers don't allow service workers there.

## Settings

- **Search engine:** DuckDuckGo (default), Bing or Brave. Everything typed is
  searched; full `http(s)://` links open directly.
- **Wisp server:** carries the traffic. Defaults to the public
  `wss://wisp.mercurywork.shop/`. Many sites (TikTok, DuckDuckGo searches,
  Google) block that shared server; for better results, host
  [Scramjet-App](https://github.com/Lego611091/Scramjet-App) (`pnpm start`)
  and enter `wss://<your-host>/wisp/` in Settings.

## Versions loaded from jsDelivr

| Package | Version |
|---|---|
| `@mercuryworkshop/scramjet` | 1.1.0 |
| `@mercuryworkshop/bare-mux` | 2.1.9 |
| `@mercuryworkshop/libcurl-transport` | 1.5.2 |

## License

AGPL-3.0, like Scramjet. See [LICENSE](LICENSE).
