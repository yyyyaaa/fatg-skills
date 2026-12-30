# Transition Selection Catalog

Use this guide when choosing which UI transition fits a component or reviewing
whether an existing component uses the right pattern. Pair every choice with
the timing, easing, asymmetry, and reduced-motion rules in [motion.md](motion.md).

## How to Choose a Transition

1. **Identify the UI element and the verb** (what changed: an overlay opened, a
   label updated, a list reordered, an AI stream started, a validation failed).
2. **Check if `0ms` instant is better** (nav hover, keyboard shortcut, focus
   ring, pagination page-count text). If yes, do not animate.
3. **Disambiguate close siblings** using the rules below.
4. **Tie-breaker — prefer lower overhead**: pick the lighter pattern unless the
   product clearly calls for a heavier surface (in-place swap over overlay,
   card resize over panel reveal, dropdown over modal, inline check over
   celebration burst).
5. **Confirm reduced-motion behavior**: every chosen transition must collapse
   cleanly to an opacity fade or instant swap under `prefers-reduced-motion: reduce`.

## Disambiguating Close Siblings

### Overlays & Surfaces
- **Anchored to a trigger, separate popover** → **Menu dropdown** (`transform-origin` at trigger).
- **Circular/compact trigger itself transforms into the menu** → **Trigger-to-menu morph**.
- **Centered blocking dialog (no trigger anchor)** → **Modal open/close** (on mobile `≤639px`, re-skin as bottom **Drawer / sheet**).
- **Full-height edge overlay with backdrop & swipe-to-dismiss** → **Drawer / sheet**.
- **Region slides in inside an existing container (non-blocking)** → **Panel reveal**.
- **Inline section expands/collapses vertically in flow** → **Accordion** (`grid-template-rows: 0fr → 1fr`).
- **Existing container changes dimensions for a new state** → **Card resize**.
- **Persistent rail collapses to icons/narrow width** → **Sidebar collapse**.

### Text Changes
- **Old and new labels share prefix/suffix letters** (`Copy` → `Copied`, `Follow` → `Following`) → **Text morph** (keep shared characters steady; cross-blur only the diff and ease width).
- **Short status label swaps with no shared letters** (`Processing` → `Done`) → **Text states swap** (micro vertical slide `4px` + `2px` blur).
- **Multiple values update together from a filter/currency/period switch** → **Text swap soft** (in-place cross-blur, zero movement).
- **Stacked headline + supporting lines enter on mount** → **Texts reveal** (staggered `12px` rise + `3px` blur; quiet fade out).
- **AI output arrives token-by-token** → **Streaming text** (per-word soft cross-blur resolve).
- **Static data indicator that updates alongside a moving control** (e.g., `"Page 2 of 10"`) → **Instant (`0ms`)**; it is data, not decoration.

### Number Changes
- **Live counter / metric where legibility matters more than flair** → **Number subtle change** (changed digits cross-fade in place; pair with `tabular-nums`).
- **Prominent hero KPI or score that should feel physical on change** → **Number pop-in** (3D digit drum: old leaves up, new springs in with `40ms` stagger; scale distances in `em` so any font size works).
- **Playful odometer / milestone roll-up** → **Spinning counter** (0–9 vertical digit reels with vertical motion blur).

### Icons, Buttons & Confirmations
- **Two icons alternate in one slot** (menu ↔ close, play ↔ pause) → **Icon swap** (scale `0.25 → 1` + `2px` blur cross-fade) or **Icon morph** (continuous SVG geometry morph for signature controls).
- **Copy button transitioning to "Copied"** → **Copy to clipboard** (icon swap in slot + tooltip stays open while easing width to new label, reverts after `~1500ms`).
- **Async submit button** → **Button loading** (label stays in flow to lock width; spinner appears only after `300ms` delay and stays ≥`500ms`, then swaps to check or idle).
- **Completed action / checkout / upload moment** → **Success check** (compose fade + rotate + Y-bob + SVG stroke-draw on enter; soft fade/blur/undraw on exit). Pair with **Spinner-to-check morph** when transitioning directly from a spinner.

