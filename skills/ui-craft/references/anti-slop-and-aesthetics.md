# Anti-Slop, Visual Aesthetics & Design-Engineering Craft

Use this reference to eliminate generic AI templates while applying the concrete visual details that make an interface feel intentionally engineered.

---

## 1. Surgical Anti-Slop Checklist

### Hard Clichés (Eliminate Unless Explicitly Requested)
- **Color & Backgrounds:**
  - Purple/indigo gradients on near-black (`#08080F` + `#8B5CF6` / `#A78BFA`).
  - Automatic warm cream + terracotta + high-contrast serif on unrelated briefs.
  - Near-black + single acid-green/vermilion accent used as a reflex.
  - Unmotivated blurred glowing orbs/blobs with no light source, gratuitous dot-grid backgrounds, rainbow washes, or text over busy gradients.
- **Typography & Icons:**
  - Default font pairings (`Inter`, `Geist`, `Space Grotesk`) chosen mechanically without matching the product voice.
  - Mechanically italicizing or accent-coloring one word in every headline.
  - ALL-CAPS tracked eyebrow labels above every section heading.
  - Emojis as UI icons, `✨` sparkles on buttons, or mismatched icon stroke weights.
- **Components & Chrome:**
  - Wrapping every group in identical rounded cards with heavy `rgba(0,0,0,0.1)` drop shadows.
  - Colored left accent bars on every callout, fake pulsing green "Live" dots on static pages, or hover lift animations on non-interactive cards.
  - Identical fade-and-slide-up reveal on every scrolled section.
- **Layout & Copy:**
  - Identical 3-column icon-in-pastel-circle feature grids; decorative fake terminal windows; arbitrary Bento grids; `01 / 02 / 03` numbering on non-sequential items; `New / v2.4 →` pills above every H1; `→` on every button.
  - *Lorem Ipsum*, invented metrics/testimonials, AI filler (*"delve"*, *"seamless"*, *"elevate"*, *"unlock"*), *"It's not X, it's Y"* formulas, telegraph two-word slogans (*"One platform. Infinite possibilities."*).
  - Raw spinners instead of layout-matched skeletons for page or section loads.

### Context-Dependent Effects (Earned, Not Forbidden)
Decorative glassmorphism, dithering, WebGL shaders, horizontal scroll sections, custom cursors, and subtle UI sound (off by default, with a mute toggle) are allowed **only** when they reinforce the product's actual world (e.g., audio, hardware, creative studio, spatial OS) and stay fast on target devices. *(A subtle functional `backdrop-filter: blur(4px)` scrim behind modals/sheets for figure-ground separation is always fine.)*

---

## 2. Positive Aesthetic Workflow (What to Build Instead)

1. **Monochrome First, Accent Last:** Establish hierarchy through spacing, typography, and neutral tonal steps before introducing color. Add **one** intentional accent color strictly for primary CTAs and active states. Prefer `oklch()` for perceptually uniform light/dark palettes (vary lightness, reduce chroma near white/black; derive secondary text on colored surfaces from the foreground/surface hue rather than washed-out gray). Target WCAG `4.5:1` for body copy and `3:1` for large text and UI controls.
2. **Dark Mode by Composition, Not Inversion:** Build dark mode elevation with subtle tonal surface steps and crisp hairlines rather than mechanically inverting light colors or stacking heavy shadows.
3. **Editorial Minimalism Over Card Soup:** Group by meaning (proximity before containers), use a 4-unit spacing scale and `gap` for sibling rhythm, generous negative space, crisp `1px` hairlines (`oklch(0 0 0 / 0.08)` light, `oklch(1 0 0 / 0.1)` dark), and clear typographic contrast. Keep DOM/focus order aligned with visual order at every breakpoint.
4. **Strict Consistency:** One icon family (matching stroke weight), one card treatment (border/shadow/radius), consistent media aspect ratios, left-aligned text by default, and uniform vertical rhythm above section titles.
5. **Spend Boldness in One Place:** Let one hero visual, interactive preview, or signature detail carry the page's personality while surrounding chrome stays calm.
6. **Real Copy & Content:** Use realistic names, active-voice buttons (*"Save API Key"* not *"Submit"*), and matching vocabulary across flows (*"Publish"* → toast *"Published"*). On greenfield concepts without supplied assets, use procedural SVG/Canvas visuals or clearly labeled placeholder specs instead of invented testimonials or metrics.

