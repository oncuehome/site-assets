# On Cue Home – Squarespace redesign

`index.html` is a self-contained, Apple-style redesign of oncuehome.com (dark hero with glow, scroll-reveal animation, interactive capability tiles, sticky-stacking solution cards, count-up stat). All copy comes from the current site. No external libraries or fonts; it uses the Inter (your company font, loaded from Google Fonts, falling back to the system font).

## Publish on Squarespace (7.1)

Code Blocks need a Business plan or higher.

1. **Pages → Home → Edit.** Add a new **blank section**, then add a **Code Block** (`/` → Code). Untick *Display Source*.
2. Open `index.html`, copy everything between `BEGIN ON CUE BLOCK` and `END ON CUE BLOCK` (the `<style>`, the `<div class="oc">…</div>`, and the `<script>`), and paste it in.
3. Make it full-bleed: in the section's **Edit section → Format**, set *Section height: Custom*, width *Full*, and remove padding (set all to 0). Delete the old sections.
4. Header and footer: the block has no nav or footer of its own. The site-wide header and footer come from the three snippets in `website/` (Header injection, Footer injection, Custom CSS), which build the redesigned nav and the short footer (© On Cue Home · Privacy · Terms · Cookies) on every page. Do not hide them. The Apple trademark wording lives in the Terms page (`website/terms-trademarks-section.md`).
5. Page **gear → SEO** keep the existing title and description. The favicon and apple-touch-icon are unchanged.

Notes
- The Contact button links to `/contact`, and Privacy, Terms and Cookies to `/privacy`, `/terms` and `/cookies`; these are the existing pages.
- Brand orange is `#F79917` (from the apple-touch-icon). Change it once, in `--orange`.
- Photos (house, kitchen) and the logo load from your Squarespace image library (`images.squarespace-cdn.com`). If you delete those files from Squarespace, they will break.
- The Home app screenshots live in `home-screenshots/` in this repo and load from GitHub Pages (`https://oncuehome.github.io/site-assets/home-screenshots/`), the same place as the iOS icon. They only appear once this branch is merged to `main`. The screenshots are transparent so they work on dark backgrounds.
- `home-screenshots/` holds web-sized (640px wide, about 80 KB) copies of the full-size `oncue_*.png` originals in the repo root. Use the small ones on the page; the originals are about 2.5 MB each.
- Four screens with people's names (Kristi's Office, Peter's Office, Sam's Bedroom, Sam's Office) are not used on the page.
- To add or swap a screen: add a `.webp` to `home-screenshots/`, then add a `<figure class="ph">` to the gallery and, for a tile, an entry in the `IM` and `PH` lists in the script.

## Other pages

Each inner page is a pair of Code Blocks with your existing Squarespace content between them. Preview files (`contact.html`, `legal.html`) show the result in a browser.

- **Contact, single block** (`/contact`): `contact-page.html` is the whole page in ONE Code Block (banner, your new lead-intake form posting to the Worker with the Turnstile check, call/email cards). Do not paste it until the Worker is deployed, the Turnstile key is right and a live test has reached Backstage. It replaces the three-part version below.
- **Thank you** (`/thank-you`): `thank-you.html` in one Code Block. The contact form redirects here after a successful submit. Set the page to Not linked and hide it from search engines.
- **Contact, old three-part version** (`/contact`): put `contact-top.html` in a Code Block at the top of the page, keep your existing Squarespace Form Block under it, then put `contact-bottom.html` in a Code Block below the form.
- **Privacy, single block** (`/privacy`): `privacy-page.html` is the whole page (banner plus the full policy wording) in ONE Code Block, replacing the old text block.
- **Terms, single block** (`/terms`): `terms-page.html`, banner plus the full terms wording including Trademarks and image use, in ONE Code Block.
- **Cookies, single block** (`/cookies`): `cookies-page.html`, banner plus the full cookie wording, in ONE Code Block.
- **Older two-part versions** (Privacy, Terms, Cookies): put `privacy-top.html`, `terms-top.html` or `cookies-top.html` in a Code Block above the existing text block. No bottom block is needed. The legal wording itself is never rewritten here, so it stays exactly as published.