### Loading & AI Activity
- **Layout structure is known (cards, rows, profile)** → **Skeleton loader & reveal** (linear pulse, then cross-fade + `2px` blur into real content).
- **Known percentage / upload progress** → **Progress bar** (`scaleX` from left; indeterminate sweeps a 40% segment; reset snaps instantly).
- **Short indeterminate wait inside a compact slot** → **Spinner** (linear `700ms` arc rotation; wrapper scales `0.8 → 1` in `150ms` / out `100ms`).
- **Compact AI/tool busy indicator** → **Matrix dot loader** (4×4 dot grid in scan/twinkle/orbit/pulse) or **Shimmer text** (pure CSS highlight sweep).
- **AI status changing through phases** (`Searching` → `Drafting`) → **Thinking states** (shimmer while holding, then swap label).
- **Collapsible/scrolling agent chain-of-thought** → **Reasoning stream** (viewport steps up two lines at a time).
- **Generating visual media** → **Image generation placeholder** (organic/diffused shimmer resolving into the finished image).

### Notifications & Alerts
- **Small indicator attached to an icon/trigger** → **Notification badge** (diagonal slide + bounce scale on dot, not trigger).
- **Single transient status message** → **Toast open/close** (rises from edge with cross-blur; slower in `400ms`, faster out `350ms`).
- **Multiple simultaneous transient messages** → **Banner stacking** (newest rises in, older push back with depth scale/blur/fade; hover fans stack open).

### Lists, Tables & Collections
- **Rows inserted or deleted vertically** → **List row enter & exit** (`grid-template-rows: 0fr → 1fr`; fade/lift content first, then collapse slot; brief highlight flash on insert).
- **Inline tags/filters added or removed horizontally** → **Chip add & remove** (left-aligned row; measured wrapper width eases gap while inner chip fades/scales/blurs).
- **Table re-sorted by column** → **Table sort reorder** (FLIP glide on rows + sort arrow rotation).
- **User drags items to change order** → **To-do reorder** (dragged row lifts `1.02` + `0.6deg` tilt; siblings slide aside; zero drop animation since DOM slot already matches).

---

## Transition Catalog

### 1. Surfaces, Overlays & Navigation

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Menu dropdown** | Popover menu anchored to a trigger | Scale `0.97 → 1` (`250ms`), close to `0.99` (`150ms`), `--ease-smooth-out`, `transform-origin` toward trigger | Clean up `.is-closing` via timeout so next open starts from `0.97`, not `0.99` |
| **Trigger-to-menu morph** | Circular `+` / FAB trigger itself expands into a menu | Container dimensions + radius morph from trigger into surface, content fades in after geometry opens | Use **Menu dropdown** instead if the popover is separate from the trigger |
| **Modal open / close** | Centered dialog requiring completion or dismissal | Backdrop fade + dialog scale `0.96 → 1` (`250ms` open / `150ms` close, `--ease-smooth-out`) | Re-skin as bottom **Drawer / sheet** on mobile (`≤639px`); restore focus on close |
| **Drawer / sheet** | Edge-anchored panel (side sheet or mobile bottom sheet) | Overlay fade + edge translate (`400ms` open / `250ms` close, `--ease-smooth-out`) | Add `.is-dragging` (`transition: none`) during swipe; set `visibility: hidden` after close |
| **Panel reveal** | Non-blocking sub-panel reveals inside a bounded region | Translate `50%` of panel height + opacity + `2px` blur (`400ms` open / `350ms` close) | Leave shadow gutter inside clip wrapper so drop shadows do not clip |
| **Sidebar collapse** | App nav rail toggles between expanded and collapsed | Smooth width/content transition (`250ms`, `--ease-smooth-out`); instant (`0ms`) if triggered via keyboard shortcut | Keep icons anchored to the same left edge so labels collapse cleanly without shifting icons |
| **Page side-by-side** | Peer step or list ↔ detail transition inside a frame | Symmetric `250ms` horizontal slide (`8px`) + fade + `3px` blur on both pages | Animate the page sections themselves, not the outer frame |
| **Card resize** | Card changes size when its content/state changes | Tween measured width/height (`250–300ms`, `--ease-smooth-out`) | Guard against layout shift of siblings; cross-fade inner content cleanly |
| **Accordion** | Header toggles collapsible disclosure body | `grid-template-rows: 0fr → 1fr` (`250ms`, `--ease-smooth-out`) + chevron `scaleY(-1)` | Put padding on inner child, never the `0fr` track; avoid Chromium-only SVG `d:` morphs |
| **Tabs sliding** | Segmented control / compact horizontal filter tabs | Single indicator pill translates + resizes behind active tab (`250ms`, `--ease-smooth-out`) | Paint initial and resized pill position with `transition: none` + reflow |
| **Pagination** | Numbered page control with active pill | Sliding pill translates (`250ms`) behind active page number | Update `"Page X of Y"` label instantly (`0ms`) |
| **Carousel** | Horizontal swipeable slide strip | Single `translateX` track (`400ms`); active indicator dot stretches into a pill (`250ms`) | Drop transition during drag (`.is-dragging`); let slides reach the stage edge before clipping |
| **Date picker** | Month navigation and range/day selection | Directional month cross-slide + instant hover on day cells + crisp active range fill | Keep grid height steady across 5-row and 6-row months to avoid footer jump |
| **Stepper progress** | Multi-step flow indicator advancing through stages | Connector bar fills via `scaleX` + completed step swaps number to check | Reverse cleanly on back navigation without overshoot |

