---
name: ui-audit
description: Design engineering concepts covering typography, color, layout, motion, transitions, and data details that make interfaces feel right. Use when building or reviewing UI components, choosing UI transitions or micro-interactions, tuning motion tokens and timing, hover and press states, nested border radius, image outlines, surface noise, optical alignment, tabular numbers, icons, charts, or when the user asks for polish, craft, taste, or to make something "feel better".
---

# UI Audit

A collection of design engineering concepts. Each concept is a short explainer
with a rule you can apply directly, plus the CSS, Tailwind, or React to do it.

## How to use this skill

1. Match the task to the concept index below.
   - Read `references/typography.md` for changing numbers, numeric tables, or optical alignment.
   - Read `references/color.md` for surface grain/noise or image/avatar outlines.
   - Read `references/layout.md` for nested border radii or root overscroll canvas backgrounds.
   - Read `references/motion.md` when auditing timing, easing, asymmetry, stagger, hover/focus restraint, or tokenizing animations.
   - Read `references/transitions.md` whenever choosing which UI transition fits a component/state change, or implementing/reviewing transitions.
2. Read the matching file in `references/` before writing code. Each concept
   there contains the full reasoning, the rule, and exact values. Do not apply
   a concept from the one-line summary alone.
3. Apply the rule, and prefer the reference's exact values (durations, easings,
   radii, scales, blurs, opacities) over inventing your own.
4. When reviewing existing UI, report each change as a row in a table with
   the columns Before, After, and Concept.
5. Only cite a concept that is in the index. If the question is outside the
   index, say so and fall back to general judgement.

## Principles

- Details that nobody notices still compound. Correct defaults on radius,
  spacing, easing, and contrast are what make an interface feel finished.
- Consistency beats novelty. Reuse the same two or three easings, the same
  radius ratios, and the same shadow recipe across the product.
- Motion has to earn its place. Frequent, intentional interactions should be
  instant; rare or spatial ones can animate.
- Prefer lower-overhead transitions when two fit (in-place swap over overlay,
  dropdown over modal, check animation over full celebration).
- Respect physical intuition. Nothing appears from nothing, nested corners
  share a center, and light comes from above.

## Concept index

### Typography

- **Tabular Numbers**: Steady digits for values that change. ([reference](references/typography.md#tabular-numbers))
- **Optical Alignment**: Center for the eye, not the math. ([reference](references/typography.md#optical-alignment))

### Color

- **Noise**: Grain hides banding and adds texture. ([reference](references/color.md#noise))
- **Image Outlines**: A faint inner edge that frames images. ([reference](references/color.md#image-outlines))

### Layout

- **Nested Border Radius**: Inner radius is outer minus padding. ([reference](references/layout.md#nested-border-radius))
- **HTML Background**: Paint the canvas behind your page. ([reference](references/layout.md#html-background))

### Motion & Transitions

- **Hover & Focus Restraint**: Frequent interactions, shortcuts, and focus rings should be instant. ([reference](references/motion.md#hover-restraint))
- **Motion Token Scale**: Match durations, easings, distances, scales, and blur by usage, not nearest number. ([reference](references/motion.md#motion-token-scale))
- **Asymmetry, Stagger & Delay**: Opens invite, closes exit fast; cap total stagger and filter flashes. ([reference](references/motion.md#asymmetry-stagger-and-delay))
- **Direct Manipulation & Stability**: Zero layout shift, 1:1 drag tracking, and reduced-motion guards. ([reference](references/motion.md#direct-manipulation-layout-stability-and-accessibility))
- **Transition Selection Catalog**: Decision rules, sibling disambiguations, and 60+ UI transition patterns. ([reference](references/transitions.md#how-to-choose-a-transition))
