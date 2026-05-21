---
name: LunaFlow
colors:
  surface: '#fdf8f5'
  surface-dim: '#ded9d6'
  surface-bright: '#fdf8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f3f0'
  surface-container: '#f2edea'
  surface-container-high: '#ece7e4'
  surface-container-highest: '#e6e2df'
  on-surface: '#1c1b1a'
  on-surface-variant: '#54433f'
  inverse-surface: '#32302e'
  inverse-on-surface: '#f5f0ed'
  outline: '#87726e'
  outline-variant: '#dac1bc'
  surface-tint: '#954738'
  primary: '#954738'
  on-primary: '#ffffff'
  primary-container: '#d97d6a'
  on-primary-container: '#58190d'
  inverse-primary: '#ffb4a5'
  secondary: '#80534d'
  on-secondary: '#ffffff'
  secondary-container: '#ffc4bb'
  on-secondary-container: '#7a4e48'
  tertiary: '#6d5a55'
  on-tertiary: '#ffffff'
  tertiary-container: '#a7918b'
  on-tertiary-container: '#3a2b26'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad3'
  primary-fixed-dim: '#ffb4a5'
  on-primary-fixed: '#3d0601'
  on-primary-fixed-variant: '#773123'
  secondary-fixed: '#ffdad5'
  secondary-fixed-dim: '#f3b9b0'
  on-secondary-fixed: '#32120e'
  on-secondary-fixed-variant: '#653c36'
  tertiary-fixed: '#f7ddd6'
  tertiary-fixed-dim: '#dac1bb'
  on-tertiary-fixed: '#261814'
  on-tertiary-fixed-variant: '#54433e'
  background: '#fdf8f5'
  on-background: '#1c1b1a'
  surface-variant: '#e6e2df'
typography:
  headline-xl:
    fontFamily: Literata
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Literata
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  unit: 8px
  container-margin: 24px
  gutter: 16px
  section-gap: 40px
---

## Brand & Style

The design system is anchored in a philosophy of "Empowered Wellness." It moves away from clinical coldness and stereotypical feminine tropes, opting instead for a sophisticated, nurturing aesthetic that balances scientific precision with empathetic warmth. The visual language is calm and grounded, designed to reduce cognitive load during times of physical or emotional sensitivity.

The design style is a blend of **Modern Minimalism** and **Soft Tactile** elements. It utilizes generous whitespace to create a sense of breathing room, while employing organic shapes and a warm, earthy palette to foster a sense of safety and trust. Every interaction should feel supportive, never urgent or loud.

## Colors

The palette is inspired by natural clay and skin tones, moving away from high-saturation "medical" or "doll-like" pinks.

- **Primary (Terracotta):** Used for primary actions, active cycle states, and key highlights. It represents strength and groundedness.
- **Secondary (Muted Rose):** Used for secondary interactions, progress indicators, and decorative organic shapes.
- **Tertiary (Warm Stone):** Used for subtle accents and less prominent data visualizations.
- **Neutral (Cream & Charcoal):** The background utilizes a warm cream (`#FDF8F5`) to prevent eye strain, while deep charcoal (`#2D2D2D`) provides high-contrast legibility for all functional text and data.

Functional status colors (Success, Warning, Info) should be desaturated to match the earthy tone of the primary palette.

## Typography

This design system uses a dual-font strategy to balance editorial elegance with functional clarity.

- **Headlines (Literata):** A warm, bookish serif that conveys authority and empathy. It is used for page titles, article headers, and significant callouts.
- **Functional Text (Plus Jakarta Sans):** A modern, soft-terminal sans-serif used for all data, navigation, body copy, and UI controls. Its open counters and friendly geometry ensure high legibility even at small sizes.

For data-heavy screens, use `label-md` with medium or semibold weights to ensure key metrics are distinguishable from descriptive body text.

## Layout & Spacing

The layout philosophy follows a **Fluid Grid** with an emphasis on "Negative Space as a Feature." Content is never cramped; instead, it is grouped into distinct, logical islands.

- **Grid:** A 4-column grid for mobile and a 12-column grid for desktop.
- **Rhythm:** An 8px base unit governs all dimensions.
- **Margins:** Large horizontal margins (24px on mobile) ensure content doesn't feel crowded by the device edges.
- **Padding:** Internal card padding should be generous (typically 24px or 32px) to reinforce the "calm" brand personality.

## Elevation & Depth

Depth is achieved through **Tonal Layers** and **Ambient Shadows** rather than stark borders.

- **Surfaces:** Most UI elements sit on the Warm Cream background. Secondary surfaces (cards, containers) use a slightly lighter off-white or a very pale tint of the Primary color to denote elevation.
- **Shadows:** Use extremely soft, diffused shadows with a slight warm tint (`rgba(217, 125, 106, 0.08)`) to make elements feel like they are resting gently on the surface.
- **Transitions:** Use subtle backdrop blurs (10px–15px) for overlays and navigation bars to maintain context of the underlying content while focusing the user's attention.

## Shapes

The shape language is defined by **High Roundedness**. There are no sharp corners in the design system.

- **Large Containers/Cards:** Use a minimum radius of 24px–32px to create a soft, organic "pebble" feel.
- **Buttons & Inputs:** Use fully pill-shaped (rounded-full) corners for primary actions.
- **Iconography:** Icons must feature rounded terminals and organic, flowing lines. Avoid geometric rigidity.
- **Visual Flourishes:** Decorative elements should mimic natural, fluid shapes (abstract waves or circles) to reinforce the menstrual cycle's rhythmic nature.

## Components

- **Buttons:** Primary buttons are pill-shaped, using the Terracotta background with white or cream text. Secondary buttons use a Rose-tinted ghost style with a subtle 1px border.
- **Cards:** Cards are the primary container. They feature 32px rounded corners, an ambient warm shadow, and no border. 
- **Input Fields:** Search and data entry fields are pill-shaped with a soft cream-colored fill that is slightly darker than the main background to provide a clear target area.
- **Chips/Tags:** Used for symptoms or mood logging. These should be small, highly rounded pills with soft pastel backgrounds corresponding to the category.
- **The "Cycle Ring":** A custom component featuring a thick, organic-stroke circular progress indicator that uses gradients of Terracotta and Rose to show current cycle phase.
- **Lists:** Use generous vertical spacing between items. Each list item should have a subtle separator line with 10% opacity Charcoal or be contained within its own soft-rounded tile.