### 2. Controls & Form Inputs

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Button press & hover** | Tactile primary/secondary/icon buttons | Hover `120ms` in / `200ms` out inside `@media (hover: hover)`; press `80ms` to `scale(0.97)` (`0.95` icon), release `150ms` | Never let touch devices stick in hover state |
| **Button loading** | Async action button moving through idle → loading → done | Cross-fade + `scale(0.6)` + `2px` blur (`200ms`); show spinner only after `300ms` delay, hold ≥`500ms` | Keep text label in flow (`opacity: 0`) so button width never changes |
| **Focus ring** | Keyboard focus indication on any interactive control | `:focus-visible` ring (`1.5px`) on control edge with `0ms` transition | Never transition `outline`; mouse clicks on buttons must not show it |
| **Toggle** | Binary on/off switch | Thumb travels with subtle overshoot/double-bounce; track tint transitions in sync | Keep switch state unambiguous without relying on color alone |
| **Checkbox check** | Selecting an option in forms or checklists | Box fills quickly, then checkmark SVG draws via `stroke-dashoffset` | Measure exact `path.getTotalLength() + 1`; never hardcode `stroke-dasharray` |
| **Radio** | Mutually exclusive choice circle | Fill `80ms` (`--ease-smooth-out`), inner dot pops in `180ms` (`--ease-bounce`); unchecked dot shrinks in `80ms` with no bounce | Only animate bounce on the newly selected option |
| **Floating label** | Compact field where placeholder promotes to top label | Label lifts `-8px` + `scale(0.8)` (`200ms`); border firms instantly (`0ms`); helper swaps via `4px` + `2px` blur (`150ms`) | Use `placeholder=" "` so `:placeholder-shown` detects filled state purely in CSS |
| **Magnetic slider** | Range slider with discrete stops / detents | Tracks pointer 1:1 while held (`1.06` grab scale); snaps to nearest stop on release (`380ms`, `cubic-bezier(0.34, 1.45, 0.64, 1)`) | Flash/highlight active stop label on snap for micro-feedback |
| **Error state shake** | Invalid input, wrong PIN, rejected submit | Per-segment horizontal shake (`6–8px`, `80ms` segments) + error border/message | Keep `.is-error` and `.is-shaking` separate so re-submitting replays shake without flickering error styling |
| **Input clear with dissolve** | Clearing search or filter input via `×` button | Text exits with subtle horizontal streak/dissolve (`400ms`) | In dark mode, flip streak blend from `multiply` to `screen` and raise glow opacity (`~0.85`) |
| **File dropzone** | Drag-and-drop file upload with inline status | Subtle hover lift (`scale(1.01)`, `3px`, `150ms`); upload bar uses `scaleX`, collapses as `%` cross-blurs to check (`200ms`) | Reserve the file row slot upfront so dropping a file never shifts layout |
| **Rating stars** | 1–5 star rating control | Raising score staggers `40ms` pop (`1.25`, `350ms` bounce) only on newly filled stars + mini particle burst on last star; lowering empties instantly | Never stagger or burst when reducing the rating |
| **Copy to clipboard** | Copy action button with inline confirmation | Copy icon ↔ check cross-blur (`300ms`, `scale(0.25)`, `4px` blur); tooltip stays open and eases width to `"Copied"` (`240ms`), reverts after `1500ms` | Measure tooltip width into a CSS custom property so the pill expands smoothly |
| **Like button** | Expressive favorite/heart toggle | Heart fills with bounce pop + short radial particle burst on like; plain quick unfill on unlike | Reserve bursts for intentional celebratory toggles, not dense enterprise rows |
| **Learn more hover** | Directional link CTA on marketing/feature cards | Chevron shifts right and extends its stem into an arrow on hover | Keep inside `@media (hover: hover)` and stay within bounds |

