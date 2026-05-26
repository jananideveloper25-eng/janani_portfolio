---
name: Kinetic Noir
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#cbc3d7'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#958ea0'
  outline-variant: '#494454'
  surface-tint: '#d0bcff'
  primary: '#d0bcff'
  on-primary: '#3c0091'
  primary-container: '#a078ff'
  on-primary-container: '#340080'
  inverse-primary: '#6d3bd7'
  secondary: '#adc6ff'
  on-secondary: '#002e6a'
  secondary-container: '#0566d9'
  on-secondary-container: '#e6ecff'
  tertiary: '#ffb0cd'
  on-tertiary: '#640039'
  tertiary-container: '#f751a1'
  on-tertiary-container: '#570032'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#d0bcff'
  on-primary-fixed: '#23005c'
  on-primary-fixed-variant: '#5516be'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#ffd9e4'
  tertiary-fixed-dim: '#ffb0cd'
  on-tertiary-fixed: '#3e0022'
  on-tertiary-fixed-variant: '#8c0053'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  display-xl:
    fontFamily: Geist
    fontSize: 72px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-xl-mobile:
    fontFamily: Geist
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  code-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  section-gap-lg: 160px
  section-gap-md: 80px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

This design system is engineered for a senior developer persona, blending high-end technical precision with an atmospheric, luxury aesthetic. It draws heavily from the "Linear" and "Stripe" schools of design—combining deep obsidian surfaces with vibrant, neon-inflected accents.

The brand personality is **authoritative, innovative, and meticulously crafted**. It aims to evoke a sense of digital craftsmanship through:
- **Glassmorphism:** Using depth and transparency to create a layered, "physical" software feel.
- **Motion-First Philosophy:** Design patterns optimized for fluid transitions and micro-interactions.
- **Atmospheric Lighting:** Using soft radial gradients (glows) to guide the eye toward key call-to-actions without cluttering the UI.

## Colors

The palette is built on a "Deep Space" foundation. 

- **Foundation:** The Primary Background (#050816) acts as the infinite void, while the Secondary Background (#0F172A) defines elevated containers and sections.
- **Accents:** 
    - **Purple (#8B5CF6):** Used for primary actions and "Expertise" markers.
    - **Blue (#3B82F6):** Used for "Stability" and "Logic" indicators.
    - **Pink (#EC4899):** Reserved for "Innovation" highlights and high-energy hover states.
- **Text:** High-contrast White for readability and muted Light Gray for secondary metadata and supporting descriptions.

## Typography

The typography system leverages **Geist** for its technical, monospaced-adjacent proportions in headlines and labels, providing a "developer-centric" soul. **Inter** is used for body copy to ensure maximum legibility at varying weights and sizes.

- **Display Text:** Should utilize negative letter-spacing and tight line heights to create a "massive" impact.
- **Labels:** Always use Geist with increased letter spacing and uppercase styling for a professional, systematic feel.
- **Paragraphs:** Stick to Inter with generous line heights (1.6) to prevent fatigue on dark backgrounds.

## Layout & Spacing

The design system utilizes a **Fluid Grid** model with a maximum width of 1280px to maintain a premium "SaaS dashboard" feel.

- **Desktop (1440px+):** 12-column grid with 24px gutters. Content is centered with significant vertical breathing room (160px gaps between sections).
- **Tablet (768px - 1024px):** 8-column grid. Margins compress to 40px. 
- **Mobile (<768px):** 4-column grid. Margins at 20px. Vertical gaps scale down to 80px.

The spacing rhythm is strictly mathematical, built on multiples of 8 to ensure a rigorous, technical alignment.

## Elevation & Depth

This design system uses **Glassmorphism** as its primary method of conveying depth. Rather than traditional heavy shadows, use:

1.  **Backdrop Blurs:** Elevated surfaces (cards, nav bars) should use a `backdrop-filter: blur(12px)` with a semi-transparent fill (`rgba(15, 23, 42, 0.7)`).
2.  **Border Glows:** Use 1px solid outlines with low opacity (`white/10%`) to define edges against the dark background.
3.  **Radial Glows:** Implement large, soft radial gradients (e.g., 400px wide, 5% opacity) behind key components to simulate light reflecting off a dark surface.
4.  **Shadows:** When needed, use extremely diffused, low-opacity shadows (e.g., `0 20px 40px rgba(0,0,0,0.5)`) to lift cards off the base layer.

## Shapes

The shape language is **Modern Rounded (Level 2)**. This balance avoids the playfulness of pill shapes while remaining more approachable than sharp 90-degree angles.

- **Standard Elements:** 0.5rem (8px) for inputs and smaller buttons.
- **Large Elements:** 1rem (16px) for cards and project showcases.
- **Extra Large:** 1.5rem (24px) for hero containers or modal overlays.

## Components

### Buttons
- **Primary:** Gradient background (Purple to Blue), white text, subtle outer glow on hover.
- **Secondary:** Glass background, 1px white/20% border, scale-up (1.02x) on hover.
- **Ghost:** Transparent background, Geist font, pink text color on hover.

### Cards
- **Project Cards:** Deep obsidian fill (#0F172A), 1px border, backdrop-blur. On hover, the border color transitions to a purple/blue gradient and a soft glow appears behind the card.
- **Skill Chips:** Small, dark-blue backgrounds with Geist font, featuring a 2px left-side border colored by the specific tech category (e.g., Green for Node.js, Blue for React).

### Input Fields
- Dark fill (#050816), subtle 1px border. Focus state should trigger a glowing ring effect in the primary purple color.

### Navigation
- A "Floating" glass navbar at the top of the screen with a heavy backdrop blur and a thin bottom border. Active links should have a small gradient dot below them.

### Code Blocks
- Integrated terminal-style windows with traffic-light window controls and a monospaced font (`Geist`). Background should be slightly darker than the secondary background to create clear separation.