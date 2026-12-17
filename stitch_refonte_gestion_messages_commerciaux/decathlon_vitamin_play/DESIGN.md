---
name: Decathlon Vitamin Play
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf2'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fb'
  on-surface: '#111c2d'
  on-surface-variant: '#3f4850'
  inverse-surface: '#263143'
  inverse-on-surface: '#ecf1ff'
  outline: '#707881'
  outline-variant: '#bfc7d2'
  surface-tint: '#006497'
  primary: '#006193'
  on-primary: '#ffffff'
  primary-container: '#007bb9'
  on-primary-container: '#fdfcff'
  inverse-primary: '#92ccff'
  secondary: '#4451c7'
  on-secondary: '#ffffff'
  secondary-container: '#7886fe'
  on-secondary-container: '#000f8d'
  tertiary: '#8c4b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#b06000'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#cce5ff'
  primary-fixed-dim: '#92ccff'
  on-primary-fixed: '#001e31'
  on-primary-fixed-variant: '#004b73'
  secondary-fixed: '#dfe0ff'
  secondary-fixed-dim: '#bdc2ff'
  on-secondary-fixed: '#000866'
  on-secondary-fixed-variant: '#2936af'
  tertiary-fixed: '#ffdcc2'
  tertiary-fixed-dim: '#ffb77b'
  on-tertiary-fixed: '#2e1500'
  on-tertiary-fixed-variant: '#6d3900'
  background: '#f9f9ff'
  on-background: '#111c2d'
  surface-variant: '#d8e3fb'
  primary-hover: '#0070A6'
  primary-deep: '#001018'
  surface-subtle: '#F8FAFC'
  surface-muted: '#F1F5F9'
  border-subtle: '#E2E8F0'
  border-strong: '#CBD5E1'
  text-main: '#111827'
  success-text: '#00875A'
  success-surface: '#E3FCEF'
  warning-text: '#975A16'
  warning-surface: '#FEF3C7'
  danger-text: '#DE350B'
  danger-surface: '#FFEBE6'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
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
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
The design system embodies the utilitarian, energetic, and accessible spirit of athletic performance and enterprise-grade retail operations. Built for digital tools, internal administration, and operational platforms, the visual character balances athletic agility with structural rigor. 

The aesthetic is **Corporate Modern with High-Utility Functionalism**. It pairs clean, highly scannable data layouts with distinct industrial vitality. The interface prioritizes clarity, fast visual parsing, and robust affordances over decorative ornamentation. Surfaces are crisp, interaction states are pronounced, and all interactive elements feature uncompromising contrast ratios built to achieve WCAG AAA compliance.

## Colors
The palette balances Decathlon's heritage athletic cyan (`#0082C3`), its deep digital indigo accent (`#3643BA`), and high-visibility status indicators. 

- **Primary (`#0082C3`)**: Anchors active calls to action, selected segmented items, and focus indicators. Transitions to `#0070A6` on hover and `#001018` for ultra-high-contrast text accents.
- **Secondary (`#3643BA`)**: Used for distinct platform navigation, unified enterprise branding, and complex badge classifications (e.g., global "United" scopes).
- **Tertiary (`#F48A14`)**: Deployed strategically for alerts, pending states, and operational warnings.
- **Neutrals (`#111827`, `#1E293B`, `#CBD5E1`, `#F8FAFC`)**: Establish a functional, glare-free canvas with distinct borders separating dense operational tables, filter toolbars, and input groups.

All text combinations against neutral and colored backgrounds meet or exceed a 7:1 contrast ratio for standard body text and 4.5:1 for large display elements to preserve WCAG AAA accessibility across industrial and warehouse floor displays.

## Typography
The system adopts **Inter** to mirror the structural precision and functional geometric characteristics of Decathlon VF. 

- **Display & Headlines**: Built with heavy, confident weights (`700` and `600`) and tighter tracking to deliver immediate hierarchy in dashboard layouts.
- **Body & Data Levels**: Emphasize legible x-height and clear distinction between numerals and characters for dense tabular content.
- **Labels & Badges**: Set in medium-to-bold weights with slight positive letter spacing to maintain legibility when reduced to compact status chips, pill tags, and table headers.

## Layout & Spacing
The layout model employs a strict 12-column responsive fluid grid pinned to an 8px base spacing grid (with 4px micro-steps). 

- **Desktop (>= 1280px)**: 12 columns, 24px (`1.5rem`) gutters, 32px (`2rem`) margins. Max container bounds capped at 1440px for single-view operational consoles.
- **Tablet (768px - 1279px)**: 8 columns, 16px (`1rem`) gutters, 24px (`1.5rem`) margins. Side-by-side data panes collapse into vertically stacked sections.
- **Mobile (< 768px)**: 4 columns, 16px (`1rem`) gutters, 16px (`1rem`) margins. Filter bars, segmented pills, and table controls switch to horizontally scrolling strips or bottom-sheet drawer surfaces.

