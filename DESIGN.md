
---
name: Neon Precision
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bccbb4'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#869580'
  outline-variant: '#3d4a39'
  surface-tint: '#4ce346'
  primary: '#55ea4d'
  on-primary: '#003a03'
  primary-container: '#32cd32'
  on-primary-container: '#005105'
  inverse-primary: '#006e0a'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#53e889'
  on-tertiary: '#003919'
  tertiary-container: '#2ccb70'
  on-tertiary-container: '#005026'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#75ff68'
  primary-fixed-dim: '#4ce346'
  on-primary-fixed: '#002201'
  on-primary-fixed-variant: '#005306'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#6bfe9c'
  tertiary-fixed-dim: '#4ae183'
  on-tertiary-fixed: '#00210c'
  on-tertiary-fixed-variant: '#005228'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  title-md:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system is built for high-performance environments—fintech, developer tools, and advanced SaaS. It utilizes a **Modern Corporate** aesthetic with a heavy leaning toward **High-Contrast Digitalism**. 

The brand personality is precise, energetic, and authoritative. By pairing a deep, obsidian background with a piercing lime green accent, the UI creates an immediate focal point on action-oriented elements. The emotional response is one of clarity and technical sophistication, ensuring that users feel they are interacting with a tool designed for speed and accuracy.

## Colors

The palette is optimized for extreme legibility in low-light environments. 

- **Primary (#32CD32):** Used exclusively for primary calls to action, active states, and critical progress indicators. It is the "source of light" in the interface.
- **Backgrounds:** A tiered system of charcoal. The base layer is a true obsidian (#0A0A0A), while containers and cards use a slightly elevated charcoal (#161616) to provide depth.
- **Support Colors:** Success states utilize the primary lime, while errors should use a high-chroma red (#FF4B4B) to maintain the high-contrast ratio against the dark backgrounds.
- **Interaction:** Hover states on primary elements should involve a slight brightness increase or a subtle outer glow to simulate a neon effect.

## Typography

This design system utilizes **Hanken Grotesk** across all levels to maintain a sharp, contemporary, and engineered feel. 

- **Hierarchy:** Strong weight differentiation is used to compensate for the dark background, which can sometimes make thin text appear visually "eaten" by the dark pixels.
- **Captions & Labels:** Small labels utilize a slight letter-spacing increase and semi-bold weights to ensure maximum readability.
- **Contrast:** Primary headlines are pure white (#FFFFFF), while secondary body text is pulled back to a soft grey (#A0A0A0) to establish a clear visual hierarchy and reduce eye strain.

## Layout & Spacing

The layout follows a strict **8px grid system**, ensuring mathematical harmony across all components.

- **Grid Model:** A 12-column fluid grid for desktop with 24px gutters. For mobile, a 4-column grid with 16px margins.
- **Rhythm:** Vertical rhythm is maintained by using the `md` (24px) spacing unit for most component groupings. 
- **Containers:** Content is housed in "Surface" containers that use padding to create internal breathing room, preventing the high-contrast lime elements from feeling cluttered.

## Elevation & Depth

In this dark mode system, depth is conveyed through **Tonal Layering** and **Subtle Outlines** rather than traditional heavy shadows.

- **Elevation Levels:** 
  - **Level 0 (Background):** #0A0A0A - The base canvas.
  - **Level 1 (Card/Container):** #161616 - Used for main content sections.
  - **Level 2 (Popovers/Modals):** #222222 - Used for elements that sit on top of the UI.
- **Ghost Borders:** To define boundaries without adding bulk, use 1px solid borders in a low-opacity white (e.g., `rgba(255, 255, 255, 0.08)`).
- **Primary Glow:** Highly interactive elements (like active primary buttons) can utilize a very soft, lime-tinted outer glow (`0px 4px 20px rgba(50, 205, 50, 0.15)`) to suggest a light-emitting property.

## Shapes

The "Round Eight" philosophy is applied here, utilizing a consistent **0.5rem (8px)** base radius.

- **Base Radius:** 0.5rem for standard buttons, inputs, and small cards.
- **Large Radius:** 1rem for main content containers and large modal windows.
- **Consistency:** Avoid pill-shaped buttons; the 8px radius provides a sophisticated, professional look that balances the energetic lime green with structural stability.

## Components

- **Buttons:** Primary buttons feature a solid lime green (#32CD32) background with black text (#0A0A0A) for maximum contrast. Secondary buttons use a transparent background with a 1px lime outline.
- **Input Fields:** Use the #161616 surface color with a 1px border. On focus, the border transitions to lime green.
- **Chips:** Small, high-contrast badges. Active chips use the primary lime color; inactive chips use a dark grey surface with white text.
- **Cards:** Cards should have no shadow but a subtle #222222 border or a slight tonal shift from the background.
- **Progress Indicators:** Linear bars use a dark track with a lime green fill.
- **Selection Controls:** Checkboxes and Radio buttons use lime green for the 'selected' state, ensuring the action is unmistakable against the dark canvas.
