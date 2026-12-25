# Aurora Glass · Liquid Glass Wellness Banking — Design Notes

Original UI concept extending this showcase. Aurora Glass is a calm, wellness
first banking app built on a **liquid glass** material: translucent layered
cards float over a living aurora gradient, so money feels light instead of
heavy. Product name, copy, names and amounts on the board are illustrative
concept content.

Board: [`assets/aurora-glass-board.svg`](../assets/aurora-glass-board.svg) ·
Tokens: [`examples/aurora-glass-tokens.json`](../examples/aurora-glass-tokens.json) ·
Standalone preview: [`examples/aurora-glass-components.html`](../examples/aurora-glass-components.html)

## Why this direction

- **Liquid glass is the defining mobile UI trend of late 2026**: glassmorphism
  matured from flat frosted panels into refractive, shader blurred surfaces
  with bright edge highlights, layered depth and content that tints the glass
  beneath it. Flutter teams are rebuilding this material with `BackdropFilter`,
  custom shaders and layered translucency.
- **Wellness banking** pairs naturally with the material: a soft aurora
  backdrop, a budget ring that says "on track" instead of shouting, and
  insights written as calm sentences rather than red warnings.
- **Accessible glass is the differentiator.** Most glass demos ignore contrast
  over blur. Aurora treats reduce transparency, large text and high contrast
  as a first class screen, with a designed solid fallback, not an afterthought.

## Screens

| # | Screen | What it does |
|---|---|---|
| 1 | Home dashboard | Glass balance card with month change chip, December budget spending ring at 68 percent, four quick actions, recent activity row, glass bottom navigation |
| 2 | Card controls | Gradient glass card visual, freeze toggle, ATM / online / contactless limit sliders, online payments toggle |
| 3 | Insights | Category donut with legend, top category bars, weekly spending chart with the peak day highlighted, one calm written insight |
| 4 | Send money | Search, recent contacts with a selected ring, recipient card, large amount, fee and arrival note, glass amount keypad, gradient Continue |
| 5 | Settings / accessibility | Solid fallback preview, reduce transparency, large text, high contrast and reduce motion toggles, glass intensity slider from Clear to Frosted |

## User flows

```mermaid
flowchart TD
    A[Home dashboard] -->|Send quick action| D[Send money]
    D -->|choose contact| E[Amount keypad]
    E -->|Continue| F[Review and confirm]
    A -->|Card tab| B[Card controls]
    B -->|freeze toggle| G[Card frozen state]
    B -->|limit sliders| B
    A -->|Insights tab| C[Insights]
    C -->|tap category| H[Category detail]
    A -->|More tab| S[Settings / accessibility]
    S -->|reduce transparency on| I[Solid surface theme]
    S -->|glass intensity| A
```

## Liquid glass material rules

The material is defined once and reused on every surface, so screens read as
layers of the same glass rather than assorted transparent boxes.

| Property | Rule | Value |
|---|---|---|
| Backdrop blur | Always blur what is behind the surface; never fake it with flat alpha alone | 18 to 24 px sigma for cards, 12 px for chips and navigation |
| Saturation boost | Blurred colour is saturated so the aurora glows through instead of turning grey | 140 to 160 percent |
| Fill | White at low opacity over the blurred backdrop | 13 to 18 percent for cards, 20 to 22 percent for chips and selected states |
| Edge highlight | A 1 to 1.5 px brighter line along the top edge sells the liquid rim | White at 70 to 80 percent opacity |
| Border | Hairline full perimeter stroke to separate glass from busy backdrops | White at 35 to 45 percent opacity |
| Shadow | Soft, deep indigo shadow below the surface, never pure black | `#0A0C2E` at 28 percent, offset 6 px, blur 24 px |
| Radius | Large, continuous corners; glass looks wrong with small radii | 22 to 26 px cards, full pill chips and navigation |
| Layering | Maximum two glass layers over the backdrop; a third layer turns to mud | Backdrop, then card, then chip or control |
| Text on glass | White text only on glass over the dark indigo end of the backdrop | See accessibility rules below |

Backdrop composition matters as much as the glass itself: deep indigo at the
top, teal and aurora green ribbons through the middle, violet and sky blobs
low. Bright ribbon areas sit behind decoration, while text heavy cards sit
over the calmer indigo zones so contrast stays predictable.

