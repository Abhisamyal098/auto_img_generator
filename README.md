AI Image Generator – Static Site

Preview locally

- Option 1: Open `index.html` directly in a browser.
- Option 2: Serve a local web server from this folder:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

Pages

- `index.html`: Generate images
- `gallery.html`: Responsive gallery grid
- `about.html`: Project details
- `contact.html`: Contact form (demo only)
- `privacy.html`, `terms.html`: Legal pages
- `404.html`: Not found

Notes

- Styles are in `assets/css/styles.css` and Tailwind CDN is used for utility classes.
- The generation endpoint expects an API key to be injected by your deployment environment.
