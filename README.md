# zihniyavnik.com

Personal portfolio of **Zihni Yavnik**, Full Stack Software Engineer.

🔗 Live: [zihniyavnik.com](https://zihniyavnik.com) · Türkçe: [zihniyavnik.com/tr](https://zihniyavnik.com/tr/)

## Stack

- Plain HTML, CSS and vanilla JavaScript, no build step
- English (`/`, default) and Turkish (`/tr/`) pages with a language switch; old `/en/` links redirect to `/`
- Contact form delivered by email through [FormSubmit](https://formsubmit.co)
- Technology icons from [Devicon](https://devicon.dev) (MIT)
- Hosted on [Cloudflare Pages](https://pages.cloudflare.com)

## Structure

```
index.html              English page (default)
tr/index.html           Turkish page
_redirects              /en/ -> / redirects
icons/                  Technology logos (SVG)
```

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

This repository is connected to the Cloudflare Pages project `zihniyavnik-com`. Every push to `main` is built and deployed to [zihniyavnik.com](https://zihniyavnik.com) automatically; no build command is needed.
