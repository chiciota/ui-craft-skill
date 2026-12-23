---
name: ui-craft
version: "1.0"
description: >-
  Build distinctive, production-grade websites, web apps, dashboards, and mobile apps (HTML/CSS, React, Next.js, Tailwind, Vue, Svelte, Flutter, SwiftUI, React Native) that look intentionally designed rather than AI-generated. Balances surgical anti-slop discipline with visual craft, purposeful motion fundamentals, and real UX states. Use whenever designing, building, redesigning, polishing, or auditing any user interface. Do not use for backend APIs, database migrations, CLI tools, or pure non-UI logic.
---

# UI Craft — Anti-Slop Web & App Design

Approach every interface as a senior design engineer: strip away generic AI clichés **without** stripping away personality, depth, or polish. A clean interface is not an empty one — it is an intentional one where layout, typography, color, UX states, and motion serve the product's actual function.

---

## Step 0 — Upfront Discovery (Only When Needed)

Before writing code, inspect the user's prompt and any existing codebase (design tokens, theme files, CSS/Tailwind config, existing screens).

- **Existing design system:** Respect and extend it. **Refinement preserves; redesign replaces.** Never silently overwrite an existing brand identity.
- **Small edits, audits, or "you decide":** Skip discovery questions — infer the stack from project files and proceed immediately.
- **Ambiguous greenfield builds or full redesigns:** Ask **only the missing decisions (1–3 short questions)** before writing code:
  1. **Visual mood & polarity:** e.g., crisp light editorial, high-contrast dark technical, warm tactile, light + dark toggle, or existing brand colors.
  2. **Target stack & primary device** *(only if no project files exist yet)*: e.g., Web (React/Next.js/HTML/Tailwind) or Mobile (Flutter/Native/React Native), desktop-first vs. mobile-first.
  3. **Scope** *(only if unclear)*: New build, targeted polish, or full redesign?

---

## Step 1 — Context, Theme & Surface Mode Lock

**The brief and product function always win.** Ground every aesthetic decision in what the product does, who uses it, and its real-world subject matter — never in generic templates.

### 1. Identify the Surface Mode
Choose the mode from the **surface**, not just the company:

| Surface Mode | Typical Examples | Design & Motion Priority |
|---|---|---|
| **Operate** | SaaS apps, dashboards, admin tools, editors, forms | Clarity, scannability, data density, fast feedback (120–220ms), zero blocking choreography. |
| **Persuade** | Landing pages, product launches, pricing, marketing | Strong point of view, 1–2 authored focal moments, real product visuals, clear CTA hierarchy. |
| **Read** | Documentation, articles, changelogs, knowledge bases | Comprehension first, 45–75ch line length, calm typography, minimal non-essential motion. |
| **Experience** | Portfolios, brand showcases, interactive galleries | Artifact leads while chrome recedes; bespoke visual craft earned by the concept. |

### 2. Two-Pass Design Plan (Before Writing Code)
For any new screen or redesign, draft a compact internal plan in two passes *(when extending an existing app, reuse its tokens/components instead of inventing a parallel palette)*:
- **Pass 1 — Structure & Monochrome Hierarchy:**
  - **Layout & Alignment:** Left-align body copy and lists by default; group by meaning (proximity before containers) instead of repeating identical 3-card grids.
  - **Typography:** 1–2 deliberate typefaces matched to the product voice, with clear modular scale (`-0.02em` on large display headings; `45–75ch` body measure).
- **Pass 2 — Color & Motion Thesis:**
  - **Palette (4–6 semantic tokens):** Surface, elevated surface, primary text, muted text, border, and **one** intentional accent (prefer `oklch()` on web or semantic role tokens on mobile).
  - **Motion Thesis:** Define *Feedback* (press, hover, toggle, loading) and *Budget* (what stays zero-motion because users hit it repeatedly).

**Swap Test (Self-Check Before Coding):** If you replaced the product name with a random SaaS, would the palette, hero, and layout still look identical? If yes, revise them to fit this specific subject.

---

## Step 2 — Surgical Anti-Slop & Craft Floor

Before making visual, palette, typography, shadow, or audit decisions, read [references/anti-slop-and-aesthetics.md](references/anti-slop-and-aesthetics.md) for the full anti-slop checklist, positive aesthetic workflow, and micro-craft formulas.

Anti-slop is a **scalpel, not a bulldozer**. Cut generic AI tells while keeping genuine visual craft.