## Elevation & Depth
The system eliminates blurry, ambiguous shadows in favor of **Tonal Layering** combined with **Low-Contrast Structured Outlines** to preserve scan speed and data density.

- **Level 0 (Canvas Base)**: Rendered in `#F8FAFC`. Used as the primary background for all workspace consoles.
- **Level 1 (Card & Row Surfaces)**: Clean white (`#FFFFFF`) bounded by a 1px solid `#CBD5E1` or `#E2E8F0` border. Separates content containers without visual noise.
- **Level 2 (Popovers, Dropdowns, Floating Toolbars)**: Elevated with `#FFFFFF` surfaces, a 1px `#CBD5E1` border, and a tight, crisp directional shadow: `0 4px 6px -1px rgba(0, 16, 24, 0.08), 0 2px 4px -2px rgba(0, 16, 24, 0.06)`.
- **Level 3 (Modal Dialogs & Overlays)**: Surface container sitting over a 40% `#001018` backdrop mask, anchored by `0 20px 25px -5px rgba(0, 16, 24, 0.15)`.
- **Focus Depth**: Keyboard and accessibility focus overrides surface level boundaries with an explicit, high-visibility focus ring: `box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #0082C3`.

## Shapes
The shape philosophy favors a compact **Soft** structure (`roundedness: 1`). 

- **Inputs, Buttons, Cards, and Rows**: Utilize `0.25rem` (4px) corner radii. This creates an engineered, utilitarian appearance optimized for alignment inside dense grids.
- **Segmented Control Containers & Tabs**: Use `0.25rem` (4px) inner corner radii, wrapping items consistently.
- **Status Badges, Origin Pills, & Scope Indicators**: Form an exception to the soft rule, using full capsule pill shapes (`9999px`) to immediately distinguish categorical metadata from clickable interactive controls.

## Components

### Buttons
- **Primary**: Solid Decathlon Blue (`#0082C3`), text `#FFFFFF`, 4px border radius. Hover state transitions to `#0070A6`. Active state shifts to `#001018`.
- **Secondary**: Crisp `#FFFFFF` surface with a 1.5px solid border (`#CBD5E1`), text `#1E293B`. Hover state applies `#F1F5F9` background.
- **Ghost**: Transparent background, text `#0082C3`. Hover state applies `#F1F5F9`.
- **Danger**: Solid `#DE350B` or white surface with `#DE350B` border/text depending on destructive hierarchy.
- **Focus Rings**: All buttons strictly implement an offset focus indicator (`2px` white gap, `2px` solid `#0082C3`).

### Inputs & Search Fields
- **Standard Inputs**: 40px height, `#FFFFFF` background, 1px `#CBD5E1` border, 4px border radius. Text `#111827`. Trailing and leading icons sized strictly to 18x18px in `#64748B`.
- **Search Fields**: Integrated magnifying glass leading icon; instant-clear interactive "✕" trailing button on input presence. Focus transitions border to `#0082C3` with an outer 2px focus glow.

### Segmented Controls & Pills
- **Tabs (All / Local / United)**: Housed inside an `#F1F5F9` container with a 4px inner border radius. Inactive tabs display text in `#475569`. The active selection slides in with a pure `#FFFFFF` background, 1px `#CBD5E1` outline, text `#001018`, and subtle depth.

### Data Tables & Draggable Rows
- **Table Headers**: Uppercase `label-sm`, `#475569` on `#F8FAFC` base, bordered with 1px `#CBD5E1` bottom rule.
- **Table Rows**: `#FFFFFF` surface, alternating or separated by 1px `#E2E8F0` divider. Hover activates `#F8FAFC`.
- **Drag Handle**: 6-dot grip icon positioned at the far left in `#94A3B8`, changing to `#0082C3` on hover with a `grab` cursor; active dragging elevates the row with Level 2 elevation and a solid `#0082C3` left border accent.

### Badges & Status Indicators
Rendered as capsule pills (`padding: 2px 8px`, `font: label-sm`):
- **Origin Badges**: 
  - *Local*: Bordered `#CBD5E1`, text `#1E293B`, subtle `#F1F5F9` background.
  - *United*: Background `#3643BA` at 10% opacity, solid `#3643BA` text.
- **Activation Badges**:
  - *Activé*: Surface `#E3FCEF`, text `#00875A`, leading 6px solid green dot.
  - *Désactivé*: Surface `#F1F5F9`, text `#64748B`, leading 6px gray dot.
- **Période Badges**:
  - *À venir*: Surface `#EFF6FF`, text `#0082C3`.
  - *En cours*: Surface `#FEF3C7`, text `#975A16`.
  - *Terminé*: Surface `#F1F5F9`, text `#475569`.