## Palette

| Token | Hex | Role |
|---|---|---|
| Deep indigo | `#1B1F4B` | Backdrop base, solid fallback surface |
| Indigo | `#23265D` | Backdrop gradient, fallback cards |
| Violet | `#7C5CFC` | Brand, card gradient start, avatars, chart series |
| Sky | `#4CC9F0` | Chart series, freeze icon, highlights |
| Teal | `#0FB5A8` | Primary actions, card gradient end |
| Aurora green | `#2EE6A8` | Positive states, toggles on, ring, peak bar |
| Amber | `#FFC857` | One chart series and small highlights only |
| Text on glass | `#FFFFFF` | Headlines, amounts, primary labels |
| Muted on glass | `#C7CBE8` | Secondary labels, captions, metadata |
| Glass fill | `#FFFFFF` at 13 to 22 percent | Translucent surfaces |
| Glass edge | `#FFFFFF` at 70 to 80 percent | Top edge highlight |

Signature gradients: aurora backdrop `#23265D` to `#173B6E` to `#0C5A5E`;
card `#7C5CFC` to `#3E7BFA` to `#0FB5A8`; primary button `#2EE6A8` to
`#0FB5A8` with deep teal text `#063B33`; spending ring `#2EE6A8` to `#4CC9F0`.

## Typography

Typeface: Inter throughout, tabular figures for every amount so digits align
in rows, sliders and the keypad.

| Role | Size | Weight | Use |
|---|---|---|---|
| Balance / amount | 30 to 36 px | 800 | Balance hero, send amount |
| Screen title | 22 px | 800 | Card, Insights, Send money, Settings |
| Card title | 13.5 to 14 px | 800 | Budget, freeze, toggle rows |
| Body / row title | 12.5 to 13.5 px | 700 | Activity, contacts, limits |
| Caption | 10.5 to 12 px | 600 | Metadata, fees, helper text |
| Micro label | 10.5 px, letter spaced | 800 | TOTAL BALANCE, LIMITS, THIS WEEK |

## Spacing and shape

- Page padding 20 px inside the phone frame (24 px at production width).
- Card radius 22 to 26 px; inset rows 18 to 20 px; chips and bottom
  navigation full pill; keypad keys 14 px.
- Section gap 14 to 16 px between glass layers; card internal padding 18 px.
- Primary button 52 px tall, 18 px radius, one per screen.
- Touch targets minimum 44 by 44 pt, including keypad keys, sliders and
  toggle rows (the whole row is tappable).

## Component inventory

| Component | Variants / states | Notes |
|---|---|---|
| Glass card | balance, budget, list, insight | Blur, fill, edge highlight and shadow from the material rules |
| Spending ring | on track, near limit, over | Gradient arc, percent in the centre, state chip beside it |
| Quick action | send, top up, pay, more | Glass circle, icon plus label, 52 px target |
| Glass card visual | active, frozen | Gradient with wave sheen, chip, masked number |
| Freeze toggle row | frozen, active | Icon well, label, description, switch |
| Limit slider | ATM, online, contactless | Value always written beside the label, never slider only |
| Category donut | four series | Centre total, legend with percent, colour plus words |
| Category bars | ranked | Value at the end of each bar |
| Weekly chart | seven days | Peak day in aurora green, average written in the header |
| Contact avatar | selected, idle | Selected ring in aurora green plus name label |
| Amount keypad | digits, decimal, delete | Glass keys, amount and fee update live |
| Toggle row | on, off | Whole row tappable, description explains the effect |
| Glass intensity slider | clear to frosted | Live preview card above the control |
| Glass bottom navigation | four tabs | Active tab on a brighter glass pill |

## Flutter implementation notes

- **Glass surface widget**: one reusable `AuroraGlass` widget wraps
  `ClipRRect` (radius token), `BackdropFilter` with
  `ImageFilter.blur(sigmaX: 20, sigmaY: 20)`, a white fill at the token
  opacity, a hairline border and a top edge highlight painted with a
  `CustomPainter` or a 1.5 px gradient strip. Every card, chip and the
  bottom navigation use this widget, so the material stays consistent.