---

## 3. Design-Engineering Micro-Craft

### Concentric Border Radius
When nested rounded containers share an even inset (padding ≤ `24px`), compute the outer radius so corners never pinch:
```text
outerRadius = innerRadius + padding + outerBorderWidth
```
*(Example: `8px` inner radius + `8px` padding = `16px` outer radius. If padding is > `24px` or asymmetric, treat layers as independent surfaces.)*

### Optical Alignment
- Center the box mathematically first, then adjust visually (e.g., shift a triangular play glyph `1–2px` toward its point while keeping the circular button centered).
- Give trailing icons `2px` less `padding-inline-end` so visual whitespace balances with the text side.

### Layered Shadows as Borders (OKLCH)
Use structural borders on inputs/dividers and subtle layered shadows on elevated surfaces:
```css
:root {
  --shadow-border:
    0 0 0 1px oklch(0 0 0 / 0.06),
    0 1px 2px -1px oklch(0 0 0 / 0.06),
    0 2px 4px 0 oklch(0 0 0 / 0.04);
  --shadow-border-hover:
    0 0 0 1px oklch(0 0 0 / 0.08),
    0 1px 2px -1px oklch(0 0 0 / 0.08),
    0 2px 4px 0 oklch(0 0 0 / 0.06);
}
.dark {
  --shadow-border: 0 0 0 1px oklch(1 0 0 / 0.08);
  --shadow-border-hover: 0 0 0 1px oklch(1 0 0 / 0.13);
}
```

### Subtle Image Outlines
For photos that blend into the page background, add an inward `1px` outline (`outline: 1px solid oklch(0 0 0 / 0.1); outline-offset: -1px;` light, `oklch(1 0 0 / 0.1)` dark) so edges stay crisp without shifting layout. Skip on transparent logos/cutouts.

### Typography Precision & Responsive Layout
- **Voice-matched pairings (examples, not rigid defaults):** *Editorial* (`Newsreader` / `Fraunces` + `Plus Jakarta Sans`), *Technical / Dev* (`IBM Plex Sans` + `JetBrains Mono`), *Modern Geometric* (`DM Sans` or self-hosted `Switzer` / `Satoshi`), *Humanist / Warm* (`Source Serif 4` + `Instrument Sans`).
- **Floor & measure:** Keep `1rem / 16px` as the ordinary web body floor (and `≥ 16px` on mobile inputs to prevent iOS focus zoom); `max-width: 65ch; line-height: 1.6;` for body copy (`45–75ch` range).
- **Display tracking & smart wrapping:** Tighten large display headings (`letter-spacing: -0.02em`; never on body text). Use `text-wrap: balance` on short headings, `text-wrap: pretty` on short descriptions, and `overflow-wrap: anywhere` on long URLs/tokens.
- **Component responsiveness:** Prefer CSS `@container` queries over rigid global viewport breakpoints so cards and widgets adapt cleanly inside any slot.
- **Flex truncation:** Put `min-width: 0; flex: 1;` on the flexible container, `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` on the text, and `flex-shrink: 0` on adjacent avatars/actions.
- **Stable dynamic numbers:** Apply `font-variant-numeric: tabular-nums` on timers, counters, prices, and numeric table columns.

### Icon Craft
- **Match stroke to adjacent text weight (24px grid):** Regular `400` → `1.5px` stroke; Medium/Semibold `500–600` → `2px`; Bold `700` → `2.5px`.
- **Single SVG via `currentColor`:** Drive hover/active/disabled via CSS `color` and `opacity` instead of swapping colored assets.
- **Outline default → Filled active:** Use outline icons at rest and filled variants for active tabs, bookmarks, and likes (same silhouette and slot size).