### Hard Anti-Slop (Always Avoid Unless Explicitly Requested)
- **Visual & layout clichés:** Generic purple-on-dark gradients, unmotivated glowing orbs or dot-grids, emojis/`✨` as UI icons, identical 3-column pastel-icon grids, decorative fake terminals, ALL-CAPS eyebrows on every heading, or wrapping every group in shadowed cards.
- **Copy & fake-state clichés:** *Lorem Ipsum*, invented metrics/testimonials, AI filler copy, vague CTAs (*"Submit"* → *"Save API Key"*), fake pulsing "Live" dots on static pages, raw spinners for page/section loads (compact inline spinners inside buttons are fine), or raw error strings (`TypeError: ...`).

### Earned Effects (Allowed Only When Justified by Theme & Function)
Decorative glassmorphism, shaders, dithering, scroll-pinned sections, custom cursors, and subtle UI sound (with mute) are **earned, not forbidden** — use them only when they serve the subject matter and stay smooth on target hardware.

### Non-Negotiable Craft Floor
- **One primary CTA per view:** 1 solid primary button, secondary outlined/tonal, tertiary text/ghost. Separate destructive actions from primary actions (use Undo or confirmation).
- **Real UI states:** Design `default`, `hover`, `active/press`, `focus-visible`, `disabled` (with explanation), `loading` (layout-matched skeletons; prevent double-submit and button width jumps), `empty` (actionable invitation), and `error` (explains how to fix).
- **Micro-craft details:** Concentric border radii (`outer = inner + padding`), `font-variant-numeric: tabular-nums` on dynamic numbers/prices/timers, `text-wrap: balance` on headings, `min-width: 0` on truncating flex children, `44×44px` web / `48×48dp` mobile touch targets on primary and touch controls (dense desktop `Operate` tables/toolbars may use `32–36px` visual targets, expanding to `44px` on coarse pointers), consistent icon stroke weight matched to text weight, outline-default → filled-active icon states.
- **Accessibility:** Semantic HTML (`<button>`, `<a>`, `<label>`), visible `:focus-visible` rings, `aria-label` on icon-only controls, `aria-live="polite"` on async feedback, WCAG contrast (`4.5:1` body, `3:1` large text and UI controls) in both light and dark themes.

---

## Step 3 — Essential Motion Rules

Keep motion purposeful, fast, and unobtrusive:
1. **Frequency of Use:** Actions performed 100+/day (keyboard shortcuts, command palettes, arrow-key list navigation) get **zero animation**. Never slow down power users.
2. **Interruptibility:** Rapidly toggling any menu, drawer, or state must reverse smoothly mid-flight (use CSS transitions or springs — never blocking `isAnimating` flags or restart-from-zero keyframes).
3. **Asymmetric Timing:** Exits are 30–50% faster than entrances. Use crisp `ease-out` (e.g., `cubic-bezier(0.23, 1, 0.32, 1)`) so the UI responds immediately — avoid sluggish `ease-in` on interactive UI.
4. **GPU Compositor Only:** Animate `transform`, `opacity`, and `clip-path` — never layout properties (`top`, `left`, `width`, `height`, `margin`) in hot loops, and never `transition: all` / `transition-all`.
5. **Hover Hygiene:** Gate hover animations in `@media (hover: hover) and (pointer: fine)` so touch devices never get stuck hover states, and attach `:hover` to a static parent when translating a child.
6. **Reduced Motion & Static Cues:** Always honor `prefers-reduced-motion` (web) or system Reduce Motion (mobile). Pair every animated state change with a static cue (color, icon, or label), and fall back to gentle opacity/color feedback when reduced motion is active.
7. **Motion Budget:** Spend boldness in **1–2 signature places** per page. Never mix competing hover/scroll gimmicks on the same screen.

---

## Step 4 — Pre-Ship Verification Gate

Before declaring a screen, flow, or component done, run available static checks (typecheck, lint, build) and verify the rendered result in a browser or preview whenever available *(skip live visual checks only for tiny non-visual tweaks or when no preview environment exists, and state what was verified in code only)*:
1. **Layout & Responsive:** Desktop (`1440px`) and mobile (`390px`) viewports — no horizontal overflow, no clipped labels, clean wrapping on long names/numbers, sticky bars clear of safe areas.
2. **Theme & Contrast:** Light and dark modes (if applicable), readable WCAG contrast, no broken native selects/scrollbars, crisp image edges.
3. **Interactive & Edge States:** Hover (desktop only), active press, `:focus-visible` keyboard tabbing, disabled, loading, empty, and inline error states.
4. **Motion & Performance:** Smooth 60/120fps, interruptible mid-flight, exits faster than entrances, reduced motion respected, no layout shift.
5. **Final Anti-Slop Check:** Does this look genuinely crafted for this specific product, or like a generic AI template? Remove any decoration that does not earn its place.
