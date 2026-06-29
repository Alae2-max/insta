---
name: Futuristic Elegance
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
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#ffafd3'
  on-tertiary: '#620040'
  tertiary-container: '#e364a7'
  on-tertiary-container: '#560038'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#ffd8e7'
  tertiary-fixed-dim: '#ffafd3'
  on-tertiary-fixed: '#3d0026'
  on-tertiary-fixed-variant: '#85145a'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.04em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.02em
  title-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: '0'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: '0'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  radius-interface: 24px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system embodies "Futuristic Elegance," a high-end aesthetic tailored for a premium social media experience. It targets an intellectually curious, tech-savvy demographic that values speed, exclusivity, and intelligent curation. 

The visual narrative merges the structural logic of **Material Design 3** with the ethereal qualities of **Glassmorphism**. The interface should feel like a sophisticated digital lens—transparent, layered, and responsive to light. The emotional response is one of calm authority and "quiet luxury" in a digital space, punctuated by high-energy "Neon Aurora" accents that signal AI-driven interactions and active states.

## Colors
The palette is anchored in a "Deep Obsidian" environment. Dark mode is the primary expression, using rich charcoals and blacks to provide infinite depth. Light mode uses "Pristine White" with soft grey elevations to maintain the same premium feel.

- **Primary Accent:** The "Neon Aurora" gradient (Electric Violet to Cyan) is reserved for high-priority actions, AI indicators, and active states.
- **Neutral Scales:** Use Zinc and Slate scales for secondary text and borders to maintain a monochromatic foundation.
- **Functional Colors:** Success, Warning, and Error states should be desaturated to fit the premium aesthetic, appearing as subtle glows rather than solid blocks of color.

## Typography
The system utilizes **Plus Jakarta Sans** for its sophisticated, contemporary geometry. To achieve the "premium" feel, the system employs **tight tracking** (negative letter spacing) on all display and headline roles to create a high-impact, editorial look.

Body text maintains generous line heights (1.5x minimum) to ensure readability against dark backgrounds. Use "Medium" weights for labels to ensure they remain legible when rendered over semi-transparent glass surfaces.

## Layout & Spacing
The layout follows a **fluid grid** logic with significant negative space to emphasize content hierarchy. 

- **Desktop:** 12-column grid with 24px gutters. Content is centered with wide 64px side margins to evoke a gallery-like feel.
- **Mobile:** 4-column grid with 20px margins. 
- **The "Floating" Principle:** Large containers and navigation bars should not touch the edges of the viewport; they should appear as "islands" floating over the background layer, separated by consistent 16px or 24px gaps.

## Elevation & Depth
Depth is created through **Glassmorphism** and **Material Tiering**. Surfaces are not defined by solid color but by their "optical density."

1.  **Background:** The base layer is a deep `#0F172A` (or `#000000`).
2.  **Mantle (Surface Low):** 3% white opacity with a 20px backdrop blur.
3.  **Floating (Surface High):** 8% white opacity with a 40px backdrop blur and a 1px "inner glow" border (`rgba(255,255,255,0.1)`).
4.  **Shadows:** Avoid traditional black shadows. Use "Ambient Glows"—very soft, low-opacity shadows that take on the tint of the Primary Accent (Violet/Cyan) to simulate light emitting from the element.

## Shapes
The shape language is defined by **hyper-roundedness**. A base radius of 24px (Pill-shaped) is used for all main containers, cards, and buttons to create a soft, inviting, and futuristic silhouette. 

Smaller elements like chips and input fields should utilize full "pill" rounding (border-radius: 9999px). High-contrast photography containers should maintain the 24px radius to ensure visual harmony with the UI frame.

## Components
- **Buttons:** Primary buttons use the "Neon Aurora" gradient with a subtle white inner-border. Hover states should trigger a "bloom" effect (soft outer glow).
- **Floating Navigation:** The main navigation is a pill-shaped dock at the bottom of the screen, utilizing max glassmorphism (heavy blur) and integrated haptic-like animations.
- **AI Aura Indicators:** AI-powered features (summaries, smart replies) are wrapped in a 1px gradient border that subtly "pulses" or rotates.
- **Input Fields:** Minimalist design with only a bottom border or a very faint glass background. On focus, the border transforms into the "Neon Aurora" gradient.
- **Cards:** Content cards use the "Floating" surface tier. Images within cards should have a high-contrast treatment to pop against the dark UI.
- **Chips:** Small, semi-transparent capsules used for tagging and filtering, utilizing `label-md` typography.