### 3. Text, Numbers & Data

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Text morph** | Label changes in place with shared characters (`Copy` → `Copied`) | Keep shared prefix/suffix stationary; cross-blur only changed segment and ease container width | Do not use when strings share no letters — use **Text states swap** |
| **Text states swap** | Short status/button label changes completely (`Saving` → `Saved`) | Vertical `4px` slide + `2px` blur (`150ms`, `--ease-in-out`) | Force reflow (`void el.offsetWidth`) before replaying |
| **Text swap soft** | Multiple KPI/table/label values change together on filter switch | Simultaneous in-place cross-blur with zero X/Y travel | Prevents chaotic multi-directional motion across dashboards |
| **Texts reveal** | Stacked hero/onboarding/empty-state lines enter | Staggered `40ms` rise (`12px`) + `3px` blur (`500ms`); quiet fade out | Cap total stagger `<300ms`; skip on static tags or repeat visits |
| **Number pop-in** | Hero counter or live score updates prominently | Changed digits roll on 3D drum (`600ms` spring, `40ms` stagger, `0.52em` travel, `max(0.067em, 0.171em - 2.1px)` blur) | Pair with `tabular-nums`; animate only digits that changed |
| **Number subtle change** | Frequent numeric updates in dense dashboards/tables | Changed digits cross-fade in place with minimal blur (`tabular-nums`) | Prefer over **Number pop-in** whenever values tick often |
| **Spinning counter** | Milestone/odometer metric reveal | Vertical 0–9 digit reels with motion blur | Avoid for high-frequency live data (causes visual fatigue) |
| **Donut / ring chart** | Proportional breakdown updating across filters | Even gap geometry + small rounded caps; segments morph smoothly to new arc lengths | Keep labels outside or stably positioned so percentages do not collide |

### 4. Lists, Collections & Direct Manipulation

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **List row enter & exit** | Dynamic rows added to or deleted from a list | `grid-template-rows: 0fr → 1fr` (`250ms` in + brief subtle highlight flash; exit fades/lifts `4px` in `150ms`, then folds slot in `200ms`) | Keep padding on inner row wrapper, not the collapsing grid track |
| **Chip add & remove** | Inline tag/filter chips added or dismissed | Left-aligned single row; measured wrapper width opens/collapses (`180–200ms`) while chip fades, scales (`0.9`), blurs (`3px`) | Never center-align a mutating chip row (causes every sibling to jitter left/right) |
| **Table sort reorder** | Clicking a column header reorders visible rows | FLIP glide (`300ms`, `--ease-smooth-out`) + sort arrow turn (`200ms`) | Only FLIP rows within the viewport; skip for virtualized or >50-row tables |
| **To-do reorder** | Dragging a row vertically to reorder a list | Lifted row scales `1.02` + `0.6deg` tilt (`180ms`); passed siblings slide aside (`220ms`); drop needs zero reorder animation | Drop transition on dragged row while pointer moves so tracking is 1:1 |
| **Drag & drop with physics** | Free-form cards/tiles dragged across targets | Velocity-smoothed momentum, subtle tilt proportional to horizontal speed, soft boundary spring-back | Always provide keyboard reorder fallback |

