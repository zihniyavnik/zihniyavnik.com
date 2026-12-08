# zihniyavnik.com

Personal portfolio of **Zihni Yavnik**, Full Stack Software Engineer.

🔗 Live: [zihniyavnik.com](https://zihniyavnik.com) · English: [zihniyavnik.com/en](https://zihniyavnik.com/en/)

## Stack

- Plain HTML, CSS and vanilla JavaScript, no build step
- Turkish (`/`) and English (`/en/`) pages; visitors whose browser is not Turkish are sent to `/en/` on first visit
- Contact form delivered by email through [FormSubmit](https://formsubmit.co)
- Technology icons from [Devicon](https://devicon.dev) (MIT)
- Hosted on [Cloudflare Pages](https://pages.cloudflare.com)

## Structure

```
index.html              Turkish page
en/index.html           English page
icons/                  Technology logos (SVG)
Zihni_Yavnik_CV.pdf     Downloadable resume
```

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

This repository is connected to the Cloudflare Pages project `zihniyavnik-com`. Every push to `main` is built and deployed to [zihniyavnik.com](https://zihniyavnik.com) automatically; no build command is needed.
