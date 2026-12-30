---
name: Scribble & Draft
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#1e1e1e'
  on-primary: '#ffffff'
  primary-container: '#333333'
  on-primary-container: '#9c9b9b'
  inverse-primary: '#c8c6c6'
  secondary: '#3a5f94'
  on-secondary: '#ffffff'
  secondary-container: '#9ec2fd'
  on-secondary-container: '#294f83'
  tertiary: '#450007'
  on-tertiary: '#ffffff'
  tertiary-container: '#6d0010'
  on-tertiary-container: '#ff6b6b'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e2e1'
  primary-fixed-dim: '#c8c6c6'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#d5e3ff'
  secondary-fixed-dim: '#a7c8ff'
  on-secondary-fixed: '#001b3b'
  on-secondary-fixed-variant: '#1f477a'
  tertiary-fixed: '#ffdad8'
  tertiary-fixed-dim: '#ffb3b0'
  on-tertiary-fixed: '#410006'
  on-tertiary-fixed-variant: '#8c1520'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  headline-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Karla
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Karla
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Space Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  baseline: 24px
  margin-left: 80px
  gutter: 24px
  paper-padding: 40px
---

## Brand & Style
The design system is built on a tactile, analog aesthetic that mimics a physical notebook or sketchbook. It targets creative professionals, students, and thinkers who value the raw, unpolished nature of the ideation phase.

The style is **Tactile / Skeuomorphic** with a heavy influence from **Bricolage**. It focuses on the imperfections of hand-crafted work: subtle rotations, varied stroke weights, and organic textures. The UI should evoke a sense of playfulness and intimacy, as if the user is peering into a personal journal. Layouts are intentionally non-linear, using whitespace to simulate the gaps between sketches and notes on a physical page.

## Colors
The palette is derived from classic stationery materials. 

- **Paper White (#F9F9F9)**: The foundational canvas. It should have a subtle parchment or "wrinkled paper" grain texture applied as a background image.
- **Ink Black (#333333)**: Used for all text and "hand-drawn" strokes. It should never be pure black to maintain a softer, graphite or felt-tip pen feel.
- **Ruled Blue (#A0C4FF)**: Used for horizontal background lines (ruled paper effect) and secondary accents.
- **Margin Red (#FF6B6B)**: Used strictly for the vertical margin line and high-priority call-to-actions or error states.

## Typography
The typography strategy mixes characterful display fonts with highly legible body text to balance the "notebook" theme with digital usability.

- **Headlines**: Use **Bricolage Grotesque**. Its quirky, variable nature mimics the uneven pressure of handwriting. 
- **Body Text**: Use **Karla**. It provides a clean, "grotesque" contrast that ensures long-form content is readable, maintaining the informal spirit without the fatigue of a script font.
- **Annotations/Labels**: Use **Space Mono** for small captions, dates, or technical metadata, suggesting a typewriter or "stamped" addition to the page.

## Layout & Spacing
The layout follows a **Fluid Grid** that is anchored by a traditional notebook structure. 

- **The Rule**: A vertical line in `Margin Red` sits exactly `80px` (variable by screen size) from the left edge. All primary content should align to this margin.
- **Horizontal Rhythm**: Background lines in `Ruled Blue` are spaced at `24px` intervals. Text should ideally sit "on" these lines where possible to reinforce the paper metaphor.
- **Imperfection**: Components should have a random rotation applied via CSS (`transform: rotate(-0.5deg to 0.5deg)`) to break the rigid digital grid.
- **Mobile**: On mobile, the left margin reduces to `32px`, and the horizontal rule opacity is halved to prevent visual clutter.

## Elevation & Depth
Depth in this design system is achieved through physical layering rather than digital light sources.

- **Tonal Layers**: Use subtle paper shadows (multiply blend modes) to suggest pieces of paper taped or stapled onto the main sheet. 
- **Low-Contrast Outlines**: Elements are defined by "hand-drawn" borders. These are not perfectly straight; use `border-radius` with varied values or `clip-path` to create an organic, cut-paper edge.
- **Shadows**: Avoid soft, diffused blurs. Instead, use a hard-edged offset shadow in a low-opacity `Ink Black` to simulate the thickness of cardstock or a "lifted" corner.

## Shapes
The shape language is organic and "imperfectly cut." 

- Use **Soft (1)** roundedness as a base, but apply it unevenly (e.g., `border-radius: 4px 8px 2px 6px`) to mimic hand-cutting.
- Buttons and chips should appear as if they were "torn" from another piece of paper.
- Large containers (Cards) should utilize a very slight "wiggle" in their border-box to avoid perfect 90-degree intersections.

## Components

- **Buttons**: Styled as "taped-on" strips or heavy ink blocks. Use a solid `Ink Black` background with `Paper White` text for primary actions. Apply a 1px "hand-drawn" border for secondary buttons.
- **Chips/Tags**: Use `Ruled Blue` backgrounds with a "marker highlight" effect—edges should be slightly jagged and wider than the text.
- **Inputs**: Simple underlines using the `Ink Black` color, mimicking a fill-in-the-blank form. The focus state should look like a thicker pen stroke.
- **Cards**: Use a slightly different paper texture or a light yellow "sticky note" color (#FEFF9C) for callouts. Add a small "tape" element (semi-translucent rectangle) at the top of the card for decoration.
- **Checkboxes**: Use a literal "X" or a hand-drawn checkmark icon rather than a standard digital tick.
- **Lists**: Use bullet points that look like hand-drawn dots or dashes.