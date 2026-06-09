# HMCS Frédérick Rolette – Tobacco & Vaping Cessation Resources

A static information portal aggregating smoking and vaping cessation resources for CAF members and Nova Scotia civilians. Designed to be hosted as a single HTML file (GitHub Pages, Netlify, or any static host).

---

## Updating Content

All resource data lives in `index.html`. There are four sections, each with an `id` anchor:

| Section ID    | Contains                                                        |
|---------------|-----------------------------------------------------------------|
| `#on-base`    | Base pharmacy / NRT program, CAF Butt Out program (CFMWS)       |
| `#provincial` | NSHA, Tobacco Free NS, Lung Association NS & PEI, Smoke-Free NS |
| `#pans`       | PANS community pharmacy clinics (clinic finder + quit service)  |
| `#contact`    | Halifax Health Promotion Services (PSP) email and phone         |

### Link verification log

All external links were last verified in **June 2026**:

| Resource                          | URL                                                                | Status |
|-----------------------------------|--------------------------------------------------------------------|--------|
| NSHA Stop Smoking Program         | `mha.nshealth.ca/en/stop-smoking-program`                          | ✅ Live |
| Tobacco Free NS                   | `tobaccofree.novascotia.ca`                                        | ✅ Live |
| Smoke-Free Nova Scotia            | `smokefreens.ca`                                                   | ✅ Live |
| Lung Association NS & PEI         | `lungnspei.ca/help-me-quit`                                        | ✅ Live |
| PANS clinic finder                | `pans.ns.ca/CPPCC`                                                 | ✅ Live |
| PANS quit service                 | `pans.ns.ca/quit-smoking-programs`                                 | ✅ Live (replaced old slug that now redirects to PANS homepage) |
| CAF Butt Out (CFMWS)              | `cfmws.ca/support-services/health-wellness/health-promotion/for-individuals/butt-out` | ✅ Live |
| 811 Quitline / text 902-700-7700  | `tel:` / `sms:` links                                              | ✅ Confirmed via Tobacco Free NS |
| PANS phone 902-422-9583           | `tel:` link                                                        | ✅ Confirmed via PANS contact page |
| Health Promotion 902-722-4956     | `tel:` link                                                        | ✅ Confirmed via CFMWS Halifax |

> Talk Tobacco (Indigenous-focused quit support) was evaluated but **not added** — it currently serves BC, MB, ON and SK only, not Nova Scotia.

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
