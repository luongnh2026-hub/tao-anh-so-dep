# Design System: Tạo Ảnh Số Đẹp — Social Banner Proofing Studio

## 0. Dials
VARIANCE: 6 | MOTION: 4 | DENSITY: 7

## 1. Atmosphere
A focused Vietnamese graphic-proofing workbench built for SIM số đẹp sellers and social media operators. Clean daylight studio surfaces on crisp Zinc neutrals, hairline structural dividers instead of stacked card clutter, tabular monospace measurements for dimensions and hex codes, and restrained Vermilion Seal accents that mirror traditional red ink stamps without visual noise.

## 1b. Signature element (mandatory, exactly one)
**Live Proofing Crop-Mark Artboard** — The live `<canvas>` preview sits inside a calibrated proofing tray framed by four hairline `L`-shaped registration crop-marks and a real-time monospace dimension/aspect-ratio bar (`1200 × 900 px · 4:3`) that updates instantaneously with every ratio switch, text edit, or background upload. Layer: **materiality & data**. Owned by this product because users are producing exact-ratio visual assets for Facebook, Zalo, Instagram, and TikTok rather than browsing generic content.
Sustained in: the asymmetric studio masthead (hairline rule + live spec readout), the corner crop-marks framing the artboard, and the export bar displaying exact output filenames and pixel specs in monospace.

## 2. Palette and roles
- **Paper Zinc** (`#F8F8FA`) — Page backdrop
- **Studio White** (`#FFFFFF`) — Primary control rail and masthead surface
- **Proof Mat** (`#ECECEF`) — Recessed proofing tray behind the live canvas
- **Hairline Zinc** (`#DCDCE2`) — Structural `1px` rules, dividers, and input borders
- **Muted Zinc** (`#52525B`) — Secondary labels, helper notes, and metadata (WCAG AA+ on white)
- **Charcoal Ink** (`#18181B`) — Primary headings, values, and secondary JPG export button (never `#000000`)
- **Vermilion Seal** (`#C8322B`) — Singular accent (65% saturation): primary PNG export CTA, selected preset border/badge, focus rings, and registration mark highlight
- **Vermilion Deep** (`#A92620`) — Hover/pressed state for the singular accent
- **Error Crimson** (`#B91C1C`) — Inline validation messages below inputs

## 3. Typography
- **Display & UI**: `Be Vietnam Pro` — clean geometric Vietnamese diacritics, tight display tracking (`-0.025em`), hierarchy driven by weight (`600`/`700`) and color rather than oversized headlines; fluid title via `clamp(1.35rem, 2.6vw, 1.85rem)`.
- **Body**: `Be Vietnam Pro`, base `1rem` (`16px`), relaxed leading `1.55`, max line width `65ch`.
- **Mono**: `JetBrains Mono` (`font-variant-numeric: tabular-nums`) — pixel sizes, aspect ratios, slider percentages, hex color readouts, and export filenames.
- **Canvas Export Font**: `Nunito` (`900`) — reserved strictly for rendering the thick rounded outlined SIM numbers on `<canvas>`.
- **Banned**: `Inter`, generic serifs in software UI.

## 4. Components
- **Buttons**: Min tap height `44px`, tactile `:active` press (`translateY(1px) scale(0.99)`), crisp `2px` `#C8322B` `:focus-visible` ring, zero outer glow, zero custom cursors.
- **Containers**: Divider-driven control sections (`border-top: 1px solid #DCDCE2`) inside a unified studio workbench instead of repeated generic boxed cards.
- **Inputs**: Label strictly ABOVE, helper note in markup, inline error BELOW (`role="alert"`), `8px` vertical stack gap, no floating labels.
- **Icons**: Consistent custom inline SVGs (`stroke-width="1.75"`). Zero emojis.
- **Loading state**: Real-shape artboard skeleton shimmer while webfonts initialize (no circular spinner).
- **Empty state**: Actionable composition inside the proofing mat when text input is cleared, with a one-click button to restore sample numbers.
- **Error state**: Inline messages below the upload dropzone (non-image or unreadable file) and below the number input (attempting export with empty content).

## 5. Layout
- CSS Grid (`grid-template-columns: minmax(320px, 0.94fr) minmax(0, 1.36fr)` on desktop `>= 860px`), contained within `max-width: 1280px`.
- Asymmetric left-aligned masthead on desktop; slim single-row header on iPhone (`<= 860px`).
- **iPhone-first Mobile Workbench (`<= 860px`)**:
  - Sticky live proofing artboard pinned at the top (`max-height: 27dvh`) so edits reflect instantaneously above the thumb without scrolling.
  - iOS-style 3-tab segmented control (`Số & Nền`, `Khung ảnh`, `Màu & Chữ`) keeps all tools one tap away with zero vertical clutter.
  - Fixed translucent bottom export dock respecting `env(safe-area-inset-bottom)` with native iOS Share Sheet (`navigator.share` for Save to Photos / Zalo / Facebook), JPG, and PNG export.
  - Fullscreen lightbox preview enabling iOS long-press "Save to Photos" and inspection at full clarity.
  - All editable inputs enforce `font-size: 16px` (`1rem`) to prevent iOS Safari auto-zoom, with `viewport-fit=cover` and `touch-action: manipulation`.
- Full viewport height via `min-height: 100dvh` (never `100vh`).
- Zero horizontal overflow down to `320px`.
- Zooming enabled (`viewport` meta without `user-scalable=no`).

## 6. Motion
- Tier: **CSS-only** (zero animation JS libraries).
- Strictly `transform` and `opacity` only (`180ms cubic-bezier(0.22, 1, 0.36, 1)`).
- Subtle staggered section entrance wrapped inside `@media (prefers-reduced-motion: no-preference)`; content remains fully visible by default.

## 7. Anti-patterns (BANNED)
- No emojis (`📁`, `⬇️`, etc.) anywhere in UI chrome.
- No `Inter`, no generic serif, no pure `#000000`.
- No purple/neon gradients, no glassmorphism blur gimmicks, no outer button glows.
- No centered hero, no three identical cards in a row.
- No `user-scalable=no`, no `100vh`, no horizontal overflow on mobile.
- No AI copy cliches ("Elevate", "Seamless", "Next-Gen", "Nâng tầm trải nghiệm").
