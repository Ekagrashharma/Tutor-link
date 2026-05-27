---
name: TutorLink Premium
colors:
  surface: '#faf8ff'
  surface-dim: '#d2d9f4'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f3ff'
  surface-container: '#eaedff'
  surface-container-high: '#e1e7ff'
  surface-container-highest: '#dae2fc'
  on-surface: '#131b2e'
  on-surface-variant: '#434654'
  inverse-surface: '#283044'
  inverse-on-surface: '#eef0ff'
  outline: '#737685'
  outline-variant: '#c3c6d6'
  surface-tint: '#1b55d0'
  primary: '#003594'
  on-primary: '#ffffff'
  primary-container: '#004ac6'
  on-primary-container: '#b8c8ff'
  inverse-primary: '#b4c5ff'
  secondary: '#712ae2'
  on-secondary: '#ffffff'
  secondary-container: '#8b4bfc'
  on-secondary-container: '#fffbff'
  tertiary: '#00481c'
  on-tertiary: '#ffffff'
  tertiary-container: '#00622a'
  on-tertiary-container: '#40e575'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#66ff8e'
  tertiary-fixed-dim: '#3de273'
  on-tertiary-fixed: '#002109'
  on-tertiary-fixed-variant: '#005322'
  background: '#faf8ff'
  on-background: '#131b2e'
  surface-variant: '#dae2fc'
  glass-fill: rgba(255, 255, 255, 0.7)
  border-glass: rgba(255, 255, 255, 0.4)
  step-line: '#c3c6d7'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  section-gap: 120px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 20px
  container-max: 1280px
---

## Brand & Style

TutorLink embodies a "Premium Academic" personality—balancing the trustworthiness of an established educational institution with the modern accessibility of a tech startup. The target audience includes discerning parents seeking security and ambitious students looking for clarity.

The visual style is a sophisticated blend of **Corporate Modern** and **Glassmorphism**. It utilizes high-clarity typography, generous whitespace, and translucent surfaces to create an atmosphere of transparency and elite quality. The emotional response should be one of "effortless excellence" and "guaranteed safety."

## Colors

The palette is anchored by a deep **Royal Blue** (Primary) representing authority and a **Vibrant Violet** (Secondary) representing creativity and growth. These are frequently blended in a 135-degree linear gradient to signify the transition from "requirement" to "result."

- **Primary:** Used for brand identity, key icons, and structural emphasis.
- **Secondary:** Used for accentuation and secondary action paths.
- **Gradients:** Reserved for high-impact calls to action and progress indicators.
- **Neutral:** A very dark navy is used for text to maintain higher contrast and readability than pure black.
- **Tertiary:** A specific WhatsApp Green is utilized for urgent support channels.

## Typography

The system uses a dual-font approach. **Plus Jakarta Sans** is the "Display" face, chosen for its friendly yet professional geometry, used for all headlines to establish brand character. **Inter** serves as the functional "Workhorse" for body copy and UI labels, ensuring maximum legibility at smaller scales.

Headlines should utilize tighter letter spacing and bold weights to feel impactful. Body text uses slightly increased line heights to promote readability in informational sections.

## Layout & Spacing

The layout follows a **Fixed Grid** model for desktop, centered within a 1280px container. 

- **Vertical Rhythm:** Large sections are separated by a substantial 120px gap to ensure the "Premium" feel through intentional whitespace. 
- **Internal Spacing:** Components use an 8px base unit. 
- **Responsive Behavior:** On mobile, side margins shrink to 20px, and multi-column grids (like the 3-step process or category icons) reflow into single columns or scrollable rows to maintain touch targets and legibility.

## Elevation & Depth

Hierarchy is established through **Glassmorphism** and **Ambient Shadows**. 

1.  **Level 0 (Background):** Solid `#faf8ff` surface.
2.  **Level 1 (Cards/Containers):** Glassmorphic surfaces using `rgba(255, 255, 255, 0.7)` with a 20px backdrop blur. These feature a subtle "Premium Shadow" (`0 20px 50px rgba(15, 23, 42, 0.05)`).
3.  **Level 2 (Interactive Elements):** Buttons and floating action elements use stronger shadows and occasional color-tinted glows (e.g., `shadow-primary-container/40`) to suggest interactability.
4.  **Floating Navigation:** The header stays fixed with a high-transparency blur to maintain context of the content beneath while providing a clear interactive layer.

## Shapes

The shape language is **Pill-shaped and Ultra-Rounded**. This softness offsets the corporate blue colors, making the platform feel approachable for families.

-   **Primary Buttons:** Always use `rounded-full`.
-   **Content Cards:** Use `rounded-lg` (2rem) to feel substantial but modern.
-   **Icon Containers:** Use `rounded-2xl` (approx 1rem) or `rounded-full`.
-   **Media:** Images should feature 1rem corner radii to align with the soft aesthetic.

## Components

-   **Buttons:**
    -   *Primary:* Gradient background (`#004ac6` to `#712ae2`), white text, pill-shaped.
    -   *Secondary:* 2px border using `outline-variant`, neutral text, transforms on hover to primary border color.
-   **Glass Cards:** Semi-transparent white background, 20px blur, 1px white/40 border, used for testimonials and feature grids.
-   **Subject Chips:** Vertical orientation with a large icon over a label, contained in a glass box that fills with a light primary tint on hover.
-   **Process Indicators:** Large circular icons with vertical "step lines" (`#c3c6d7`) connecting them on desktop to guide the user's eye through the workflow.
-   **Inputs:** Should follow the rounded language; 1rem border radius with subtle internal padding.
-   **Floating Action Button (FAB):** Circular, high-contrast (WhatsApp Green), positioned at the bottom right for instant support.