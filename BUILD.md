# fredericomatosferreira.com: build and launch guide

This folder **is** the finished website. `index.html` is a plain static page (HTML, CSS and a few lines of JavaScript) exported from the approved design. Desktop has been checked pixel by pixel against the design: **0 pixels different at 1440 px wide**, with the real fonts.

The job is to **ship it, not redesign it**.

---

## 1. What's in the folder

```
index.html                       the whole site: markup, styles and script in one file
assets/
  nata_tile.webp                 hero tile, front (pastel de nata), 1100×1100, 264 KB
  stroop_tile.webp               hero tile, back (stroopwafel), 1100×1100, 319 KB
  nata_tile-640.webp, stroop_tile-640.webp   640×640 versions; browsers pick them via srcset on phones and desktops (3x phones still get 1100)
  og.png                         1200×630 link preview (LinkedIn, WhatsApp, Slack)
  favicon.svg                    browser tab icon: an azulejo tile with an F
  apple-touch-icon.png           180×180 PNG of the same icon, for iPhone home screens
  azulejo-border.svg             the four border motifs; repeats across the top and bottom strips at any width
  hobby-tile.svg                 tile frame behind each "Off the clock" icon
404.html                         "This tile fell off the wall" page, served by Vercel for unknown URLs
robots.txt, sitemap.xml          for search engines
vercel.json                      cache headers only (fonts 1 year, other assets 1 day); no build settings
  fonts/                         self-hosted fonts, no Google Fonts dependency
    instrument-serif-latin-400-normal.woff2
    instrument-serif-latin-400-italic.woff2
    inter-latin-400-normal.woff2
    inter-latin-500-normal.woff2
    ibm-plex-mono-latin-400-normal.woff2
    ibm-plex-mono-latin-500-normal.woff2
references/                      what it must look like (do NOT deploy this folder)
  desktop-1440.png
  tiles-turned-over-1440.png
  tablet-768.png
  phone-390.png
BUILD.md                         this file
PROMPT.md                        the prompt to give Claude
```

There's no build step, no framework and no dependencies. Opening `index.html` in a browser shows the site.

---

## 2. Design tokens (for reference only; don't change them)

**Colours**

| Token | Hex | Used for |
|---|---|---|
| Paper | `#FAF8F3` | Page background |
| Card | `#FFFFFF` | Cards, "How I work" band, tile fronts |
| Ink | `#16181D` | Headlines, strong text |
| Body | `#44474F` | Paragraphs |
| Muted | `#6B6F78` | Labels, years, small print |
| Cobalt | `#1E3F8F` | Brand blue: tiles, rules, links, buttons |
| Line | `#E4E1D8` | Card borders |

**Type**

| Role | Font | Size |
|---|---|---|
| Hero headline | Instrument Serif 400 | 84 px, line-height 0.98, letter-spacing −2 px |
| Section titles | Instrument Serif 400 | 44 px |
| Closing headline | Instrument Serif 400 (+ italic) | 72 px |
| Body | Inter 400 | 15–18 px |
| Labels / kickers | IBM Plex Mono 400 | 10–12 px, letter-spacing 2 px, uppercase |

**Layout:** content width 1240 px, side padding 48 px, centred. Hero grid is `1fr calc((100% - 56px) / 3)` with a 96 px gap (above 1024 px the hero tile is exactly one career-tile column wide, so its edges line up with the third career tile), and the top of the tile lines up with the top of the headline.

---

## 3. Behaviour (already implemented in `index.html`; keep exactly)

**Hero tile**
- Every 2.5 s the tile turns over in 3D (`rotateY`, 1.3 s, always the same direction) with a slight lift (`scale(1.06)`) at the midpoint. It runs as two halves (ease-in, then ease-out) so the caption swap is tied to the moment the tile is edge-on. It rests while the tile is off-screen or under the mouse.
- The old caption fades out as the tile turns away; the new one fades in as the other face settles.
- Front: pastel de nata + "Originally from **Portugal**". Back: stroopwafel + "Currently living in **the Netherlands**".
- The caption is **outside** the animated element on purpose. Text inside a continuously animated element goes blurry.
- With `prefers-reduced-motion: reduce`, it doesn't flip and stays on the nata.

