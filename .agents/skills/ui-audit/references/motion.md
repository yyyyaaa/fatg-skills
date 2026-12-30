# Motion

## Hover Restraint

> Frequent interactions should be instant.

Hover fires more than any other interaction. Sweeping across a nav crosses ten
items in a second; if each fades in, the UI trails the pointer and feels slow.

**The more often something happens, the less animation it can afford.**

- **Nav/menu highlights, list rows, input focus borders, and data labels**:
  switch with `0ms` (no transition).
- **Keyboard shortcuts & command palettes**: instant (`0ms`). Power users
  toggling a sidebar or launcher via shortcut already know what it does; a
  250ms slide is friction.
- **Focus rings (`:focus-visible`)**: instant (`0ms`). Never include `outline`
  in a transition list — a focus ring marks current position and must never
  trail rapid `Tab` navigation.
- **Standalone buttons**: subtle tint transitions (`~120ms` in, `~200ms` out)
  are acceptable only when wrapped in `@media (hover: hover)` so touch devices
  never get stuck hover states. Press feedback is fast (`80ms` down to
  `scale(0.97)` or `0.95` for icon buttons, `150ms` release).
- **Tooltips**: intent-gate the *first* tooltip (`400ms–700ms` for explanatory
  hover hints, or `80ms` micro-delay for compact toolbar icons) so passing
  cursors do not trigger noise, then show neighboring tooltips immediately
  (`0ms`). Never delay exit.

## Motion Token Scale

> Match tokens by usage, never by the nearest number.

A timing is wrong when it mismatches what the motion *does*, not when it is
off by 20ms. Infer the usage first (modal close, dropdown open, text swap,
panel open), then apply the token for that role. A 300ms modal close maps to
`--duration-quick` (`150ms`) because both are modal close. If a custom motion's
usage has no matching token, leave it untouched instead of forcing a swap.

```css
:root {
  /* Durations */
  --duration-stagger:   40ms;   /* per-item stagger offset */
  --duration-micro:     80ms;   /* button press, radio fill, intent delay, shake segment, large stagger */
  --duration-quick:     150ms;  /* modal/dropdown close, text swap, tooltip appear, row exit */
  --duration-fast:      250ms;  /* dropdown/modal open, icon swap, tabs sliding, page slide, accordion */
  --duration-medium:    350ms;  /* panel close, toast close */
  --duration-slow:      400ms;  /* panel/drawer open, skeleton reveal, input clear, progress bar */
  --duration-very-slow: 500ms;  /* emphasis moments, badge appear, text reveal, success check */

  /* Easings */
  --ease-smooth-out:    cubic-bezier(0.22, 1, 0.36, 1); /* default for surfaces, slides, resizes, repositions */
  --ease-in-out:        ease-in-out;                    /* icon swap, text swap, text reveal, skeleton reveal */
  --ease-out:           ease-out;                       /* tooltip open/close, spinner wrapper */
  --ease-linear:        linear;                         /* shimmer, skeleton pulse, spinner rotation */
  --ease-bounce:        cubic-bezier(0.34, 1.36, 0.64, 1); /* badge pop, radio dot pop, star pop, magnetic snap */
  --ease-bounce-strong: cubic-bezier(0.34, 3.85, 0.64, 1); /* springy hover-out (avatar stack return) */

  /* Distances */
  --distance-micro:  4px;   /* text swap, list row nudge, helper line swap */
  --distance-small:  6px;   /* error shake (small segment) */
  --distance-base:   8px;   /* badge diagonal reveal, page slide, error shake (large segment) */
  --distance-medium: 12px;  /* staggered text reveal */
  --distance-large:  30px;  /* emphasis check badge appear */

  /* Scales (pre-rest starting scale; always settles to 1) */
  --scale-large:  0.96;  /* modal open/close */
  --scale-medium: 0.97;  /* dropdown open, button press */
  --scale-small:  0.98;  /* tooltip open */
  --scale-tiny:   0.99;  /* dropdown close */

  /* Blur (pre-rest blur; always settles to 0) */
  --blur-small:  2px;  /* panel reveal, icon swap, text swap, skeleton reveal, number pop-in */
  --blur-medium: 3px;  /* page slide, text reveal, chip add/remove */
  --blur-large:  8px;  /* emphasis check appear */
}
```

### Dimension rules

- **Easing default**: use `--ease-smooth-out` for surface motion (open/close,
  slide, resize, reposition). Reserve overshoot curves (`--ease-bounce`) for
  entrances and playful selections — never bounce a close or dismissal.
