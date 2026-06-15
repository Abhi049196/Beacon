# Beacon — Product Launch Page

**Assignment submission by:** Abhishek Kumar
**Dev Store Preview URL:** https://beacon-launch-dev.myshopify.com/
**Theme files:** This repo / attached zip

---

## Files in this submission

```
assets/
  beacon.css               → All styles for all 5 sections

sections/
  beacon-hero.liquid        → Section 1: Hero
  beacon-features.liquid    → Section 2: Feature highlights
  beacon-lifestyle.liquid   → Section 3: Real-world use
  beacon-pricing.liquid     → Section 4: Pre-order pricing
  beacon-footer-custom.liquid → Section 5: Footer

templates/
  page.beacon.json          → Page template wiring all sections together
```

---

## Q1 — What sections and blocks did you build, and how would a marketing team member edit them?

### Sections built

**1. `beacon-hero`** — Full-viewport hero with ambient glow effect.  
Editable fields: eyebrow label, product name/heading, value prop paragraph, original retail price, CTA button text + link, background image.  
Has **Stat badge blocks** — each badge has an emoji icon, a stat value, and a label. Marketing can add/remove/reorder badges by dragging in the editor. No code needed.

**2. `beacon-features`** — Feature highlights in a gap-bordered grid.  
Editable fields: section label, heading, subheading.  
Has **Feature card blocks** — each card has an emoji icon, title, description, and optional stat line. To add a new feature: click "Add block → Feature card" in the editor. To reorder: drag. Supports up to 10 cards; the grid reflows automatically.

**3. `beacon-lifestyle`** — Full-bleed lifestyle image with overlaid copy.  
Editable fields: background image (upload any cycling/outdoor photo), section label, heading, body copy, CTA button text + link. The dark overlay is applied in CSS automatically — marketing just uploads any decent photo.

**4. `beacon-pricing`** — Two-column pre-order section with a conversion card.  
Editable fields: section label, heading, body copy, badge label, sale price, original price, price note, color swatch toggle, CTA button, and a reassurance note below the button.  
Has **Spec line blocks** — each spec is one line of text with a checkmark. Add, remove, or reorder specs without touching code.

**5. `beacon-footer-custom`** — Simple branded footer.  
Editable fields: brand name, logo accent character, tagline, copyright line, privacy + terms link text and URL.  
Has **Footer column blocks** (max 3) — each column has a title and up to 3 links. Marketing can update link text and destination without code.

### How to edit anything
1. Shopify Admin → Online Store → Themes → Customize
2. Click any section in the left sidebar (or click directly on the page)
3. Change text, upload images, or manage blocks in the right panel
4. Save → done. No code was touched.

---

## Q2 — One design decision I spent time on

**The gap-border technique on the features grid.**

Instead of giving each feature card `border: 1px solid rgba(255,255,255,0.08)`, I set the grid container's background to that border color and used `gap: 2px` between grid cells. Each card has a solid dark background, so the gaps between cells reveal the container's background color — which reads visually as a border.

Why it matters: With traditional card borders, you get doubled-up borders where cards meet, and you need extra CSS to suppress border on the first/last card at each edge. The gap-border technique is a single rule on the parent — no edge-case cleanup, no media query adjustments when the column count changes from 3 → 2 → 1 on mobile. The result is a precise, intentional grid that looks closer to how Apple or Nothing approaches feature layouts — the grid structure *is* the design element, not just a container.

This took maybe 20 minutes to get right, mostly in testing at 375px where the 1-column fallback needs to stay clean.

---

## Q3 — What I'd do with another full day

**1. Wire up a real Shopify product**  
Create a `Beacon` product with three variants (Matte Black / Ivory / Signal Orange), price $99 / compare-at $129. Replace hardcoded price text in the pricing section with `{{ product.selected_or_first_available_variant.price | money }}` and pull `compare_at_price` for the strikethrough. Connect the color swatches to variant selection via JS. The CTA button becomes a proper Add to Cart with the variant ID.

**2. Sticky header with late-scroll CTA**  
Add a minimal 60px header that starts transparent (blends with the hero), becomes solid on scroll, and shows a "Pre-order — $99" CTA once the hero section scrolls off screen. This is a high-conversion pattern for hardware launch pages and takes ~2 hours clean.

**3. Image optimization with srcset**  
Replace `| image_url: width: 1920` with proper `srcset` using Shopify's image filter at multiple widths (400, 800, 1200, 1920) and `sizes` attributes so mobile gets a 400px image instead of a 1920px one. Meaningful LCP improvement.

**4. Animated feature card entrance**  
Upgrade the card reveal from a simple fade-up to a stagger sweep — cards entering left-to-right with a 60ms delay each, using CSS `@keyframes` rather than class toggles. Looks significantly more polished and is ~30 lines of CSS + a small JS change.

**5. Video lifestyle section**  
Swap the static lifestyle image for a short looping `<video>` (muted, autoplay, playsinline) with the image as a `poster` fallback. Night cycling footage is freely available. Adds strong atmospheric quality that a still photo can't match.