### 5. Feedback, Status & Loading

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Tooltip open / close** | Hover/focus hint over an icon or truncated label | Warm-up delay on first hover (`80ms` compact / `400–700ms` rich), `0ms` across siblings; fade + `scale(0.98)` (`150ms`, `--ease-out`), instant out | Keep tooltip open if pointer enters interactive content; never duplicate visible labels |
| **Toast open / close** | Single transient confirmation or status notice | Rises from edge with opacity + cross-blur (`400ms` in / `350ms` out) | Prefer inline feedback next to the control for routine saves |
| **Banner stacking** | Multiple overlapping toasts/banners | Newest rises in; older banners recede by scale (`-0.06`), opacity (`-0.4`), and `1–2px` blur; hover fans stack open with `8px` gap | Pause auto-dismiss timers while hovered or focused |
| **Notification badge** | Unread dot or count appears on an icon/trigger | Diagonal slide (`8px`) + bounce scale (`500ms`, `--ease-bounce`) on the dot; quick shrink (`180ms`) on clear | Animate the badge dot itself, never the parent trigger |
| **Icon swap** | Two icons swap in one slot (menu ↔ close, mute ↔ unmute) | Cross-fade + `scale(0.25 → 1)` + `2px` blur (`250ms`, `--ease-in-out`) | Keep both SVGs overlaid in an identical fixed-size box |
| **Icon morph** | Two related icons morph continuous strokes/geometry | Interpolate matching SVG paths (`250ms`, `--ease-smooth-out`) | Ensure identical path commands/point counts or use JS/WAAPI; do not rely on Chromium-only CSS `d:` |
| **Success check** | Action completed confirmation (save, payment, upload) | Parallel fade + rotate + Y-bob + `stroke-dashoffset` draw (`500ms`, `8px` blur); exit uses only fade + blur + undraw | Compute `path.getTotalLength() + 1` dynamically; pair with **Icon swap** if replacing a spinner |
| **Spinner** | Short indeterminate wait in a small control/row | Linear `700ms` rotation (`pathLength="100"`, ~28% arc); wrapper enters `150ms` (`scale(0.8)`), exits `100ms` | Pair with `300ms` delay + `500ms` minimum dwell to prevent flashes |
| **Spinner-to-check morph** | Loading ring resolves directly into a completed check | Ring closes smoothly into the check circle and draws the tick in one continuous beat | Ideal for single-step agent tool completions and payment confirms |
| **Progress bar** | Known-progress upload/export or indeterminate bar | Determinate uses `scaleX` from left (`400ms`, `--ease-smooth-out`); indeterminate sweeps `40%` bar (`1400ms`, `ease-in-out`) | Snap `.is-reset` to `0` instantly instead of animating backwards |
| **Skeleton loader & reveal** | Content with known shape loading from network | Linear pulse placeholder, then cross-fade + `2px` blur (`400ms`) into real content | Match skeleton geometry to final content; skip skeleton if cached/instant; tune dark-mode skeleton tint (`rgba(255,255,255,0.08)`) |

### 6. AI & Streaming Interfaces

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Shimmer text** | Single "Thinking..." / "Working..." status line | Pure CSS linear highlight gradient sweeping across muted text on a loop | Re-pitch base/highlight contrast in dark mode so sweep remains legible |
| **Organic shimmer** | Larger AI surface or card computing in background | Soft multi-stop organic light drift across surface | Keep contrast subtle; never distract from readable prose |
| **Thinking states** | Agent cycles through named steps (`Reading` → `Planning`) | Combine **Shimmer text** while holding with **Text states swap** on step transition | Keep status rows single-line and compact; collapse raw tool traces by default |
| **Reasoning stream** | Compact live preview of agent reasoning | Clipped viewport smoothly steps transcript upward two lines at a time | Allow user to expand/pause; avoid auto-scrolling if user scrolled up |
| **Streaming text** | LLM tokens arriving incrementally | Resolve incoming words through a soft short cross-blur (`opacity 0 → 1`, `blur(2px) → 0`) | Keep per-word fade ultra-short so fast streams never lag behind tokens |
| **Matrix dot loader** | Compact, distinctive agent busy glyph | 4×4 grid of `2px` dots running scan, twinkle, orbit, or pulse choreography | Re-pitch dim base opacity for dark surfaces |
| **Image generation placeholder** | Visual asset generating progressively | Diffused shimmer/noise canvas resolving smoothly into crisp image on completion | Avoid abrupt pop-in once image finishes loading |

