# Lumen AI · Generative UI Assistant — Design Notes

Original UI concept extending this showcase. Lumen is an AI assistant that replies
with **structured, actionable cards** (generative UI) instead of plain paragraphs:
a plan becomes a priced itinerary card, a comparison becomes a table, and every
factual claim carries a tappable source citation. Product name, copy, prices and
data on the board are illustrative concept content.

Board: [`assets/ai-assistant-board.svg`](../assets/ai-assistant-board.svg) ·
Tokens and component specs: [`examples/ai-assistant-components.json`](../examples/ai-assistant-components.json) ·
Standalone preview: [`examples/ai-assistant-components.html`](../examples/ai-assistant-components.html)

## Why this direction

- **Generative / streaming UI** is the current pattern in assistant products: the
  model streams typed components (card, table, chart, form) that render natively,
  so answers are scannable and actions (Save, Refine, Book) sit inside the answer.
- **Citations as UI, not footnotes.** Trust is designed in: source cards, a
  confidence chip, and an explicit "could not verify" warning state.
- **Accessibility as a feature screen**, not a footnote: large text, high
  contrast, reduced motion, captions and haptics are first-class settings.

## Screens

| # | Screen | What it does |
|---|---|---|
| 1 | Chat home | Greeting, gradient ask hero, four prompt-starter cards (plan, compare, draft, explain), recent threads, composer with voice and send |
| 2 | Generative card result | User prompt bubble, streaming indicator, itinerary card with priced rows, spend-by-day bars, Save / Refine actions, honesty caption |
| 3 | Source citations | Answer with inline `[1] [2]` markers, confidence chip, numbered source cards with domain and freshness, unverified-price warning |
| 4 | Voice input | Listening state, live waveform, editable live transcript, language / captions / noise-filter chips, understood-intent card, Cancel / Send / Pause |
| 5 | Settings / accessibility | Large text, high contrast, reduce motion, captions, haptics toggles; text-size slider with live preview; WCAG target note |

## Palette

| Token | Hex | Role |
|---|---|---|
| Primary violet | `#6D4AFF` | Actions, active states, brand, user bubble |
| Teal | `#0B8F84` | Streaming, success, citations, secondary data |
| Ink | `#191430` | Headlines and body text |
| Muted | `#5B5675` | Secondary text, captions |
| Background | `#F7F7FC` | App surface |
| Soft violet | `#EFEBFF` | Icon wells, chips, selected states |
| Soft teal | `#E6F7F4` | Success and source surfaces |
| Amber | `#FFC857` | Small highlights only |
| Warning surface | `#FFF8E6` with `#7A5A00` text | Unverified-content warning |
| Danger | `#B3261E` | Listening indicator, cancel |
| Hairline | `#E4E1F2` | Card borders |

Hero surfaces use a violet-to-teal gradient (`#6D4AFF` → `#0B8F84`); white cards
sit on the soft background so generated cards read as objects, not chat text.

## Typography

Typeface: Inter throughout, tabular figures for prices and times.

| Role | Size | Weight | Use |
|---|---|---|---|
| Screen title | 20px | 800 | Settings, section heroes |
| Card title | 15–17px | 800 | Generated card headers |
| Body / answer | 13–15px | 500–700 | Chat, transcript, answer text |
| Row title | 12.5px | 700 | Itinerary and source rows |
| Caption | 10.5–11.5px | 500–600 | Metadata, honesty notes, timestamps |
| Micro label | 11px, letter-spaced | 800 | Eyebrows: START WITH, SOURCES, TEXT SIZE |

Line height 1.45–1.6 for answer text; never below 1.35 anywhere.

## Spacing and shape

- Page padding 20px inside the phone frame (24px at production width).
- Card radius 18–24px; inset panels 16px; chips full pill; composer pill.
- Section gap 24–26px; card internal padding 16–20px.
- Primary button 46–52px tall, 16px radius, one per screen.
- Touch targets minimum 44 × 44pt, including citation markers (padded hit area).

