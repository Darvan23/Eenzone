# EENZONE — Shop Website

One-page website for EENZONE, a sport clothes shop in Duhok, Kurdistan.
Everything lives in a single file: `index.html`. Open it in any browser to see the site.

## Things to replace before going live

Search `index.html` for these and put in your real info:

1. **WhatsApp number** — replace every `9647500000000` in the `https://wa.me/...` links
   with your real number (country code first, no `+`, no spaces).
   It appears in the header button, hero button, contact section, and the floating green button.
2. **Phone number** — replace `+964 750 000 0000` in the Visit section.
3. **Instagram** — replace `https://instagram.com/eenzone` with your real profile link.
4. **Location** — replace `City Centre — Duhok, Kurdistan Region` with your street/mall,
   and put your Google Maps share link into the "Find us in Duhok" button (`href="#visit"` → your maps URL).
5. **Opening hours** — adjust in the Visit section.
6. **Prices** — the prices on the product cards are examples.

## Adding real photos later

Each product card looks like this:

```html
<div class="tile">
  <svg><use href="#jersey"/></svg>
  <span class="soon">Photo soon</span>
</div>
```

To use a real photo:

1. Make an `images/` folder next to `index.html` and put your photo there (square photos look best, e.g. 800×800).
2. Replace the `<svg>...</svg>` line with:
   ```html
   <img src="images/my-shirt.jpg" alt="Home kit 25/26" style="width:100%;height:100%;object-fit:cover">
   ```
3. Delete the `<span class="soon">Photo soon</span>` line.

Do the same for as many cards as you want — you can copy-paste a whole
`<article class="card">...</article>` block to add more products.

## Putting it online

The simplest free options — just upload `index.html` (drag & drop):

- [Netlify Drop](https://app.netlify.com/drop)
- [Vercel](https://vercel.com)
- GitHub Pages

You can later connect a custom domain like `eenzone.com`.
