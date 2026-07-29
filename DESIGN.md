---
name: Studio K Aurora
colors:
  surface: '#f5faff'
  surface-dim: '#ccdce9'
  surface-bright: '#f5faff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#e9f5ff'
  surface-container: '#e0f0fd'
  surface-container-high: '#daeaf7'
  surface-container-highest: '#d5e5f1'
  on-surface: '#0e1d26'
  on-surface-variant: '#4d4635'
  inverse-surface: '#23323c'
  inverse-on-surface: '#e4f3ff'
  outline: '#7f7663'
  outline-variant: '#d0c5af'
  surface-tint: '#735c00'
  primary: '#735c00'
  on-primary: '#ffffff'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#e9c349'
  secondary: '#70585b'
  on-secondary: '#ffffff'
  secondary-container: '#f8d8db'
  on-secondary-container: '#755d5f'
  tertiary: '#5e5e5c'
  on-tertiary: '#ffffff'
  tertiary-container: '#b4b3af'
  on-tertiary-container: '#454543'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#fbdbde'
  secondary-fixed-dim: '#debfc2'
  on-secondary-fixed: '#281719'
  on-secondary-fixed-variant: '#574144'
  tertiary-fixed: '#e4e2de'
  tertiary-fixed-dim: '#c8c6c3'
  on-tertiary-fixed: '#1b1c1a'
  on-tertiary-fixed-variant: '#474744'
  background: '#f5faff'
  on-background: '#0e1d26'
  surface-variant: '#d5e5f1'
  rose-gold: '#E0BFB8'
  blush-silk: '#F4E1E1'
  charcoal-soft: '#4A4A4A'
  cream-base: '#FDFBF7'
  bronze-accent: '#CD7F32'
typography:
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-padding: 80px
---

## Brand & Style

This design system is built on the pillars of **Refined Hospitality**. It aims to evoke a sense of "accessible luxury"—where the precision of a professional studio meets the warmth of a sanctuary. The aesthetic is a blend of **Modern Minimalism** and **Tactile Elegance**, emphasizing cleanliness and high-end service through generous whitespace and a soft, rhythmic UI.

The style avoids the clinical coldness of medical spas, instead leaning into a "Boutique Editorial" feel. It uses subtle transitions and soft layering to communicate a welcoming, LGBTQ+ inclusive environment that feels both entrepreneurial and deeply relaxing.

## Colors

The palette is anchored by **Rose Gold** and **Blush Pink**, which provide a soft, human touch and professional warmth. 

- **Primary (Gold/Bronze):** Used sparingly for high-value accents, call-to-action borders, and signature icons to denote luxury.
- **Secondary (Blush/Rose):** The primary brand identifiers. Used for soft backgrounds, active states, and decorative elements.
- **Neutrals (Charcoal/Grey):** Charcoal is used for typography to ensure high readability and a "studio" professional edge, while soft greys provide structural separation.
- **Surface (Cream):** We avoid pure #FFFFFF in favor of a warm Cream base to reduce eye strain and feel more inviting and organic.

## Typography

The typography strategy employs a **high-contrast pairing** to balance heritage and modernity.

- **Headlines:** Use *Playfair Display*. Its elegant serifs and varying stroke weights communicate the "Studio" aesthetic—sophisticated, timeless, and authoritative.
- **Body & UI:** Use *Hanken Grotesk*. This sans-serif is exceptionally clean and modern, ensuring that service descriptions and price lists are legible and professional. 
- **Labels:** Small labels and buttons use all-caps with increased letter spacing to create an "Editorial" look found in high-end fashion magazines.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain a curated, boutique feel, transitioning to a flexible fluid system on mobile. 

- **Rhythm:** An 8px base unit drives all spacing.
- **Whitespace:** Use generous vertical padding between sections (80px+) to allow high-quality photography to "breathe." This reinforces the feeling of a calm spa environment.
- **Reflow:** On mobile, margins tighten to 16px, and multi-column service grids collapse into a single-column stacked list for maximum clarity during the booking process.

## Elevation & Depth

This design system uses **Tonal Layers** and **Ambient Shadows** to create a soft, non-aggressive sense of depth.

- **Surfaces:** Main content sits on `Cream-base`. Interactive cards use a subtle `Blush-silk` tint or a thin 1px border in `Rose-gold` rather than heavy shadows.
- **Shadows:** When used (e.g., on primary booking buttons or floating action buttons), shadows should be extremely diffused, using a low-opacity charcoal tint (#36454F at 8%) with a large blur radius to mimic natural, soft spa lighting.
- **Glassmorphism:** Use a light backdrop blur (12px) on navigation bars and modal overlays to maintain a sense of openness and "bright and airy" atmosphere.

## Shapes

The shape language is **Organic and Rounded**. 

- **Elements:** Standard components like input fields and buttons use a 0.5rem (8px) radius to feel approachable and "soft" to the touch.
- **Imagery:** Large hero images or featured service photos should use a `rounded-xl` (1.5rem) corner or a subtle arch shape to mirror the architectural curves often found in high-end interior design.
- **Decorative:** Use circular motifs for profile pictures or "Studio K" badges to reinforce inclusion and warmth.

## Components

- **Buttons:** Primary buttons feature a solid `Rose-gold` background with white text. Secondary buttons use a `Charcoal` outline with the `Label-md` typographic style for a professional, sharp look.
- **Input Fields:** Minimalist design with a bottom-only border in `Soft Grey` that transitions to `Gold` on focus. This mimics luxury stationary.
- **Cards (Services):** Cards should be borderless with a subtle `Blush-silk` background. Use `Playfair Display` for the service name and `Hanken Grotesk` for the price.
- **Chips (Categories):** Pill-shaped tags with a light `Rose-gold` fill and deep `Charcoal` text to categorize treatments (e.g., "Manicure," "Skincare").
- **Booking Calendar:** A clean, grid-based component using high-contrast typography to ensure the user can easily select dates and times without visual clutter.
- **Inclusive Badges:** Subtle, elegant icons or small labels denoting LGBTQ+ friendly spaces and entrepreneurial milestones, placed in the footer or "About" sections.