## Component inventory

| Component | Variants / states | Notes |
|---|---|---|
| Composer | idle, typing, voice-active | Voice and send are separate 44pt targets |
| Prompt starter card | plan, compare, draft, explain | Icon well + title + one-line promise |
| User bubble | text, voice transcript | Primary violet, white text |
| Streaming indicator | dots + label | Label names what is streaming ("card components") |
| Generated card | itinerary, table, chart, form | Typed schema; header, rows, one primary action |
| Price row | numbered, priced | Price always visible before commitment |
| Mini bar chart | two-series | Units labelled, single insight highlighted |
| Citation marker | `[n]` inline | Tappable; scrolls to matching source card |
| Source card | official, editorial | Domain, title, freshness, external-link affordance |
| Confidence chip | high / medium / low | Never shown without sources behind it |
| Warning banner | unverified, stale price | Plain language, no alarm colour overload |
| Waveform | listening, paused | Decorative for screen readers; transcript is the content |
| Transcript | live, editable | Tap a word to correct before sending |
| Toggle row | on, off | Label + description + switch, whole row tappable |
| Text-size slider | 85–130% | Live preview line under the control |

## User flows

```mermaid
flowchart TD
    A[Chat home] -->|type or tap starter| B[Prompt sent]
    A -->|tap mic| V[Voice input: live transcript]
    V -->|Send| B
    V -->|Cancel| A
    B --> C[Streaming indicator]
    C --> D[Generative card result]
    D -->|Refine| B
    D -->|Save plan| E[Saved thread]
    D -->|tap citation marker| F[Source citations]
    F -->|open source| G[External source]
    F -->|Ask a follow-up| B
    A --> H[Settings / accessibility]
    H -->|large text, contrast, motion| A
```

```mermaid
sequenceDiagram
    participant U as User
    participant App as Lumen app
    participant Model as Assistant service
    U->>App: "Plan a calm 2-day Lisbon trip under €400"
    App->>Model: prompt + accessibility prefs
    Model-->>App: stream: card header
    Model-->>App: stream: priced rows + sources
    App-->>U: card renders progressively, actions disabled until complete
    U->>App: tap [1]
    App-->>U: source card highlighted, freshness shown
```

## Accessibility (WCAG 2.2 AA target)

- **Contrast:** body ink `#191430` on `#F7F7FC` and white on `#6D4AFF` both exceed
  4.5:1; muted `#5B5675` is used only at caption sizes on light surfaces and also
  passes 4.5:1. Warning text `#7A5A00` on `#FFF8E6` passes 4.5:1.
- **Targets:** minimum 44 × 44pt; citation markers get padded hit areas.
- **Streaming:** progress is announced politely (`aria-live="polite"` equivalent),
  never assertively; the card is announced once when complete, not per token.
- **Motion:** Reduce motion replaces card bounce/streaming shimmer with a calm
  fade; waveform animation stops, transcript remains.
- **Text scaling:** layout supports 85–130% text without clipping; cards reflow
  rows instead of truncating prices.
- **Voice:** captions on by default; transcript is editable before sending;
  intent ("Understood as…") is shown so mishearing is catchable.
- **Focus order:** header → answer → citations in reading order → actions;
  every icon-only control has a text label for screen readers.
- **Colour independence:** confidence and warning states pair colour with an
  icon and words, never colour alone.

## Build handoff notes

- Generated cards map to a typed schema (`card.type`, `rows[]`, `sources[]`,
  `actions[]`); see `examples/ai-assistant-components.json` for tokens and a
  sample card payload that matches screen 2.
- Flutter-ready: tokens mirror Material 3 colour roles (primary, surface,
  on-surface, outline) so the board can be rebuilt as widgets directly.
- Honesty caption ("Generated card · check prices before booking") is part of
  the card component, not optional copy.
