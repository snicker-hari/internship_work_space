---
name: GAS Internship Workspace
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c2c6d8'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#8c90a1'
  outline-variant: '#424656'
  surface-tint: '#b3c5ff'
  primary: '#b3c5ff'
  on-primary: '#002b75'
  primary-container: '#0066ff'
  on-primary-container: '#f8f7ff'
  inverse-primary: '#0054d6'
  secondary: '#c0c1ff'
  on-secondary: '#1000a9'
  secondary-container: '#3131c0'
  on-secondary-container: '#b0b2ff'
  tertiary: '#ffb59d'
  on-tertiary: '#5d1900'
  tertiary-container: '#cc4204'
  on-tertiary-container: '#fff6f4'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#001849'
  on-primary-fixed-variant: '#003fa4'
  secondary-fixed: '#e1e0ff'
  secondary-fixed-dim: '#c0c1ff'
  on-secondary-fixed: '#07006c'
  on-secondary-fixed-variant: '#2f2ebe'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#ffb59d'
  on-tertiary-fixed: '#390c00'
  on-tertiary-fixed-variant: '#832600'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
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
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  2xl: 64px
  gutter: 24px
  sidebar_width: 260px
---

## Brand & Style

The design system is engineered for a high-fidelity internship management platform that balances the structured reliability of enterprise tools with the fluid, modern energy of a high-growth startup. The brand personality is professional, empowering, and streamlined.

The aesthetic leans into a **Modern / Corporate** hybrid with heavy **Glassmorphism** influences. It prioritizes clarity and focus, drawing inspiration from high-productivity environments like Notion and Slack. The interface uses translucent layers, refined background blurs, and subtle gradients to create a sense of digital depth and sophistication. This approach ensures the workspace feels like a premium, high-performance environment for both interns and managers.

## Colors

The palette centers on "Electric Blue" as the primary driver for action and focus. 

- **Primary (Electric Blue):** Used for high-priority CTAs, active states, and progress indicators.
- **Secondary (Indigo):** Used for accents, specialized badges, and secondary data visualizations.
- **Neutrals:** A range of deep blacks and slate grays provide the structural foundation. In dark mode, surfaces utilize `rgba` transparency to enable glassmorphism.
- **Accents:** High-fidelity gradients are used sparingly, specifically for headers or "special" dashboard cards, blending Primary and Secondary colors.
- **Semantic:** Success (Emerald), Warning (Amber), and Error (Rose) colors are desaturated to maintain the professional tone.

## Typography

This design system utilizes **Inter** exclusively to ensure maximum legibility and a neutral, systematic feel. 

Typography is weighted heavily toward "SemiBold" and "Bold" for headings to create a clear information hierarchy against the soft glassmorphic backgrounds. Body text maintains a generous line height for readability in data-heavy environments. Labels use a slightly increased letter-spacing and uppercase styling to differentiate metadata from actionable content.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a fixed sidebar for primary navigation.

- **Grid:** A 12-column grid is used for the main content area. Gutters are fixed at 24px to ensure breathing room between glass cards.
- **Margins:** Page margins scale from 16px on mobile to 40px on large desktops.
- **Sidebar:** The sidebar is persistent on desktop (260px) and collapses into a bottom bar or hamburger menu on mobile.
- **Reflow:** On tablets, the 12-column grid collapses to 6 columns. On mobile, all cards stack vertically with 100% width.

## Elevation & Depth

Depth is conveyed through **Glassmorphism** and **Ambient Shadows**.

1.  **Base Layer:** The deepest background color.
2.  **Mid Layer (Cards/Sidebar):** Semi-transparent surfaces (`rgba(255, 255, 255, 0.05)` in dark mode) with a `backdrop-filter: blur(12px)`.
3.  **Top Layer (Modals/Popovers):** Higher opacity with a more pronounced shadow (Offset: 0, 10px, 30px, -5px `rgba(0,0,0,0.3)`).

Outlines are critical: Every elevated element must have a 1px solid "Inner Glow" border at 10% opacity to define its edges against the background blur.

## Shapes

The shape language is consistently **Rounded**. 

- **Standard Elements:** 8px (0.5rem) radius for buttons, input fields, and small UI components.
- **Containers:** 16px (1rem) radius for dashboard cards and modal containers.
- **Interactive States:** Use a subtle "squircle" feel where possible. Interactive elements should feel smooth but not overly "bubbly," maintaining a professional edge.

## Components

### Buttons & Inputs
- **Primary Button:** Solid Electric Blue with a subtle top-to-bottom gradient. On hover, the brightness increases by 10%.
- **Secondary Button:** Ghost style with a 1px border. On hover, fills with a low-opacity primary tint.
- **Input Fields:** Dark, recessed background with a 1px border. Focus state triggers a 2px Electric Blue border and a soft outer glow.

### Navigation & Cards
- **Sidebar:** Minimal icons with labels. Active state uses a vertical "pill" indicator on the left and a subtle background tint.
- **Dashboard Cards:** Must include the glassmorphism blur. Hovering on a card should trigger a 4px upward translation (Y-axis) and an increase in border opacity.
- **Status Indicators:** Small, circular dots with a "pulsing" animation for "Live" or "Active" internship statuses.

### Tables & Lists
- **Data Tables:** Borderless design using alternating row tints rather than lines. Header row is sticky with a heavier backdrop blur.
- **Micro-interactions:** All buttons and links must have a 200ms ease-in-out transition on hover. Entrance animations for dashboard widgets should use a subtle "Fade and Slide Up" effect.