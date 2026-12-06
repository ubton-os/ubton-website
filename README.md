# ubton-website

The project site for Ubton OS. Plain HTML and CSS, no build step, no
JavaScript, no external requests.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The page |
| `style.css` | Styles |
| `assets/` | Logo, wallpaper, social card |

## Deploy

The site is static. Serve it from GitHub Pages (`main` branch, root), any
static host, or a CDN. The `.nojekyll` file keeps GitHub Pages from running
Jekyll over the assets.

## Editing

- Keep the palette: ink `#10231f`, teal `#0f8b78`, sand `#f4efe6`.
- Update the download links when a release is published.
- Keep the page dependency-free. If it needs a build step, it is too heavy
  for a project about lightness.

## License

MIT for the site code. Logo and wallpaper are CC BY-SA 4.0. See `LICENSE`.