- **Distance scales inversely with frequency**: in-place swaps barely move
  (`4px`), page slides move a readable `8px`, one-off emphasis can sweep
  `30px`. Translates over `~40px` on non-drawer chrome usually read as sluggish.
- **Scale bounds**: bigger surfaces start slightly smaller (`0.96` modal), tiny
  surfaces barely scale (`0.98`–`0.99`). Pre-scales below `0.9` look like zoom
  effects and rarely fit UI chrome (except tiny in-slot icon/spinner swaps at
  `0.25–0.6` paired with blur).
- **Blur restraint**: pair small blur (`2–3px`) with cross-fades on swaps,
  slides, and reveals to soften transitions. Never blur plain color/theme
  changes or flat fades.

## Asymmetry, Stagger, and Delay

> Opening is an invitation; closing gets out of the way.

### Open vs. close

- **Closes are faster and quieter**:
  - Dropdown / modal: open `250ms` (`--duration-fast`) → close `150ms` (`--duration-quick`).
  - Panel / drawer / toast: open `400ms` (`--duration-slow`) → close `250–350ms` (`--duration-medium`).
  - Enter carries travel distance, overshoot, and blur; exit shrinks or drops
    them so closing does not fling content across the screen.
- **Symmetric reversible exceptions** (use the *same* duration and easing both
  ways — do not split): page side-by-side (`250ms`), tabs sliding (`250ms`),
  accordion (`250ms`), icon swap (`250ms`), text swap (`150ms`).

### Directional & hover asymmetry

- **Button press**: down fast (`80ms`), release slightly slower (`150ms`) so
  the control feels tactile under the finger.
- **Selection vs. deselection**: checking a radio or picking a *higher* star
  rating uses bounce/stagger; unchecking a radio or lowering a star rating
  clears quickly (`80ms`, no bounce, no stagger) so only the new choice draws
  the eye.
- **Hover-in vs. hover-out on stacks**: lift in quickly on `--ease-smooth-out`;
  let the return settle softly with `--ease-bounce-strong`. This is the one
  case where the exit is more elaborate than the entrance.

### Stagger and delay hygiene

- **Stagger offset**: `40ms` (`--duration-stagger`) per item; `80ms` for a few
  large blocks. Keep **total stagger (`offset × count`) under ~300ms** — for
  long lists, cap staggered items or shrink the offset so trailing items never
  feel late.
- **Anti-flash loading threshold**: delay showing an inline button spinner by
  `~300ms`; once shown, hold it for at least `~500ms` so fast requests never
  cause a distracting 1-frame flash.
- **Delay vs. duration**: if motion feels sluggish, trim duration rather than
  adding delay. Reserve delay for stagger, intent gating, and sequencing.
- **Never delay a close or hover-out**: dismissal must respond immediately.

## Direct Manipulation, Layout Stability, and Accessibility

- **Drop transitions while dragging**: while the user holds a drawer, carousel,
  slider thumb, or reorderable row, apply `.is-dragging` (`transition: none`)
  so the element tracks the pointer 1:1. Re-enable the transition on release
  for snap/settle.
- **Zero layout shift**:
  - Keep button labels in flow (visually hidden, not removed) while spinners or
    checks swap on top, so button width never jumps.
  - Reserve slots upfront (e.g., file upload row below a dropzone) and pin row
    alignment (left-align chip rows so adding/removing does not re-center).
  - Prefer `transform`, `opacity`, `scaleX` (progress bars), `grid-template-rows: 0fr → 1fr`
    (accordions/list rows), and FLIP (reorders) over animating `height`, `top`,
    or `left`.
  - Snap resets to zero (e.g., resetting a progress bar for the next run)
    instead of animating backwards.
- **Focus & visibility hygiene**: flip `visibility: hidden` *after* a drawer,
  panel, or modal finishes closing so hidden controls cannot receive focus.
- **Never use `transition: all`**: enumerate exact properties (`transform`,
  `opacity`, `filter`) so unrelated style changes (like `outline` or theme
  colors) do not accidentally animate.
- **Respect `prefers-reduced-motion: reduce`**: collapse spatial moves, tilts,
  shakes, and blurs to instant state changes or short opacity cross-fades; stop
  decorative loops.

### Resources

- [You don't need animations](https://emilkowal.ski/ui/you-dont-need-animations): When motion helps and when it gets in the way.
- [7 practical animation tips](https://emilkowal.ski/ui/7-practical-animation-tips): Concrete rules for interface motion and tooltip warm-up.
- [Base UI Tooltip](https://base-ui.com/react/components/tooltip): Tooltip primitive with delay and instant-sibling behavior.
- [The :hover pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover): Hover behavior across mouse, pen, and touch.
- [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion): MDN reference for reduced-motion media queries.