**Six career tiles**
- Click, Enter or Space turns a tile over (3D `rotateY(180deg)`, 0.8 s) and back again.
- State lives in `aria-pressed` on each `<button class="tile">`. CSS does the rest.
- The ↻ badge fades out while a tile is turned over.
- The "Tap a tile to turn it over" pill pulses four times, and stops for good once any tile is turned.
- Case-study backs (Nonius, Jumia, AG5) keep their text and figures together, centred like the short backs.
- Porto, FEUP and the Netherlands have short, centred backs. Nonius, Jumia and AG5 have case studies with three numbers.
- Links under FEUP, Nonius, Jumia and AG5 open the company site in a new tab.

**Off the clock** hobbies are small azulejo tiles; on devices with a mouse they lift slightly on hover.

**Top and bottom strips** are one repeating background (`assets/azulejo-border.svg`), so they fill any screen width.

**Everything else** is static. Every external link opens in a new tab with `rel="noopener"`.

---

## 4. Responsive behaviour (already implemented)

| Width | Changes |
|---|---|
| > 1024 px | The design, exactly |
| ≤ 1024 px | Side padding 32 px; hero tile 260 px; headline 64 px |
| ≤ 860 px | Career tiles in 2 columns |
| ≤ 680 px | Single column everywhere; hero tile below the text (max 280 px, centred); headline 46 px; hobby tiles 3 per row, last two centred; closing section stacked |

Tested at 1440, 1024, 900, 768, 390, 375, 360 and 320 px: no sideways scrolling, and no text overflows on any tile back. At ≤ 380 px the side-project cards tighten their padding and figures so nothing runs past the screen.

The page also carries `Person` structured data (JSON-LD in the `<head>`) linking LinkedIn and Substack.

---

## 5. Deploy (recommended: Cloudflare Pages, free)

1. Create a GitHub repository, for example `fredericomatosferreira-site`, and push this folder (without `references/`).
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick the repo.
3. Build settings: framework **None**, build command **empty**, output directory **`/`**.
4. Deploy. You'll get a `*.pages.dev` link. Check it against `references/`.

Netlify and Vercel work the same way: no build command, publish directory is the root.

---

## 6. Domains

**Main site:** `fredericomatosferreira.com`, without www.

1. In Cloudflare Pages → your project → **Custom domains** → add `fredericomatosferreira.com`, then also add `www.fredericomatosferreira.com`.
2. If the domain is registered elsewhere, either move its nameservers to Cloudflare (easiest) or add the DNS records Cloudflare shows you.
3. Redirect `www` → the version without www with a **301** (Cloudflare: Rules → Redirect Rules).

**Redirect the others (301) to `https://fredericomatosferreira.com`:**
- `fredferreira.io`, the short version for saying out loud.
- `fredericoferreira.net`: redirect it, or let it lapse at renewal.

HTTPS is automatic on Cloudflare.

---

## 7. After launch: checklist

- [ ] Open the live site on a laptop and a phone, and compare with `references/`.
- [ ] Watch the hero for 10 s: the pastry and caption always swap together.
- [ ] Turn over all six tiles, by mouse and by keyboard (Tab, then Enter).
- [ ] Click every link: FEUP, Nonius, Jumia, AG5, Substack, LinkedIn.
- [ ] Paste the URL into **LinkedIn Post Inspector** (linkedin.com/post-inspector) and check the preview image shows.
- [ ] Put the URL on your CV's **"Explore my CV"** button.
- [ ] Add it to LinkedIn → Contact info → Website, and to your Substack About page and email signature.
- [ ] Optional: add privacy-friendly analytics (Cloudflare Web Analytics is free and needs no cookie banner).

---

## 8. Making changes later

Edit `index.html` directly. Copy lives in plain text, and each section is a `<section>`.
- **Change a career tile:** edit the text inside that tile's `<button class="tile">`.
- **Change a number:** search for it, e.g. `30,000+`.
- Keep the colours, fonts and spacing from section 2, so every change still matches.

---

## 9. Credits and licences

- Fonts: Instrument Serif, Inter and IBM Plex Mono, all under the SIL Open Font License 1.1. Free to self-host.
- Tile illustrations: made by Fred.
- Everything else: original to this site.
