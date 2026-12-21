# site-kit

A shared engine for a family of small static sites. Each site keeps its own look and content; the
plumbing underneath is a copy of this repo's `kit/` and is identical
everywhere.

No framework and no build tools: plain HTML, CSS and JavaScript, published to
GitHub Pages. The only thing a site needs installed is Python 3.

## What's shared and what isn't

| Shared (copied from site-kit, never edited in a site) | The site's own |
|---|---|
| `kit/build.py` – assembles `_site/` from `site.conf` | `site.conf` – what to publish |
| `kit/fetch-fonts.py` – self-hosts Google Fonts | `index.html`, `style.css`, scripts |
| `kit/sync.sh` – pulls the latest kit into a site | images, products, fonts |
| `kit/hcaptcha.js` – invisible spam check for Web3Forms forms (opt-in) | |
| `kit/VERSION` | `_headers`, `README.md` |
| `.github/workflows/deploy.yml` – build, strip photo metadata, publish | |
| `.github/dependabot.yml`, `.gitignore` | |

## A site's layout

```
my-site/
├── site.conf          what gets published (an allow-list) and site options
├── index.html         the site's own design and markup
├── style.css
├── ...                any other files of the site's own
├── kit/               ← shared, from site-kit
└── .github/           ← shared, from site-kit
```

## site.conf

```ini
[publish]
files    = index.html style.css app.js      # files to publish; paths allowed
           assets/photo.jpg
dirs     = fonts images                     # whole folders to publish
optional = _headers                         # published only if present

[manifests]
images = images          # folders that get an images manifest.json

[products]
dir = products           # turn product folders into products.json (see PRODUCTS.md)

[fonts]
families = Anton         # one Google Fonts family per line, for kit/fetch-fonts.py
           Inter:wght@400;700
```

Anything not named under `[publish]` is never put on the web.

## Everyday use

```sh
python3 kit/build.py --serve     # preview at http://localhost:8000/
git push                         # publishes (Settings → Pages → Source: GitHub Actions)
```

## Updating the kit

Change it here, bump `kit/VERSION`, push. Then in each site:

```sh
bash kit/sync.sh && git diff     # review, preview, commit
```

## Starting a new site

1. Make a new repo and copy `kit/`, `.github/` and `.gitignore` from here.
2. Write `site.conf`, `index.html` and `style.css`.
3. Turn on Pages with Source "GitHub Actions", and push.

## Spam protection on forms

Sites whose forms post to Web3Forms can add hCaptcha, which Web3Forms checks
for free. Publish `kit/hcaptcha.js` (add it to `files` in site.conf), load it
before the site's own script, and follow the notes at the top of the file:
one setting in the Web3Forms dashboard and a few hosts in the page's CSP.

## Security defaults every site follows

- A strict Content Security Policy in `index.html` (`default-src 'none'`,
  scripts only from `'self'`, no inline script).
- No third-party requests unless the site needs them (fonts are self-hosted).
- Every published image is stripped of GPS and camera data, and the deploy
  fails if any survives.
