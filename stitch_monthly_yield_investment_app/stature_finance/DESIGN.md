---
name: Stature Finance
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
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#191c1e'
  on-tertiary-container: '#818486'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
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
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  data-display:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 32px
    letterSpacing: -0.03em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-margin: 1rem
  gutter: 1rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
  safe-area-bottom: 2rem
---

## Brand & Style

The design system is anchored in a philosophy of **Transparent Authority**. It balances the rigid security expected of a financial institution with the fluid, growth-oriented energy of a modern investment platform. The aesthetic is **Corporate Modern**, leaning into high-clarity layouts, generous whitespace, and a precision-engineered feel.

The target audience consists of both novice and seasoned investors who value data density without clutter. The UI evokes a sense of "quiet confidence"—it is stable, reliable, and removes all unnecessary friction to allow financial performance to take center stage.

## Colors

The palette is strategically limited to reinforce focus and trust. 

*   **Primary (Deep Navy):** Used for core navigation, typography, and foundational elements to represent stability and institutional depth.
*   **Secondary (Emerald Green):** Reserved exclusively for growth indicators, success states, and primary call-to-actions, symbolizing financial vitality.
*   **Backgrounds:** A crisp white (#FFFFFF) is the primary surface, paired with a subtle Cool Gray tertiary (#F8FAFC) for container grouping and secondary sections.
*   **Accents:** Mid-tone grays are utilized for metadata and borders, ensuring that financial figures remain the highest point of visual hierarchy.

## Typography

The typography system relies entirely on **Inter** to leverage its exceptional legibility and systematic feel. 

For financial data, a specific `data-display` style is used with tighter letter spacing and medium weight to ensure large numbers feel compact and professional. Headlines utilize a bold weight with negative letter-spacing to command attention on dashboards. Body text remains neutral and rhythmic, prioritizing long-form readability for market news and disclosures. All labels use a semi-bold weight and slight tracking to differentiate them from interactive elements.

## Layout & Spacing

This design system employs a **Fluid-Inset Model**. Since the primary application is mobile, content is organized within a 4-column grid with a 16px (1rem) standard margin. 

The vertical rhythm is governed by an 8px base unit. 
- **Grouping:** Use `stack-sm` (8px) for related items like labels and inputs.
- **Sectioning:** Use `stack-md` (16px) for distinct content blocks.
- **Major Breaks:** Use `stack-lg` (32px) to separate high-level dashboard modules.

Data-heavy tables and lists should utilize full-bleed layouts with horizontal padding to maximize horizontal real estate for numbers and sparklines.

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layering**. 

1.  **Level 0 (Base):** The primary white background.
2.  **Level 1 (Cards):** Soft, white surfaces with a subtle 1px border (#E2E8F0) and an ultra-diffused shadow (Y: 4, Blur: 12, Opacity: 4%, Tint: Primary).
3.  **Level 2 (Active/Floating):** Used for bottom sheets and modals. These utilize a more pronounced shadow (Y: 10, Blur: 20, Opacity: 8%) to signify temporary presence.

Avoid using shadows on buttons; instead, use flat color fills to maintain a clean, institutional look.

## Shapes

The design system uses a **Rounded** shape language to soften the serious nature of financial data. 

*   **Standard (8px):** Applied to primary buttons, input fields, and small cards.
*   **Large (16px):** Applied to major dashboard containers and promotional banners.
*   **Extra Large (24px):** Applied to the top corners of persistent bottom sheets.

Interactive components like chips and tags use a fully rounded "pill" shape to distinguish them from structural elements.

## Components

### Buttons
*   **Primary:** Solid Emerald Green with White text. High-contrast, 52px height for mobile accessibility.
*   **Secondary:** Solid Navy with White text. Used for less critical actions or settings.
*   **Ghost:** Transparent with a Navy 1px border. Used for secondary navigation or "Cancel" actions.

### Data Visualization
*   **Sparklines:** 2px stroke width using Emerald Green for positive trends and a muted Coral for negative trends.
*   **Progress Bars:** Thin, 4px height, using the Emerald Green fill against a Tertiary background track.

### Cards & Lists
*   **Investment Cards:** 16px internal padding. Title in `headline-md`, value in `data-display`, and change-percentage in `label-md` colored by status.
*   **Transaction Lists:** 64px row height. Left-aligned icon with 8px rounding, centered label/sub-label, and right-aligned numeric data.

### Input Fields
*   **Default:** White fill with a 1px #E2E8F0 border. 
*   **Focused:** Border color shifts to Primary Navy with a 1px inner glow. Labels are persistently visible above the field in `label-md`.

### Status Chips
*   Compact, pill-shaped markers with low-opacity background tints (e.g., 10% opacity Emerald for "Bought", 10% Primary for "Pending").