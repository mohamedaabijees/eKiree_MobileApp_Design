---
name: Somali Heritage Modernist
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#ddc1b3'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#a58c7f'
  outline-variant: '#564338'
  surface-tint: '#ffb68d'
  primary: '#ffb68d'
  on-primary: '#532200'
  primary-container: '#df7328'
  on-primary-container: '#481d00'
  inverse-primary: '#9a4600'
  secondary: '#ffe2ab'
  on-secondary: '#402d00'
  secondary-container: '#ffbf00'
  on-secondary-container: '#6d5000'
  tertiary: '#8dcdff'
  on-tertiary: '#00344f'
  tertiary-container: '#2299da'
  on-tertiary-container: '#002d45'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbc9'
  primary-fixed-dim: '#ffb68d'
  on-primary-fixed: '#321200'
  on-primary-fixed-variant: '#763400'
  secondary-fixed: '#ffdfa0'
  secondary-fixed-dim: '#fbbc00'
  on-secondary-fixed: '#261a00'
  on-secondary-fixed-variant: '#5c4300'
  tertiary-fixed: '#cae6ff'
  tertiary-fixed-dim: '#8dcdff'
  on-tertiary-fixed: '#001e30'
  on-tertiary-fixed-variant: '#004b70'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Serif 4
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  button-text:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin: 20px
  gutter: 16px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is built on a foundation of "Restrained Sophistication." It targets a Hargeisa-based audience seeking reliability and quality in the property market. The aesthetic moves away from the ephemeral nature of standard web apps, instead aiming for a "Physical-Feeling" interface—UI that feels like a well-crafted object or a high-end architectural portfolio.

The design movement is a hybrid of **Modern Minimalism** and **Tactile Depth**. It uses heavy structural lines, generous whitespace, and a high-contrast dark-mode-first approach to evoke confidence. The emotional response should be one of stability, premium service, and cultural resonance. 

The system prioritizes local context by using Somali as the primary interface language, ensuring that the navigation feels native and intuitive for the residents of Hargeisa.

## Colors

The palette is rooted in the landscape and architecture of Somaliland. 

- **Primary Surface:** The default experience uses a deep charcoal (#121212). This provides a cinematic backdrop for property photography.
- **Accents:** Terracotta (#D2691E) is used for primary actions (Kiree/Rent), while Warm Amber (#FFBF00) is reserved for active states, ratings, or premium badges. These colors must be used sparingly to maintain the sophisticated "physical" feel.
- **Light Mode:** When toggled, the system shifts to a "Bone" or "Parchment" surface (#F9F7F2) rather than pure white, maintaining the warm, humanist character of the system.
- **Functional Colors:** Success and Error states should use desaturated tones to avoid clashing with the terracotta/amber palette.

## Typography

This design system utilizes a dual-font strategy to balance utility with editorial elegance.

- **UI & Navigation (Plus Jakarta Sans):** A modern, humanist sans-serif used for all Somali labels (e.g., *Guriga*, *Raadinta*, *Xisaabta*). It provides high legibility at small sizes and a friendly, open character.
- **Content & Descriptions (Source Serif 4):** A professional, grounded serif used for property descriptions and long-form text. This creates a "real estate journal" feel, adding an air of authority and permanence to property listings.
- **Accessibility:** The system supports a secondary "Accessibility Mode" where `Atkinson Hyperlegible Next` replaces the sans-serif for users with visual impairments or dyslexia. 
- **Language:** All default UI roles must use Somali phrasing. English is secondary.

## Layout & Spacing

The layout is built on a **Fluid Grid** with a strong vertical rhythm. 

- **Mobile First:** Given the market, the primary experience is mobile. A 4-column grid is used for mobile, transitioning to a 12-column grid for desktop.
- **Rhythm:** An 8px base unit governs all spacing. Vertical "Stack" spacing is generous to emphasize the "Physical-Feeling" of separate sections and blocks of information.
- **Margins:** 20px safe-area margins on mobile to ensure content doesn't feel cramped against the edges of the device.
- **Reflow:** On tablet/desktop, property cards should span 2 or 3 columns to maintain large, high-quality photographic presence.

## Elevation & Depth

To achieve the "physical object" feel, this design system rejects flat design in favor of **Tonal Layers** and **Soft Ambient Shadows**.

- **Surface Tiers:** 
    - *Level 0:* Background (#121212).
    - *Level 1:* Cards/Containers (#1E1E1E).
    - *Level 2:* Overlays/Modals (#2A2A2A).
- **Shadows:** Use extremely soft, wide-dispersion shadows with a 10% opacity. Shadows should have a slight tint of the primary terracotta (#D2691E) in dark mode to simulate ambient light bounce.
- **Interactions:** Buttons should use a subtle inner-shadow when pressed to feel like they are being physically depressed into the surface.

## Shapes

The shape language is controlled and intentional. 

- **Cards:** 0.5rem (8px) base rounding. This is enough to feel modern and friendly but keeps enough of a corner to feel "architectural."
- **Buttons:** Use a slightly higher roundedness (1rem/16px) or full pill-shape to distinguish them from structural layout containers.
- **Images:** Property photos must always have the same corner radius as their parent container to maintain the "object" feel.

## Components

### Buttons
- **Primary:** Terracotta background, white text. No border. High-contrast and substantial padding.
- **Secondary:** Ghost style with a 1px border of the accent color.
- **Active States:** Shifts to Warm Amber for a tactile feedback loop.

### Cards (Guryaha)
- High-quality photo top-aligned.
- District name (e.g., *Degmada Ibraahim Koodbuur*) as a small caps label.
- Price displayed prominently in the bottom right corner of the photo with a semi-transparent dark backing.

### Inputs (Gelinta)
- Single-column layout.
- High-contrast borders (1px Solid Grey-400 in dark mode).
- Labels are always visible above the input field, never hidden as placeholders.

### Navigation (Hagidda)
- **Bottom Bar:** Essential for mobile. Labels: *Hoy* (Home), *Kaydsan* (Saved), *Farriimaha* (Messages), *Xisaabta* (Account).
- Active icons use a subtle glow effect or the Warm Amber color.

### Feedback
- **Errors (Khalad):** Use plain-language Somali. Avoid technical jargon. "Naga raali aho, cilad ayaa dhacday" (We're sorry, an error occurred).
- **Loading:** Use a custom skeletal loader that mimics the physical shape of the property cards.