### 7. Expressive & Delight Effects (Use Sparingly)

Apply only on marketing surfaces, showcase cards, or rare celebratory moments —
never on dense functional app chrome.

| Pattern | Use when | Mechanism & target values | Watch out |
| --- | --- | --- | --- |
| **Avatar group hover** | Overlapping avatar/chip stack | Distance-falloff lift on hover (`--ease-smooth-out`), bouncy spring return (`--ease-bounce-strong`) on leave | Set `transition-timing-function` inline in JS before updating offsets so bounce applies only on `mouseleave` |
| **Card stack hover** | Deck of stacked preview cards | Cards fan out with subtle rotation/offset on hover and settle back cleanly | Never obscure faces or key labels inside cards |
| **3D hover tilt** | Showcase/membership/product card | Subtle 3D tilt toward pointer + cursor-tracked specular glare | Bind `pointermove` on the flat outer wrapper, never the tilting inner card (prevents edge-flicker) |
| **Image open tilt** | Media thumbnail expands into detail view | Shared-element scale/tilt settle into lightbox/detail view | Collapse to clean fade under `prefers-reduced-motion` |
| **Gooey trigger menu** | Playful radial/stacked action button expansion | SVG metaball blur+contrast filter bridges trigger and spawned items | Keep text/icons outside the gooey alpha-threshold filter so edges stay razor-sharp |
| **Confetti burst** | Rare major milestone (onboarding finished, first launch) | Short outward particle burst with gravity decay | One-shot only; never trigger on routine saves |
| **Smoky delete dissolve** | Destructive/permanent removal with dramatic confirmation | Item dissolves into upward/outward soft particles before slot collapses | Only after explicit confirmation; never delay actual delete state |
| **Highlight / gradient CTA** | Single hero upgrade or primary marketing CTA | Subtle animated border sheen or gradient drift on hover/idle | One per screen max; disable continuous loop in reduced-motion |

## Implementation Pitfalls

Check these before shipping or approving a PR:

1. **Missing `.is-closing` cleanup**: overlays with distinct open/close scales
   must remove `.is-closing` after the close duration, or the next open starts
   from the closing scale.
2. **Missing reflow before replay**: text swaps, number pop-ins, shakes, and
   check replays need `void el.offsetWidth` between removing and re-adding the
   trigger class/attribute.
3. **Padding on `0fr` grid tracks**: in accordions and collapsing list rows,
   put padding on the inner child, never the grid track itself, or a strip
   remains visible when closed.
4. **Chromium-only SVG `d:` path animation**: flip chevrons with `transform: scaleY(-1)`
   plus `vector-effect: non-scaling-stroke` so Safari and Firefox animate too.
5. **First-paint pill jump**: sliding tabs and pagination indicators must write
   their initial (and resize) `transform` + `width` with `transition: none`,
   force reflow, then restore transitions.
6. **Tilting element listening to its own `pointermove`**: always track pointer
   coordinates on a stationary outer wrapper so rotated corners do not slip out
   from under the cursor.
7. **Single-theme blend modes & tints**: light-mode `mix-blend-mode: multiply`
   streaks and light grey skeletons vanish in dark mode; explicitly define dark
   overrides (`screen` blend, higher glow opacity, translucent white skeleton).
8. **Coupled error and shake states**: keep `.is-error` (persistent styling)
   and `.is-shaking` (replayable keyframes) separate so repeated invalid submits
   replay cleanly without flickering the border/message.