- **Saturation**: compose the blur with a colour filter matrix that lifts
  saturation to about 150 percent, matching the material rule; without it
  the aurora turns grey behind the glass.
- **Backdrop**: the aurora gradient plus soft radial blobs are painted once
  behind the scaffold (a `CustomPainter` or stacked `RadialGradient`
  containers). Animating blob positions slowly gives the liquid feel;
  respect reduce motion by freezing the backdrop.
- **Spending ring and donut**: `CustomPainter` arcs with round caps and a
  sweep gradient for the ring; donut segments are arcs with a small gap
  angle between series. Animate with a single `AnimationController` and
  `Tween`, disabled under reduce motion.
- **Shader upgrade path**: for refraction at card edges, a fragment shader
  (`.frag` via `FragmentProgram`) can offset the backdrop sample near the
  rim. Keep the `BackdropFilter` version as the fallback for lower end
  devices and when reduce transparency is on.
- **Performance**: blur is the expensive part. Limit simultaneous blurred
  surfaces per screen, use `RepaintBoundary` around static glass, and avoid
  blurring over scrolling lists where a solid tinted surface reads just as
  well.
- **Tokens**: colours, glass opacity and blur, radii, spacing, type scale
  and shadows live in
  [`examples/aurora-glass-tokens.json`](../examples/aurora-glass-tokens.json)
  and map directly to a Flutter `ThemeExtension`.

## Motion

| Moment | Motion | Duration |
|---|---|---|
| Screen enter | Glass cards rise 12 px and fade in, 40 ms stagger | 320 ms, ease out cubic |
| Tab change | Active pill slides between tabs | 240 ms, ease in out |
| Toggle | Thumb slides, track colour cross fades | 180 ms |
| Ring and donut | Arc sweeps from zero to value once | 700 ms, ease out |
| Keypad press | Key brightens and scales to 0.97 | 90 ms |
| Backdrop | Aurora blobs drift slowly, never behind text in motion | 18 s loop |
| Reduce motion on | All of the above become a single calm fade; backdrop freezes | 120 ms fade |

## Accessibility (WCAG 2.2 AA target)

Glass UI fails accessibility when text sits over unpredictable blurred
colour. Aurora designs against that from the start:

- **Contrast over blur**: white text is only placed on glass over the dark
  indigo backdrop zones. White on the indigo base `#1B1F4B` exceeds 12:1;
  muted `#C7CBE8` on the same base exceeds 7:1. Bright aurora ribbons are
  kept behind decoration, not behind body text, and the glass fill plus
  hairline border further stabilise the surface.
- **Reduce transparency fallback**: one toggle swaps every glass surface for
  solid indigo `#23265D` with the same layout, radius and edge highlight.
  The settings screen previews this state live, so users see the result
  before committing. The app also honours the operating system reduce
  transparency setting on first launch.
- **Glass intensity slider**: users who keep transparency can still choose
  how frosted it is, from Clear to Frosted, with the preview updating live.
- **Large text**: layout supports 85 to 130 percent text scaling; amounts
  and labels reflow instead of truncating, and toggle rows grow vertically.
- **High contrast**: bolder text weights, stronger borders and brighter
  muted text, combinable with the solid fallback.
- **Targets**: minimum 44 by 44 pt everywhere, including keypad keys,
  sliders (with a padded hit area) and toggle rows.
- **Colour independence**: budget state, frozen state, selected contact and
  chart series always pair colour with words, icons or position, never
  colour alone. Slider values are written as text beside each label.
- **Screen readers**: the ring and donut expose a text summary ("December
  budget, 68 percent spent, on track"); decorative aurora blobs are hidden
  from semantics; toggles announce name, description and state.
- **Motion**: reduce motion stops backdrop drift, shimmer and arc sweeps,
  leaving calm fades. Nothing flashes or auto plays with sound.

## Build handoff notes

- Board, tokens and preview describe the same five screens; amounts and
  names are illustrative and must be replaced with real account data.
- Start from the `AuroraGlass` widget and the token file, then build Home
  and Settings first: if the material and its solid fallback both work
  there, the remaining screens are composition.
- Test contrast on a real device over the brightest backdrop frame, not
  only on the static board, before shipping any glass surface.
