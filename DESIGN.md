---
name: Traditional Modernity
colors:
  surface: '#faf9fd'
  surface-dim: '#dad9dd'
  surface-bright: '#faf9fd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f7'
  surface-container: '#efedf1'
  surface-container-high: '#e9e7eb'
  surface-container-highest: '#e3e2e6'
  on-surface: '#1a1b1e'
  on-surface-variant: '#44474e'
  inverse-surface: '#2f3033'
  inverse-on-surface: '#f1f0f4'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#465f88'
  primary: '#000a1e'
  on-primary: '#ffffff'
  primary-container: '#002147'
  on-primary-container: '#708ab5'
  inverse-primary: '#aec7f6'
  secondary: '#5e604d'
  on-secondary: '#ffffff'
  secondary-container: '#e1e1c9'
  on-secondary-container: '#636451'
  tertiary: '#0a0b0c'
  on-tertiary: '#ffffff'
  tertiary-container: '#202222'
  on-tertiary-container: '#898989'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#aec7f6'
  on-primary-fixed: '#001b3d'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#e4e4cc'
  secondary-fixed-dim: '#c8c8b0'
  on-secondary-fixed: '#1b1d0e'
  on-secondary-fixed-variant: '#474836'
  tertiary-fixed: '#e3e2e2'
  tertiary-fixed-dim: '#c7c6c6'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#464747'
  background: '#faf9fd'
  on-background: '#1a1b1e'
  surface-variant: '#e3e2e6'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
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
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  section-gap: 128px
---

## Brand & Style

The design system is built for a legal practice that bridges the gap between historical authority and contemporary efficiency. The brand personality is **distinguished, dependable, and meticulously professional**, reflecting the prestige of a traditional firm while remaining approachable to the local community in Tandil.

The visual style is **Corporate / Modern** with strong **Editorial** influences. It prioritizes high-contrast typography, generous whitespace to convey transparency, and a refined color palette that avoids generic legal tropes (like scales or gavels) in favor of architectural alignment and structural clarity. The UI should feel like a bespoke leather-bound volume translated into a digital experience: tactile, intentional, and enduring.

## Colors

The palette is anchored by **Deep Navy (#002147)**, representing institutional trust and stability. This is used for primary navigation and core brand elements. **Warm Beige (#F5F5DC)** is employed as a secondary surface color to soften the interface and provide a sense of local proximity and warmth, preventing the "cold" feeling of many corporate sites.

**Stone Grey (#A9A9A9)** serves as a neutral for borders, dividers, and secondary text, grounding the design in a timeless aesthetic. **Matte Gold (#C5B358)** is reserved strictly for high-priority calls to action (CTAs), providing a sophisticated contrast that guides the user toward conversion without appearing loud or aggressive. All interactions occur on a crisp **White (#FFFFFF)** base to maximize readability and the feeling of "editorial space."

## Typography

This design system utilizes a high-contrast typographic pairing to signal both heritage and precision. 

**Playfair Display** is used for all headlines and display elements. Its classic serif terminals evoke the feeling of printed legal documents and established prestige. For larger display sizes, use negative letter spacing to maintain a modern, "tight" editorial feel.

**Inter** is the functional workhorse for body copy and UI labels. It ensures maximum legibility for complex legal information across all devices. Body text should maintain a generous line height (1.5 - 1.6) to ensure the reading experience is comfortable and authoritative. Small labels and metadata should use uppercase Inter with increased letter spacing to create a sense of organized hierarchy.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to preserve the intentional whitespace and "centered" elegance of a premium brand. It utilizes a 12-column grid with a maximum container width of 1200px. 

Spacing is based on an 8px scale. To emphasize the "Modern" aspect of the firm, we use oversized vertical gaps between sections (**128px**) to allow content to breathe. On mobile, the layout reflows to a single column with 16px side margins, while ensuring headlines scale down to remain readable without excessive wrapping. Alignment should be predominantly left-aligned or centered for high-level branding, avoiding justified text to maintain a clean, modern digital aesthetic.

## Elevation & Depth

To maintain a "Sober" and "Professional" look, depth is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Primary Surfaces:** Use flat White (#FFFFFF).
- **Secondary Surfaces:** Use subtle Beige (#F5F5DC) for sections like contact forms or testimonial blocks to create a distinct visual "island."
- **Borders:** Use thin (1px) borders in Stone Grey (#A9A9A9) at 30-50% opacity to define cards and input fields.
- **Shadows:** If used, shadows must be "Ambient"—extremely diffused, using the Deep Navy color at 5% opacity to avoid a muddy grey appearance. This gives elements a subtle "lift" rather than a floating effect.

## Shapes

The shape language is **Soft (0.25rem / 4px)**. 

Sharp corners feel too clinical and aggressive, while fully rounded corners appear too playful for a legal institution. A subtle 4px radius on buttons, input fields, and containers provides a modern finish that feels "designed" without losing the structural integrity and seriousness required by the profession.

## Components

- **Buttons:**
  - **Primary:** Solid Deep Navy with White Inter text (Bold).
  - **CTA:** Solid Matte Gold with Deep Navy Inter text. Used sparingly for "Schedule Consultation."
  - **Secondary:** Stone Grey outline with Deep Navy text.
- **Input Fields:** Use a "Modern Classic" look—only a bottom border (2px) in Stone Grey that turns Deep Navy on focus, or a fully enclosed box with a 4px radius and a very light beige background.
- **Cards:** White background with a 1px Stone Grey border. No shadow. Used for "Areas of Practice" or "Team Members."
- **Chips/Tags:** Small, uppercase Inter labels with a light Beige background, used for categorizing legal insights or news.
- **Lists:** Use custom bullet points in Matte Gold (small squares or elegant dashes) to reinforce the accent color in text-heavy areas.
- **Additional Components:**
  - **The "Signature" Footer:** A deep navy background with matte gold accents for the firm's location in Tandil and contact details.
  - **Accreditation Bar:** A grayscale (Stone Grey) section for bar associations and legal certifications to maintain humility while building trust.