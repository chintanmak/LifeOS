---
name: LifeOS Precision
colors:
  surface: '#f8f9fb'
  surface-dim: '#d9dadc'
  surface-bright: '#f8f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#edeef0'
  surface-container-high: '#e7e8ea'
  surface-container-highest: '#e1e2e4'
  on-surface: '#191c1e'
  on-surface-variant: '#464555'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f3'
  outline: '#777587'
  outline-variant: '#c7c4d8'
  surface-tint: '#4c42e9'
  primary: '#493ee5'
  on-primary: '#ffffff'
  primary-container: '#635bff'
  on-primary-container: '#fefaff'
  inverse-primary: '#c3c0ff'
  secondary: '#5e5e62'
  on-secondary: '#ffffff'
  secondary-container: '#e3e2e6'
  on-secondary-container: '#646468'
  tertiary: '#006942'
  on-tertiary: '#ffffff'
  tertiary-container: '#008554'
  on-tertiary-container: '#f2fff3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2dfff'
  primary-fixed-dim: '#c3c0ff'
  on-primary-fixed: '#0f0069'
  on-primary-fixed-variant: '#321ed2'
  secondary-fixed: '#e3e2e6'
  secondary-fixed-dim: '#c7c6ca'
  on-secondary-fixed: '#1a1b1e'
  on-secondary-fixed-variant: '#46474a'
  tertiary-fixed: '#80fab9'
  tertiary-fixed-dim: '#62dd9e'
  on-tertiary-fixed: '#002111'
  on-tertiary-fixed-variant: '#005232'
  background: '#f8f9fb'
  on-background: '#191c1e'
  surface-variant: '#e1e2e4'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.01em
  title-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 22px
    letterSpacing: -0.005em
  title-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '500'
    lineHeight: 20px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 0.75rem
  margin: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 0.75rem
  space-lg: 1rem
  space-xl: 1.5rem
---

## Brand & Style

This design system embodies a calm, high-craft personal productivity experience. Designed for individuals managing tasks, habits, finances, and daily focus on mobile, it prioritizes clarity, speed, and low cognitive load. The interface evokes a sense of quiet control—crisp, responsive, and intentional.

The visual language blends **Minimalism** with **Corporate / Modern** precision:
- **High-craft surfaces:** Soft neutral canvases paired with pure white elevated cards and hairline borders.
- **Restrained color:** A neutral foundation punctuated by a single electric-indigo accent and semantic status tones.
- **Tactile clarity:** Subtle, diffused shadows and generous touch targets that feel native, immediate, and effortless.

## Colors

The palette is built on a light, airy neutral foundation (`#F7F8FA`) that reduces eye strain and lets content breathe. Crisp white (`#FFFFFF`) serves as the primary card and sheet surface, creating immediate figure-ground separation.

- **Primary (`#635BFF`):** Reserved for primary actions, active navigation states, focus rings, and key interactive highlights.
- **Secondary / Ink (`#202124`):** High-contrast primary text and iconography, paired with `#777777` for secondary metadata and muted labels.
- **Semantic Accents:** Success (`#16A36A`), Warning (`#E5A33B`), and Danger (`#E05252`) are used strictly for status indicators, financial deltas, habit streaks, and destructive actions.
- **Borders & Dividers:** Hairline 1px borders (`#E5E7EB`) define structure without visual heaviness.

## Typography

**Inter** is used across all typographic roles for its clean geometry, high legibility at small mobile sizes, and native-feeling neutrality. Tight negative letter spacing on headlines creates a crisp, editorial hierarchy, while generous line heights on body copy ensure comfortable reading.

- **Tabular Numerals:** All financial figures, timers, metrics, and progress percentages must use `font-variant-numeric: tabular-nums` so columns align cleanly and numbers never jitter during live updates.
- **Mobile Hierarchy:** Headline sizes are calibrated for mobile viewports (capping at 28px) to prevent awkward wrapping while maintaining clear visual anchors.

## Layout & Spacing

