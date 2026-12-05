# On Cue Home – Squarespace redesign

`index.html` is a self-contained, Apple-style redesign of oncuehome.com (dark hero with glow, scroll-reveal animation, interactive capability tiles, sticky-stacking solution cards, count-up stat). All copy comes from the current site. No external libraries or fonts; it uses the Inter (your company font, loaded from Google Fonts, falling back to the system font).

## Publish on Squarespace (7.1)

Code Blocks need a Business plan or higher.

1. **Pages → Home → Edit.** Add a new **blank section**, then add a **Code Block** (`/` → Code). Untick *Display Source*.
2. Open `index.html`, copy everything between `BEGIN ON CUE BLOCK` and `END ON CUE BLOCK` (the `<style>`, the `<div class="oc">…</div>`, and the `<script>`), and paste it in.
3. Make it full-bleed: in the section's **Edit section → Format**, set *Section height: Custom*, width *Full*, and remove padding (set all to 0). Delete the old sections.
4. Hide Squarespace's own header/footer on this page, since the block has its own nav and footer. In **Website → Pages → Home → gear → Navigation & SEO** hide it, or in **Design → Custom CSS** add:
   `body.homepage #header, body.homepage #footer-sections {display:none}`
   (Or keep Squarespace's header and delete the `<nav class="nav">…</nav>` from the block.)
5. Page **gear → SEO** keep the existing title and description. The favicon and apple-touch-icon are unchanged.

Notes
- The Contact button links to `/contact`, and Privacy, Terms and Cookies to `/privacy`, `/terms` and `/cookies`; these are the existing pages.
- Brand orange is `#F79917` (from the apple-touch-icon). Change it once, in `--orange`.
- Photos and the four Home app screens are loaded from your existing Squarespace image library (`images.squarespace-cdn.com`), so nothing needs uploading. If you delete those files from Squarespace, the page images will break.
- The phone images have white backgrounds, so they sit on light sections (blend mode `multiply`). Transparent PNGs would let them sit on dark sections too.
