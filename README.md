# HMCS Frédérick Rolette – Tobacco & Vaping Cessation Resources

A static information portal aggregating smoking and vaping cessation resources for CAF members and Nova Scotia civilians. Designed to be hosted as a single HTML file (GitHub Pages, Netlify, or any static host).

---

## Updating Content

All resource data lives in `index.html`. There are four sections, each with an `id` anchor:

| Section ID    | Contains                                      |
|---------------|-----------------------------------------------|
| `#on-base`    | Base pharmacy / NRT program                   |
| `#provincial` | NSHA, Smoke-Free NS, Tobacco Free NS          |
| `#pans`       | PANS community pharmacy clinics               |
| `#contact`    | Halifax Health Promotion Services email       |

### Changing a phone number

1. Find the `<a class="btn" href="tel:...">` tag in the relevant section.
2. Update **both** the `href` value (use `+1XXXXXXXXXX` format, no dashes) and the visible button text (use `+1 XXX-XXX-XXXX` for readability).

### Changing a link

1. Find the `<a class="btn" href="...">` tag.
2. Update the `href`. External links should always include `target="_blank" rel="noopener"`.

### Updating the "Last reviewed" date

In the `<footer>`, update the text inside `<span class="updated">`:

```html
<span class="updated">Content last reviewed: Month YYYY</span>
```

---

## Running Locally

No build step required — just open `index.html` in a browser:

```bash
# macOS / Linux
open index.html

# Or serve via Python for accurate MIME types
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## Deployment

Push `index.html` and `IMG_2434.png` to the root of any static host. Both files must be in the **same directory** for the crest image to load.

| Platform      | Steps                                                    |
|---------------|----------------------------------------------------------|
| GitHub Pages  | Enable Pages on the repo, set source to `main` / root   |
| Netlify       | Drag-and-drop the folder into the Netlify dashboard      |
| Base server   | Copy both files to the web root via SCP/SFTP             |

---

## Design Tokens

Colours and spacing are defined as CSS custom properties at the top of the `<style>` block in `index.html`. To change the brand palette, edit the `:root` block:

```css
:root {
  --navy:        #0a2a4a;   /* primary dark blue  */
  --crest-blue:  #1e6bd6;   /* secondary blue     */
  --accent-gold: #d4a843;   /* gold accent        */
  /* … */
}
```

Dark mode overrides live in `@media (prefers-color-scheme: dark)` immediately below.

---

## Accessibility Notes

- Decorative emoji use `aria-hidden="true"` so screen readers skip them.
- All interactive elements have `:focus-visible` gold outlines.
- Animations are disabled for users who prefer reduced motion (`prefers-reduced-motion: reduce`).
- External links use `rel="noopener"` to prevent tab-napping.