The design system uses a **Fluid grid** tailored for mobile-first productivity, maximizing usable screen real estate while maintaining disciplined breathing room.

- **Mobile (Default):** A 4-column fluid grid with `16px` (`1rem`) outer margins and `12px` (`0.75rem`) gutters. Cards and list containers span full width (4 columns) or pair side-by-side (2 columns each) for compact metric tiles.
- **Tablet & Desktop:** Expands to an 8-column or 12-column fluid grid with `24px` margins, capping primary content containers at a comfortable reading width (`640px–720px`) centered on the `#F7F8FA` canvas.
- **Rhythm:** Component internal padding uses `space-lg` (`16px`) for cards and `space-md` (`12px`) for compact list rows, ensuring all interactive targets meet or exceed a `44px` minimum touch height.

## Elevation & Depth

Depth is achieved through a combination of **low-contrast outlines** and **ambient shadows**, avoiding heavy drop shadows or stark borders.

- **Base Canvas (`#F7F8FA`):** The lowest visual plane.
- **Elevated Cards (`#FFFFFF`):** Separated from the canvas by a crisp `1px solid #E5E7EB` hairline border and a subtle, diffused shadow (`0 1px 3px rgba(32, 33, 36, 0.04), 0 4px 12px rgba(32, 33, 36, 0.03)`).
- **Floating Surfaces (Modals, Bottom Sheets, Command Palette):** Use a slightly stronger ambient shadow (`0 12px 32px rgba(32, 33, 36, 0.12)`) paired with a `1px solid #E5E7EB` border to clearly anchor above dimmed backdrops.

## Shapes

The design system uses a **Rounded** shape language (`0.5rem` / `8px` base, `1rem` / `16px` for `rounded-lg`) that feels approachable, modern, and native to iOS and modern web apps.

- **Cards & Containers:** `12px` to `16px` (`0.75rem`–`1rem`) corner radius.
- **Buttons & Inputs:** `10px` to `12px` corner radius for a tactile, unified feel.
- **Chips, Badges & Avatars:** Pill-shaped (`9999px`) to visually distinguish metadata tags from structural containers.

## Components

All components are designed for one-handed mobile ergonomics, with a minimum `44px` touch target height and immediate visual feedback on press.

- **Buttons:**
  - *Primary:* Solid `#635BFF` fill, `#FFFFFF` text (`label-lg`), `12px` radius, subtle scale-down (`0.98`) on active press.
  - *Secondary:* `#FFFFFF` fill, `1px solid #E5E7EB` border, `#202124` text.
  - *Ghost:* Transparent background, `#777777` or `#635BFF` text, subtle `#F7F8FA` fill on press.
- **Cards:** `#FFFFFF` surface, `1px solid #E5E7EB` border, `16px` radius, `16px` (`space-lg`) internal padding, and ambient shadow.
- **Lists:** Grouped inside white cards with `1px solid #E5E7EB` inset dividers. Each row has a minimum height of `48px`, `12px`–`16px` horizontal padding, and clear left-to-right hierarchy (icon, primary label, trailing tabular metric or chevron).
- **Chips & Tags:** Pill-shaped (`9999px`), `28px` height, `label-md` typography. Use tinted backgrounds (e.g., 10% opacity of semantic colors) with matching full-opacity text.
- **Checkboxes & Radio Buttons:** `20px` visual control inside a `44px` hit area. Unchecked state uses a `1.5px` `#E5E7EB` border; checked state fills with `#635BFF` (or `#16A36A` for completed habits/tasks) with a crisp white checkmark.
- **Input Fields:** `44px` height, `#FFFFFF` background, `1px solid #E5E7EB` border, `12px` radius. Focus state transitions border to `#635BFF` with a soft `3px` `#635BFF` ring at `15%` opacity.
- **Command / Quick-Add Bar:** A persistent or gesture-triggered floating input bar inspired by Raycast and Linear, featuring a `16px` radius, elevated shadow, and keyboard-aware bottom docking.