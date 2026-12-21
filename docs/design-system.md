# Design System

Tokens and component rules behind the UI/UX showcase concepts. Each concept keeps its own palette and mood, while spacing, radius, and component behaviour stay consistent so screens feel like one product family.

## Shared foundations

### Typography

| Role | Size | Weight | Use |
|---|---|---|---|
| Display | 27 to 29px mobile, 58px web | 800 | Onboarding and hero headlines |
| Screen title | 23 to 25px | 800 | Dashboard, list, and detail titles |
| Section heading | 16 to 17px | 800 | Card groups and chart titles |
| Body | 14 to 15px | 500 | Descriptions and supporting copy |
| Caption | 12 to 13px | 500 to 600 | Metadata, timestamps, chart labels |
| Micro label | 11 to 13px | 800, letter spaced | Eyebrows and category tags |

Typeface: Inter throughout, with tabular figures wherever money or time is shown.

### Spacing and shape

- Page padding: 24px on mobile screens.
- Card radius: 22 to 24px for content cards, 16 to 18px for inset panels, full pill for chips.
- Section gap: 26px. Card internal padding: 16 to 20px.
- Bottom navigation: four items, active item shown with a tinted pill behind the icon and a bold label.
- Primary button: 50 to 54px tall, 16px radius, one per screen.

### Component rules

- **Chips** filter or select; exactly one active chip per row, filled with the primary colour.
- **Cards** carry one idea each: image or chart, title, one line of metadata, one decision value such as price or rating.
- **Charts** always label their units and highlight a single insight value in the accent colour.
- **Prices and totals** are set bold and shown before any commitment action.
- **Icons** are simple geometric line icons at a consistent 2.4px stroke, never mixed with emoji.

## Concept palettes

### WorkNest · coworking booking

| Token | Hex | Role |
|---|---|---|
| Primary violet | `#7C5CFC` | Actions, active states, brand |
| Ink | `#241B3A` | Headlines and body text |
| Lavender mist | `#F1EDFF` | Soft surfaces and chips |
| Lilac | `#C9BFFF` | Illustration and chart support |
| Blush | `#F2B8C6` | Warm illustration accent |
| Sun | `#FFC857` | Small highlights only |
| Muted | `#7A7396` | Secondary text |

Mood: calm, creative, trustworthy. White cards on a lavender board backdrop.

### FinFlow · personal finance

| Token | Hex | Role |
|---|---|---|
| Navy | `#12355B` | Hero surfaces and headers |
| Teal | `#0FB5A8` | Primary actions and positive data |
| Ink | `#0B2239` | Text on light surfaces |
| Amber | `#FFC857` | Single highlighted data point |
| Coral | `#FF7A7A` | Alerts and overspend states |
| Soft surface | `#E7F5F4` | Icon wells and insight cards |
| Muted | `#5E7488` | Secondary text |

Mood: precise and reassuring. Dark hero, light working surfaces.

### Forkful · food delivery

| Token | Hex | Role |
|---|---|---|
| Flame orange | `#FF7A29` | Actions, prices, active states |
| Cocoa ink | `#2B1A12` | Headlines and body text |
| Cream | `#FFFBF5` | Page background |
| Peach surface | `#FFF0E2` | Search, stats, and steppers |
| Fresh green | `#3E9B4F` | Free delivery and success |
| Muted | `#93765F` | Secondary text |

Mood: warm and appetising. Dish artwork carries the colour; UI chrome stays quiet.

### Wanderstay · travel booking

| Token | Hex | Role |
|---|---|---|
| Forest green | `#1E7A4C` | Actions, prices, confirmation |
| Pine ink | `#14301F` | Headlines and body text |
| Cream | `#FBF7EC` | Page background |
| Sky | `#A8DADC` | Illustrated landscape base |
| Sand | `#E9C46A` | Warm landscape accent |
| Soft green | `#E7F3EA` | Date picker and guidance cards |
| Muted | `#6E8574` | Secondary text |

Mood: slow, natural, unhurried. Illustrated scenes replace photography.

### Studio North · portfolio website concept

| Token | Hex | Role |
|---|---|---|
| Near black | `#0D0D0F` | Page background |
| Panel | `#17171B` | Browser frame and cards |
| Signal orange | `#FF6B1A` | Brand, actions, highlighted plan |
| Warm white | `#F5F2EC` | Headlines |
| Stone grey | `#A8A29A` | Body and secondary text |
| Hairline | `#2A2A30` | Borders and dividers |

Mood: editorial and confident. Oversized type, generous black space, one accent colour.

### Flutter app screen boards

| App | Base | Primary | Accent |
|---|---|---|---|
| Study Planner | `#14101F` ink, `#211A33` surface | `#D9A441` gold | `#8B7CF0` violet, `#5FD3B3` mint |
| Expense Tracker | `#0E1A17` ink, `#18302A` surface | `#2FBF8F` emerald | `#D9A441` gold, `#6EC3F4` sky |

Both apps share the same dark design language: gradient hero, progress ring, stat cards, hand painted charts, and a four item bottom navigation.

## Presentation boards

- Mobile concepts are presented as three phone screens on a soft tinted backdrop at 1400 by 900.
- The website concept is presented in a browser frame at 1600 by 1200.
- Boards are vector SVG with real text, so they stay crisp at any size and remain editable.
