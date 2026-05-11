---
name: Financial Management System
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#44474d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#75777e'
  outline-variant: '#c5c6ce'
  surface-tint: '#4e5f7c'
  primary: '#00030a'
  on-primary: '#ffffff'
  primary-container: '#0a1d37'
  on-primary-container: '#7586a5'
  inverse-primary: '#b6c7e9'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#010203'
  on-tertiary: '#ffffff'
  tertiary-container: '#1a1d1f'
  on-tertiary-container: '#828587'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b6c7e9'
  on-primary-fixed: '#081c36'
  on-primary-fixed-variant: '#364763'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.25'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.4'
  label-bold:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 48px
  margin-mobile: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is engineered to project institutional stability while maintaining the agility of a modern fintech platform. The brand personality is "The Expert Partner"—authoritative yet accessible, focusing on the clarity of complex mortgage data.

The aesthetic follows a **Corporate / Modern** direction with a focus on high-density information management. It utilizes clean lines, generous whitespace to reduce cognitive load, and high-quality architectural photography to ground the digital experience in the physical reality of homeownership. The visual language prioritizes "Reliability at Speed," using subtle motion and crisp transitions to indicate a high-performance backend.

## Colors

The palette is anchored by **Deep Navy (#0A1D37)**, used for primary navigation, headings, and key structural elements to establish immediate trust. **Emerald Green (#10B981)** serves as the "Success" and "Action" signal, applied to primary call-to-actions, progress indicators, and positive financial trends.

The background strategy relies on **Pure White (#FFFFFF)** for main content areas to maximize legibility, with **Slate-tinted Neutrals** used for subtle containment and secondary text. High-contrast ratios are strictly maintained to ensure the interface meets AA accessibility standards for financial documentation.

## Typography

This design system utilizes a dual-font strategy. **Montserrat** is used for headlines to provide a bold, geometric, and confident presence that feels modern and established. **Inter** is employed for all body copy, data tables, and interface labels due to its exceptional legibility and neutral, systematic character.

Numerical data, such as interest rates and loan balances, should be set in Inter with tabular lining figures enabled to ensure vertical alignment in tables. Letter spacing is slightly tightened for large headers and loosened for small uppercase labels to optimize scanability.

## Layout & Spacing

The design system uses a **12-column fixed grid** for desktop, centering the content with a maximum width of 1280px to prevent excessive line lengths on ultra-wide monitors. On mobile, the system transitions to a **4-column fluid grid**.

Spacing follows a strict 4px / 8px baseline rhythm. Information-dense areas (like mortgage amortization tables) utilize the "stack-sm" (8px) spacing, while marketing and high-level dashboard views utilize "stack-lg" (32px) to provide a premium, airy feel. Content should be grouped logically into "cards" that align with the grid gutters.

## Elevation & Depth

To maintain a professional and trustworthy feel, this design system avoids heavy shadows in favor of **Tonal Layers** and **Low-Contrast Outlines**. Depth is created through subtle background shifts:
- **Level 0 (Background):** Pure White (#FFFFFF) or light Slate (#F8FAFC).
- **Level 1 (Cards/Containers):** White background with a 1px border in Slate-200 (#E2E8F0).
- **Level 2 (Hover/Active):** A very soft, diffused shadow (0px 4px 12px rgba(10, 29, 55, 0.05)) is applied only to interactive cards or modal dialogs.

The "Deep Navy" is used for high-elevation elements like global navigation bars to anchor the user's eye, while the "Emerald Green" is reserved for the highest-priority action buttons.

## Shapes

The shape language uses **Soft (0.25rem)** roundedness to balance friendliness with professional precision. Sharp corners feel too aggressive for a consumer-facing product, while pill-shaped elements feel too casual for serious financial management.

- **Standard Buttons & Inputs:** 4px (0.25rem) radius.
- **Content Cards:** 8px (0.5rem) radius for a slightly softer container feel.
- **Avatars & Status Icons:** Circular/Pill-shaped to differentiate from structural UI components.

## Components

### Buttons
- **Primary:** Solid Emerald Green with White text. Used for "Apply Now," "Submit," or "Pay."
- **Secondary:** Transparent with Deep Navy border and text. Used for "View Details" or "Back."
- **Tertiary/Ghost:** No border, Navy text. Used for low-priority actions like "Cancel."

### Input Fields
Inputs must feature a 1px border in Slate-300, transitioning to Deep Navy on focus. Validation states must use vibrant Error Red or Success Green icons within the field to provide immediate feedback.

### Cards
Cards are the primary organizational unit. They should feature a subtle 1px border. For "Mortgage Summary" cards, a top-accent border of 4px in Emerald Green can be used to signify an active or healthy account status.

### Status Indicators
Small, high-contrast chips using the Emerald Green (Success), Red (Alert), or Amber (Pending) palette to communicate loan application status at a glance.

### Data Visualization
Charts should use Deep Navy for the primary data series and Emerald Green for the target/goal series. Use clean, sans-serif labels and avoid unnecessary decorative grid lines.