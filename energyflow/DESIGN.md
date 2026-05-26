---
name: EnergyFlow
colors:
  surface: '#fdf7ff'
  surface-dim: '#ded8e0'
  surface-bright: '#fdf7ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f2fa'
  surface-container: '#f2ecf4'
  surface-container-high: '#ece6ee'
  surface-container-highest: '#e6e0e9'
  on-surface: '#1d1b20'
  on-surface-variant: '#494551'
  inverse-surface: '#322f35'
  inverse-on-surface: '#f5eff7'
  outline: '#7a7582'
  outline-variant: '#cbc4d2'
  surface-tint: '#6750a4'
  primary: '#4f378a'
  on-primary: '#ffffff'
  primary-container: '#6750a4'
  on-primary-container: '#e0d2ff'
  inverse-primary: '#cfbcff'
  secondary: '#63597c'
  on-secondary: '#ffffff'
  secondary-container: '#e1d4fd'
  on-secondary-container: '#645a7d'
  tertiary: '#765b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#c9a74d'
  on-tertiary-container: '#503d00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e9ddff'
  primary-fixed-dim: '#cfbcff'
  on-primary-fixed: '#22005d'
  on-primary-fixed-variant: '#4f378a'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#cdc0e9'
  on-secondary-fixed: '#1f1635'
  on-secondary-fixed-variant: '#4b4263'
  tertiary-fixed: '#ffdf93'
  tertiary-fixed-dim: '#e7c365'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#594400'
  background: '#fdf7ff'
  on-background: '#1d1b20'
  surface-variant: '#e6e0e9'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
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
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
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
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 24px
  gutter: 16px
---

## Brand & Style

The design system is anchored in the concept of "Cognitive Preservation." It moves away from the frantic, notification-driven urgency of traditional productivity tools, instead adopting a **Modern-Professional** aesthetic that prioritizes focus, clarity, and emotional regulation. 

The visual language is heavily influenced by high-utility creative tools like Figma and Linear, utilizing significant whitespace and a refined systematic approach to hierarchy. The emotional response should be one of "quiet capability"—a digital companion that supports the user's workflow without adding to their cognitive load. There are no high-intensity "shame" mechanics; red is used sparingly for high-energy warnings, never for failure or missed deadlines.

## Colors

The palette is bi-chromatic and functional. **Deep Forest Green** serves as the anchor for primary navigation and brand identity, offering a grounding, authoritative presence. **Mint Green** acts as a success and highlight color, used to celebrate completed tasks or optimal energy states.

**Warm Amber** and **Alert Red** are strictly reserved for energy status indicators. Amber represents "Low-to-Medium" energy (time for a break), while Red represents "Burnout/High-Stress" energy. 

The **Warm White** background is essential for the light mode, reducing eye strain compared to pure white. In dark mode, the **Dark Surface** ensures depth and contrast are maintained without harsh glares.

## Typography

This design system exclusively utilizes **Inter** to maintain a neutral, utilitarian, and highly legible interface. The scale follows a strict logical progression.

- **Headlines:** Use tighter letter-spacing and heavier weights to provide clear structural anchoring.
- **Body:** Set with generous line-heights to ensure long-form notes and task descriptions are comfortable to read.
- **Labels:** Utilized for energy level indicators, metadata, and utility-bar actions. 
- **Mobile Scale:** For mobile devices, `headline-xl` should downscale to 28px, while body text remains consistent at 16px to ensure accessibility.

## Layout & Spacing

The layout philosophy is a **Fixed-Fluid Hybrid**. On desktop, content is contained within a 12-column grid with a maximum width of 1440px to prevent excessive line lengths. On mobile, it transitions to a 4-column fluid layout.

Spacing is strictly built on an **8px base unit**. All padding and margins should be multiples of 8 (or 4 for micro-adjustments). Use `lg` (24px) for major section spacing to reinforce the feeling of "breathability" and calm. Gutters between cards and utility panels should remain a consistent `md` (16px).

## Elevation & Depth

Visual hierarchy is achieved through **Tonal Layering** supplemented by **Ambient Shadows**. 

- **Level 0 (Background):** Warm White or Dark Surface.
- **Level 1 (Cards/Containers):** Elevated by a subtle 1px border (#000000 at 5% opacity) and a soft, diffused shadow (0px 4px 12px, 2% opacity).
- **Level 2 (Popovers/Modals):** Increased depth with a sharper border and a more pronounced shadow (0px 12px 24px, 8% opacity).

Avoid harsh drop shadows. The goal is to make elements appear as though they are resting on the surface rather than floating high above it.

## Shapes

The shape language is defined by **Soft Geometricism**. All primary UI elements (Buttons, Input Fields, Cards) utilize a base radius of **12px**. 

- **Small Components (Chips/Tags):** 8px.
- **Standard Containers:** 12px.
- **Large Containers (Modals/Main Content Areas):** 16px.

This specific range (12px-16px) creates a "friendly-professional" balance, removing the clinical feel of sharp corners while maintaining the structured look required for productivity software.

## Components

### Buttons
- **Primary:** Deep Forest Green background with White text. No gradients. 12px roundedness.
- **Secondary:** Ghost style. Transparent background with a 1px border matching the primary color. 
- **Interaction:** State changes (Hover/Active) should be subtle shifts in luminosity (5-10%), never a change in size.

### Energy Indicators (Chips)
- Rounded-pill shapes with low-opacity backgrounds and high-contrast text.
- **High Energy:** Mint Green background (15% opacity), Mint Green text.
- **Low Energy:** Warm Amber background (15% opacity), Warm Amber text.

### Input Fields
- Understated styling. 12px radius, light-grey border (#D1D1CF). 
- On focus: Border changes to Deep Forest Green with a 2px outer "halo" of Mint Green (20% opacity).

### Cards
- Used to group tasks and energy sessions.
- No heavy borders. Use the Level 1 shadow and a 1px border.
- Headers within cards use `label-sm` for categorization.

### Lists
- High vertical padding (12px) between list items.
- Use "Quiet" checkboxes: thin borders that only fill with Mint Green once the task is actively completed.