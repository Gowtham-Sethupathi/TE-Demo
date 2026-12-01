# Website Demos

Each demo lives in its own folder and gets its own link on Vercel:

| Demo | Link |
| --- | --- |
| Vetri Makeovers (Tamil bridal makeup) | `/makeup-artist-tamil/` |
| Aria Valentine (makeup artist) | `/makeup-artist/` |
| Pearlcrest Dental | `/dental-clinic/` |

The root `index.html` lists every demo.

## Adding a new demo

1. Create a folder with a short, lowercase, hyphenated name, e.g. `jewellery-shop/`.
2. Put the page in it as `index.html`.
3. Put that demo's images in `jewellery-shop/images/` and link them as `images/photo.jpg`.
4. Add a card for it in the root `index.html`.
5. Commit and push — Vercel redeploys automatically, and the demo is live at
   `https://<your-site>.vercel.app/jewellery-shop/`.

`vercel.json` sets `trailingSlash: true` so `/jewellery-shop` always becomes `/jewellery-shop/`,
which keeps the relative `images/...` paths working.
