# UX Wireframe Blueprints
## Workspace Booking Platform — Egypt

**Version:** 1.0  
**Status:** Draft — Pending Review  
**Phase:** UX Design — Low-Fidelity Wireframes  
**Follows:** PRD v1.0 · Design System v1.0

> Wireframes are annotated layout blueprints. All dimensions, colors, and components reference the Design System. ASCII diagrams represent structural layout only — not visual design.

---

## Table of Contents

1. [Homepage — Desktop + Mobile](#1-homepage)
2. [Browse / Discovery](#2-browse--discovery)
3. [Space Detail Page](#3-space-detail-page) ← Primary Conversion Screen
4. [Booking Flow](#4-booking-flow)
5. [Saved Spaces](#5-saved-spaces)
6. [Host Dashboard](#6-host-dashboard)
7. [Host Listing Builder](#7-host-listing-builder)
8. [Admin Approval Queue](#8-admin-approval-queue)

---

## 1. Homepage

### Purpose
First impression and mood-based entry point. Communicates platform personality, filters the feed by work mode, and drives users toward discovery without leading with a booking interface.

---

### 1.1 Desktop Layout

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER                                                              ║
║  [Logo]  Browse Spaces   List Your Space        [Login] [Sign Up ▶] ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  HERO SECTION  (full-width, warm background image / gradient)        ║
║                                                                      ║
║        Find your workspace,                                          ║
║        not just a desk.          ← text-display-xl, Playfair        ║
║                                                                      ║
║        Discover Cairo's coworking spaces, cafés, rooftops,          ║
║        and creative hubs — matched to how you work.                 ║
║                       ← text-body-lg, neutral                       ║
║                                                                      ║
║  ┌─────────────────────────────────────────────────────────────┐    ║
║  │  MOOD SELECTOR  (4 cards, horizontal row)                   │    ║
║  │                                                             │    ║
║  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │    ║
║  │  │    🧠    │ │    🎨    │ │    👥    │ │    ☕    │      │    ║
║  │  │  Deep    │ │Creative  │ │  Team    │ │  Just    │      │    ║
║  │  │  Focus   │ │  Flow    │ │ Session  │ │Browsing  │      │    ║
║  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │    ║
║  └─────────────────────────────────────────────────────────────┘    ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  FEATURED SPACES  (curated, editorial)                               ║
║  "Popular this week in Cairo"                                        ║
║                                                                      ║
║  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 ║
║  │  [Photo]  ♡ │  │  [Photo]  ♡ │  │  [Photo]  ♡ │                 ║
║  │  Maadi      │  │  Zamalek    │  │  Heliopolis │                 ║
║  │  Space Name │  │  Space Name │  │  Space Name │                 ║
║  │  "One-liner"│  │  "One-liner"│  │  "One-liner"│                 ║
║  │  [Q][C][☕] │  │  [F][Q][🌿] │  │  [Q][☕][⚡] │                 ║
║  │  80 EGP/hr  │  │ 120 EGP/hr  │  │  60 EGP/hr  │                 ║
║  └─────────────┘  └─────────────┘  └─────────────┘                 ║
║                                                                      ║
║                      [Browse All Spaces →]                          ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  BROWSE BY AREA  (horizontal scrolling area pills)                   ║
║  "Explore by neighborhood"                                           ║
║                                                                      ║
║  [Maadi] [Zamalek] [Heliopolis] [Downtown] [New Cairo] [Dokki] →   ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  VALUE PROPOSITION STRIP  (3 columns, icons + text)                 ║
║                                                                      ║
║  [🗺 Icon]           [✓ Icon]           [📅 Icon]                   ║
║  Find by vibe,       Honest profiles,   Book with                   ║
║  not just type       not just ratings   confidence                  ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  HOST CTA STRIP  (warm background)                                   ║
║  "Own a creative space in Cairo?"                                    ║
║  "Get discovered by Egypt's freelance community."                    ║
║                      [List Your Space →]                            ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║  FOOTER                                                              ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### 1.2 Mobile Layout (375px)

```
╔═══════════════════════════╗
║  HEADER                   ║
║  [Logo]          [☰ Menu] ║
╠═══════════════════════════╣
║                           ║
║  HERO  (full-width image) ║
║                           ║
║  Find your workspace,     ║
║  not just a desk.         ║
║  ← text-display-xl scaled ║
║                           ║
║  [Subtext — 2 lines]      ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  MOOD SELECTOR            ║
║  (2×2 grid)               ║
║                           ║
║  ┌──────────┐ ┌──────────┐║
║  │    🧠    │ │    🎨    │║
║  │  Deep    │ │Creative  │║
║  │  Focus   │ │  Flow    │║
║  └──────────┘ └──────────┘║
║  ┌──────────┐ ┌──────────┐║
║  │    👥    │ │    ☕    │║
║  │  Team    │ │  Just    │║
║  │ Session  │ │Browsing  │║
║  └──────────┘ └──────────┘║
║                           ║
╠═══════════════════════════╣
║                           ║
║  FEATURED SPACES          ║
║  "Popular this week"      ║
║                           ║
║  ← Horizontal scroll →   ║
║  ┌────────┐ ┌────────┐    ║
║  │[Photo]♡│ │[Photo]♡│ …  ║
║  │ Name   │ │ Name   │    ║
║  │tags/pr │ │tags/pr │    ║
║  └────────┘ └────────┘    ║
║                           ║
║  [Browse All Spaces →]    ║
║                           ║
╠═══════════════════════════╣
║  BROWSE BY AREA           ║
║  ← [Maadi][Zamalek]… →   ║
╠═══════════════════════════╣
║  VALUE PROPS (stacked)    ║
╠═══════════════════════════╣
║  HOST CTA STRIP           ║
╠═══════════════════════════╣
║  FOOTER (condensed)       ║
╠═══════════════════════════╣
║  BOTTOM TAB BAR           ║
║  [🏠][🔍][♡][📋][👤]      ║
╚═══════════════════════════╝
```

---

### Content Hierarchy
1. Platform promise (headline)
2. Mood selector (primary action)
3. Featured spaces (social proof + discovery)
4. Area navigation (geographic entry)
5. Value proposition (trust building)
6. Host CTA (supply acquisition)

### Primary Actions
- Select a mood → filtered Browse page
- Click space card → Space Detail
- Click area pill → filtered Browse page
- "Browse All Spaces" → Browse page
- "List Your Space" → Host Landing

### Empty States
Not applicable — homepage always has content. If featured spaces fail to load, show skeleton cards. Never show a blank section.

### Loading State
Skeleton cards for the Featured Spaces section. Mood selector and hero load immediately (static content).

### Error State
If featured spaces API fails, the section is hidden and the mood selector and area pills remain functional. Never show an error message on the homepage hero.

### Key Micro-Interactions
- Mood card: hover lift (desktop), pressed state (mobile). Selected state persists with filled border in `color-primary`.
- Space card: hover shadow elevation + subtle vertical lift.
- Area pill: active fill slides in from center outward.
- "Browse All Spaces" arrow animates right on hover.

---

## 2. Browse / Discovery

### Purpose
The primary exploration surface. Allows users to scan all spaces, apply filters, and select a space to investigate further. The design prioritizes scannability over density.

---

### 2.1 Desktop Layout

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER (sticky)                                                     ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  PAGE HEADER                                                         ║
║  Spaces in Cairo                    [Search 🔍] [Filters ⚙ (2)]    ║
║  124 spaces · Quiet · Maadi  ← active filter chips with [×]         ║
║                                                                      ║
╠══════════════╦═══════════════════════════════════════════════════════╣
║              ║                                                       ║
║  FILTER      ║  RESULTS GRID  (3 columns desktop)                   ║
║  SIDEBAR     ║                                                       ║
║  (240px)     ║  ┌───────────┐ ┌───────────┐ ┌───────────┐         ║
║              ║  │ Card 1  ♡ │ │ Card 2  ♡ │ │ Card 3  ♡ │         ║
║  Area        ║  └───────────┘ └───────────┘ └───────────┘         ║
║  ○ All       ║  ┌───────────┐ ┌───────────┐ ┌───────────┐         ║
║  ● Maadi     ║  │ Card 4  ♡ │ │ Card 5  ♡ │ │ Card 6  ♡ │         ║
║  ○ Zamalek   ║  └───────────┘ └───────────┘ └───────────┘         ║
║  ○ ...       ║                                                       ║
║              ║  [Load more spaces ↓]                                ║
║  Vibe        ║  (infinite scroll or pagination)                      ║
║  □ Quiet     ║                                                       ║
║  □ Creative  ║                                                       ║
║  □ Social    ║                                                       ║
║              ║                                                       ║
║  Space Type  ║                                                       ║
║  □ Coworking ║                                                       ║
║  □ Café      ║                                                       ║
║  □ Library   ║                                                       ║
║  □ Rooftop   ║                                                       ║
║  □ Creative  ║                                                       ║
║              ║                                                       ║
║  Amenities   ║                                                       ║
║  □ WiFi      ║                                                       ║
║  □ Outlets   ║                                                       ║
║  □ AC        ║                                                       ║
║  □ Coffee    ║                                                       ║
║  □ Outdoor   ║                                                       ║
║              ║                                                       ║
║  Price/hr    ║                                                       ║
║  [——●——————] ║                                                       ║
║  0 – 300 EGP ║                                                       ║
║              ║                                                       ║
║  [Clear All] ║                                                       ║
╚══════════════╩═══════════════════════════════════════════════════════╝
```

---

### 2.2 Mobile Layout

```
╔═══════════════════════════╗
║  HEADER (sticky)          ║
╠═══════════════════════════╣
║  Spaces in Cairo          ║
║  [🔍 Search bar]          ║
║  [Filters ⚙] [Quiet ×]   ║
║  ← filter chips scroll →  ║
║  "48 spaces"              ║
╠═══════════════════════════╣
║                           ║
║  RESULTS  (1 column)      ║
║                           ║
║  ┌───────────────────────┐║
║  │  [Photo full-width] ♡ │║
║  │  Area         Price   │║
║  │  Space Name           │║
║  │  "One-liner desc."    │║
║  │  [Tag] [Tag] [Tag]    │║
║  └───────────────────────┘║
║                           ║
║  ┌───────────────────────┐║
║  │  [Photo full-width] ♡ │║
║  │  ...                  │║
║  └───────────────────────┘║
║                           ║
║  [Load more ↓]            ║
╠═══════════════════════════╣
║  BOTTOM TAB BAR           ║
╚═══════════════════════════╝
```

**Filter drawer (mobile):** Full-screen bottom sheet slides up when "Filters" is tapped. Same filter groups as desktop sidebar. "Show X spaces" sticky CTA at bottom of drawer.

---

### Layout Structure
- Desktop: 2-column with sticky sidebar + responsive card grid (3 → 2 columns as viewport narrows)
- Mobile: Single column card feed with sticky filter bar at top

### Content Hierarchy
1. Search and filter controls (persistent, sticky on desktop sidebar)
2. Active filter summary + result count
3. Space cards (primary content)

### Primary Actions
- Apply / remove filters → live results update
- Click space card → Space Detail
- Save to favorites (heart icon on card)
- Load more / infinite scroll

### Empty States
- No results: "No spaces match these filters." + illustration + [Clear Filters] button + 3 suggested nearby spaces
- No results in area: "Nothing in [Area] yet — here are spaces in nearby neighborhoods" + 3 cards

### Loading State
- Skeleton cards (3 on desktop, 1 on mobile at a time) appear while results load
- Result count shows "Loading..." until resolved

### Error State
- Toast notification: "Couldn't load spaces. Check your connection and try again." with [Retry] action
- Previously loaded cards remain visible

### Key Micro-Interactions
- Filter chip activate/deactivate: color fill transition (150ms)
- Result count: fade update when count changes (200ms)
- Card hover: shadow elevation (desktop only)
- Heart icon: save/unsave with fill animation
- Filter drawer: slide-up animation (mobile)

---

## 3. Space Detail Page

### Purpose
**This is the platform's primary conversion page.** It must answer "is this space right for me?" completely before asking for any commitment. It carries the highest content weight and the highest UX stakes of any screen in the system.

---

### 3.1 Desktop Layout

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER (sticky, minimal on this page)                               ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  HERO  (full-width, max-height 520px)                                ║
║  ┌────────────────────────────────────────────────────────────────┐  ║
║  │                                                                │  ║
║  │         [Primary Space Photo — ambient video loop if set]      │  ║
║  │                                                                │  ║
║  │  ← Back to Browse    [♡ Save]  [↗ Share]          [+ 4 Photos]│  ║
║  └────────────────────────────────────────────────────────────────┘  ║
║                                                                      ║
╠══════════════════╦═══════════════════════════════════════════════════╣
║                  ║                                                   ║
║  MAIN CONTENT    ║  STICKY BOOKING PANEL (320px wide)               ║
║  (fluid)         ║                                                   ║
║                  ║  ┌─────────────────────────────────────────┐     ║
║  IDENTITY BLOCK  ║  │  from 80 EGP / hour                     │     ║
║  Space Name      ║  │                                         │     ║
║  ← display-md   ║  │  Select a date and time:                │     ║
║                  ║  │  (mini calendar or "Open Availability") │     ║
║  [Maadi] [Cairo] ║  │                                         │     ║
║  [Quiet] [WiFi]  ║  │  [  Check Availability  ]              │     ║
║  ← vibe tags     ║  │                                         │     ║
║                  ║  │  ─────────────────────────────────────  │     ║
║  ★ 4.8  (future) ║  │  ⏱ Responds within 4 hours             │     ║
║  ● Open now      ║  │  📅 Free cancellation (Flexible)        │     ║
║  until 9 PM      ║  └─────────────────────────────────────────┘     ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  LIVE VIBE       ║                                                   ║
║  MONITOR         ║                                                   ║
║  ┌─────────────┐ ║                                                   ║
║  │ ◉ pulse     │ ║                                                   ║
║  │ Calm morning│ ║                                                   ║
║  │ energy      │ ║                                                   ║
║  │ right now   │ ║                                                   ║
║  └─────────────┘ ║                                                   ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  ABOUT THIS      ║                                                   ║
║  SPACE           ║                                                   ║
║  [3–5 sentences  ║                                                   ║
║   editorial      ║                                                   ║
║   description]   ║                                                   ║
║                  ║                                                   ║
║  BEST FOR        ║                                                   ║
║  ✓ Deep focus    ║                                                   ║
║  ✓ Solo creatives║                                                   ║
║  ✓ Morning work  ║                                                   ║
║                  ║                                                   ║
║  NOT IDEAL FOR   ║                                                   ║
║  ✗ Video calls   ║                                                   ║
║  ✗ Large groups  ║                                                   ║
║  ✗ Late evenings ║                                                   ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  AMENITIES       ║                                                   ║
║  [WiFi: Fiber]   ║                                                   ║
║  [⚡ Outlets]    ║                                                   ║
║  [❄ AC]          ║                                                   ║
║  [☕ Coffee]      ║                                                   ║
║  [🚗 Parking]    ║                                                   ║
║  ← icon grid     ║                                                   ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  PRICING         ║                                                   ║
║  Hourly   80 EGP ║                                                   ║
║  Half-day 280 EGP║                                                   ║
║  Full-day 500 EGP║                                                   ║
║  Weekend: same   ║                                                   ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  HOURS           ║                                                   ║
║  Mon–Thu  8–10pm ║                                                   ║
║  Fri–Sat  9–11pm ║                                                   ║
║  Sun      Closed ║                                                   ║
║                  ║                                                   ║
║  ─────────────── ║                                                   ║
║                  ║                                                   ║
║  FLOOR PLAN      ║                                                   ║
║  [Section heading + expand icon]                                     ║
║  ┌────────────────────────────────────────────────────────────┐     ║
║  │                                                            │     ║
║  │  [Quiet   ] [Window ]  [Collab ]  [Outdoor]               │     ║
║  │  [Corner  ] [  Bar  ]  [ Zone  ]  [Terrace]               │     ║
║  │                                                            │     ║
║  │  (Zone tap → seat detail panel slides in from right)       │     ║
║  │                                                            │     ║
║  │  Selected: Window Bar A3 · Available · [Clear]            │     ║
║  │                                    [⛶ Expand Floor Plan]  │     ║
║  └────────────────────────────────────────────────────────────┘     ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  TIME SLOT MATRIX                                                    ║
║  [Section heading]                                                   ║
║  Select a date and time to check availability                        ║
║                                                                      ║
║  ← [< Prev Week]  Jul 7 – Jul 13, 2026  [Next Week >] →            ║
║                                                                      ║
║  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐         ║
║  │      │ 8am  │ 9am  │10am  │11am  │12pm  │  1pm │  2pm │  →      ║
║  ├──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤         ║
║  │ MON  │  ░░  │  ██  │  ██  │  ██  │  ░░  │  ░░  │  ██  │         ║
║  │  7   │avail │booked│booked│booked│avail │avail │booked│         ║
║  ├──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤         ║
║  │ TUE  │  ░░  │  ░░  │  ▒▒  │  ░░  │  ██  │  ██  │  ██  │         ║
║  │  8   │avail │avail │limit │avail │booked│booked│booked│         ║
║  ├──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤         ║
║  │ WED  │  ──  │  ──  │  ──  │  ──  │  ──  │  ──  │  ──  │         ║
║  │  9   │ closed ──────────────────────────────────────── │         ║
║  └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘         ║
║                                                                      ║
║  Legend:  [░░ Available] [▒▒ Limited] [██ Booked] [── Closed]       ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  SIMILAR SPACES                                                      ║
║  "You might also like"                                               ║
║  ┌───────────┐  ┌───────────┐  ┌───────────┐                       ║
║  │ Card      │  │ Card      │  │ Card      │                       ║
║  └───────────┘  └───────────┘  └───────────┘                       ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║  FOOTER                                                              ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### 3.2 Mobile Layout

```
╔═══════════════════════════╗
║  HEADER (sticky, minimal) ║
║  ← Back   [♡] [↗]        ║
╠═══════════════════════════╣
║                           ║
║  HERO PHOTO (full-width)  ║
║  [tap for gallery]        ║
║  [+ 4 more photos]        ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  STICKY SECTION TABS      ║
║  [About][Floorplan][Slots]║
║  ← scrolls with page,    ║
║    sticks when reached   ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  IDENTITY                 ║
║  Space Name               ║
║  Maadi · Cairo            ║
║  [Quiet][WiFi][Coffee]    ║
║  ● Open until 9 PM        ║
║                           ║
║  LIVE VIBE MONITOR        ║
║  ┌─────────────────────┐  ║
║  │ ◉  Calm morning     │  ║
║  │    energy right now │  ║
║  └─────────────────────┘  ║
║                           ║
║  ABOUT THIS SPACE         ║
║  [description text]       ║
║                           ║
║  BEST FOR / NOT IDEAL FOR ║
║  (2 stacked lists)        ║
║                           ║
║  AMENITIES                ║
║  (2×3 icon grid)          ║
║                           ║
║  PRICING                  ║
║  (simple list)            ║
║                           ║
║  HOURS                    ║
║  (compact table)          ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  FLOOR PLAN               ║
║  Zones overview (inline)  ║
║  ┌──────┐ ┌──────┐        ║
║  │Quiet │ │Window│        ║
║  │Corner│ │ Bar  │        ║
║  └──────┘ └──────┘        ║
║  ┌──────┐ ┌──────┐        ║
║  │Collab│ │Outdor│        ║
║  └──────┘ └──────┘        ║
║                           ║
║  [⛶ View Full Floor Plan] ║
║  → Opens fullscreen overlay║
║                           ║
╠═══════════════════════════╣
║                           ║
║  TIME SLOT MATRIX         ║
║  [< Week  Jul 7–13  Week >]║
║                           ║
║  (Horizontal scroll)      ║
║  ┌────┬──┬──┬──┬──┬──┐   ║
║  │    │8a│9a│10│11│12│→  ║
║  ├────┼──┼──┼──┼──┼──┤   ║
║  │MON │░░│██│██│░░│░░│   ║
║  ├────┼──┼──┼──┼──┼──┤   ║
║  │TUE │░░│░░│▒▒│██│██│   ║
║  ├────┼──┼──┼──┼──┼──┤   ║
║  │WED │──│──│──│──│──│   ║
║  └────┴──┴──┴──┴──┴──┘   ║
║  [Legend strip]           ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  SIMILAR SPACES           ║
║  ← horizontal scroll →   ║
║                           ║
╠═══════════════════════════╣
║                           ║
║  STICKY BOTTOM BAR        ║
║  from 80 EGP/hr           ║
║  [  Book This Space  ▶  ] ║
║                           ║
╠═══════════════════════════╣
║  BOTTOM TAB BAR           ║
╚═══════════════════════════╝
```

---

### Content Hierarchy (Priority Order)
1. Space identity (name, area, vibe tags, open status)
2. Hero photography
3. Live Vibe Monitor (immediate emotional context)
4. About / Best for / Not ideal for (fit evaluation)
5. Amenities and pricing (practical needs)
6. Floor Plan (spatial ownership)
7. Time Slot Matrix (commitment step)
8. Similar spaces (exit path)

### Primary Actions
- Save to favorites (heart, persistent)
- Select time slot → Booking Summary Panel appears
- View Floor Plan (fullscreen on mobile)
- Book This Space (sticky CTA on mobile, sticky panel on desktop)

### Sticky Booking Panel (Desktop) Behavior
The booking panel on desktop is sticky — it stays in the viewport as the user scrolls through the page content. It shows:
- Price from X EGP/hr
- "Check Availability" expands inline to show the Time Slot Matrix in the panel
- Once a slot is selected, shows: date, time, duration, price total, "Continue to Book" CTA
- "Responds within X hours" and cancellation policy shown below CTA

### Sticky Bottom Bar (Mobile) Behavior
A persistent bottom bar sits above the tab bar showing price and a "Book This Space" CTA. On tap:
- If no slot selected: scrolls user to the Time Slot Matrix section
- If slot selected: opens the Booking Summary bottom sheet

### Floor Plan — Fullscreen Overlay (Mobile)
```
╔═══════════════════════════╗
║  Floor Plan     [× Close] ║
║  Space Name               ║
╠═══════════════════════════╣
║                           ║
║  [Fullscreen illustrated  ║
║   floor plan with zones]  ║
║                           ║
║  Tap a zone to see seats  ║
║                           ║
╠═══════════════════════════╣
║  ZONE DETAIL (when tapped)║
║  Window Bar               ║
║  8 desks · Natural light  ║
║  ┌──┐ ┌──┐ ┌──┐ ┌──┐     ║
║  │A1│ │A2│ │A3│ │A4│     ║
║  │●●│ │●●│ │○○│ │○○│     ║
║  └──┘ └──┘ └──┘ └──┘     ║
║  ● Booked  ○ Available    ║
║                           ║
║  [No preference — Flexible]║
╠═══════════════════════════╣
║  [Confirm: Window Bar A3] ║
║  [  Use This Seat  ▶  ]   ║
╚═══════════════════════════╝
```

### Empty States
- No vibe patterns configured by host: Vibe Monitor section is hidden entirely — not shown as empty
- No floor plan: Floor Plan section is hidden — "Floor plan coming soon" shown only if host has partially started
- No availability set: Time Slot Matrix shows "This space hasn't configured availability yet. Contact them directly." with host contact hint

### Loading State
- Hero image: low-quality image placeholder (LQIP) blurs into full image on load
- Time Slot Matrix: skeleton grid with shimmer before data loads
- Floor Plan: skeleton zone boxes before render

### Error State
- Time Slot Matrix fails to load: "Availability couldn't be loaded. [Retry]" inline within the section
- Page fails entirely: standard error page with "Return to Browse" CTA

### Key Micro-Interactions
- Section tabs (mobile sticky): active tab has underline in `color-primary`, transitions smoothly on scroll
- Time slot cell tap: fills with `color-primary`, booking panel slides up
- Seat selection in floor plan: scale bounce + fill transition
- Heart save: fill animation from center out
- Vibe indicator: slow ambient pulse, not distracting
- "Best for" items: subtle entrance animation when section scrolls into view (staggered, 50ms between items)

---

## 4. Booking Flow

### Purpose
Convert a slot selection into a submitted booking request. Two screens: slot confirmation → request submission. Minimal friction. All context is carried from the Space Detail page.

---

### 4.1 Step 1 — Booking Request Screen

**Desktop Layout**

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER (minimal — logo only, no navigation)                         ║
║  [← Back to Space Name]                    Step 1 of 2              ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║         ┌──────────────────────────────────────────────────┐        ║
║         │             YOUR BOOKING REQUEST                  │        ║
║         ├──────────────────────────────────────────────────┤        ║
║         │                                                   │        ║
║         │  Space Name                                       │        ║
║         │  [Space thumbnail photo, small]                   │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  📅  Thursday, July 10, 2026                     │        ║
║         │  🕐  10:00 AM  →  12:00 PM                       │        ║
║         │  ⏱   2 hours                                     │        ║
║         │  💺  Window Bar A3  (preferred seat)             │        ║
║         │       or  [Change seat preference]               │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  PRICE BREAKDOWN                                  │        ║
║         │  2 hours × 80 EGP/hr               160 EGP       │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │  Total                              160 EGP       │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  Note to host (optional)                          │        ║
║         │  ┌─────────────────────────────────────────────┐ │        ║
║         │  │ e.g. "I'll need a quiet space for focused   │ │        ║
║         │  │ writing. No video calls."                   │ │        ║
║         │  └─────────────────────────────────────────────┘ │        ║
║         │  0 / 300 characters                               │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  CANCELLATION POLICY                              │        ║
║         │  ✓ Flexible — Free cancellation before           │        ║
║         │    24 hours of your session.                      │        ║
║         │    [Read full policy]                             │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  By sending this request, you agree to the        │        ║
║         │  platform Terms of Service.                       │        ║
║         │                                                   │        ║
║         │  [      Send Booking Request  →      ]  ← Primary│        ║
║         │                                                   │        ║
║         │  ⏱ Host typically responds within 4 hours         │        ║
║         │                                                   │        ║
║         └──────────────────────────────────────────────────┘        ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

**Mobile Layout**
Single column, same content, full-width. "Send Booking Request" is a full-width sticky button at the bottom of the form, above the safe area.

---

### 4.2 Auth Interrupt (if user is not logged in)

```
╔═══════════════════════════╗
║  ← Back                   ║
╠═══════════════════════════╣
║                           ║
║  MODAL OVERLAY            ║
║  ┌───────────────────────┐║
║  │  Almost there!        │║
║  │                       │║
║  │  Log in or sign up to │║
║  │  send your request.   │║
║  │                       │║
║  │  Your booking details │║
║  │  are saved:           │║
║  │  Space · Date · Time  │║
║  │                       │║
║  │  [Email]              │║
║  │  [Password]           │║
║  │  [Log In]             │║
║  │                       │║
║  │  ─── or ───           │║
║  │                       │║
║  │  [Create Free Account]│║
║  └───────────────────────┘║
╚═══════════════════════════╝
```

**Critical UX note:** Booking context (space ID, date, start time, duration, seat preference, note) is preserved in session state before the auth modal appears. After successful login or registration, the user is returned to Step 1 of the booking flow with all fields pre-filled. This is a non-negotiable UX requirement.

---

### 4.3 Step 2 — Booking Confirmation Screen

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER (minimal — logo only)                                        ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║         ┌──────────────────────────────────────────────────┐        ║
║         │                                                   │        ║
║         │       ✓  (animated checkmark, color-success)      │        ║
║         │                                                   │        ║
║         │  Your request is on its way!                      │        ║
║         │  ← text-display-md                                │        ║
║         │                                                   │        ║
║         │  We've sent your request to [Space Name].         │        ║
║         │  They usually respond within 4 hours.             │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  BOOKING SUMMARY                                  │        ║
║         │  Space Name                                       │        ║
║         │  Thu, July 10 · 10:00 AM – 12:00 PM              │        ║
║         │  2 hours · Window Bar A3                          │        ║
║         │  Total: 160 EGP                                   │        ║
║         │  Status: ⏳ Pending host approval                 │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  WHAT HAPPENS NEXT                                │        ║
║         │  1. Host reviews your request                     │        ║
║         │  2. You receive a confirmation notification       │        ║
║         │  3. Address is revealed in your booking details   │        ║
║         │                                                   │        ║
║         │  ───────────────────────────────────────────────  │        ║
║         │                                                   │        ║
║         │  [📅 Add to Calendar]    [View My Bookings]       │        ║
║         │                                                   │        ║
║         │  Need to cancel? You can do so from My Bookings   │        ║
║         │  at any time before the host confirms.            │        ║
║         │                                                   │        ║
║         │  [  Browse More Spaces  ]  ← Ghost button         │        ║
║         │                                                   │        ║
║         └──────────────────────────────────────────────────┘        ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### Content Hierarchy
- Step 1: Booking summary → price → optional note → cancellation policy → submit
- Step 2: Success signal → booking summary → what happens next → next actions

### Primary Actions
- Step 1: Send Booking Request
- Step 2: Add to Calendar / View My Bookings / Browse More Spaces

### Empty States
Not applicable — booking flow always has context carried from Space Detail.

### Loading State
"Send Booking Request" button enters loading state (spinner + disabled) during submission. Prevents double submission.

### Error States
- Submission fails (network error): Toast notification "Couldn't send your request. Check your connection and try again." Button re-enables.
- Slot no longer available (race condition): "This time slot was just booked by someone else. [Choose another time]" — returns to Space Detail with the matrix highlighted.
- Session expired during flow: Auth interrupt modal reappears.

### Key Micro-Interactions
- Checkmark on confirmation: draw animation (stroke draws from center outward, 600ms)
- "What happens next" steps: staggered entrance (3 items, 80ms apart)
- Add to Calendar: system calendar deep-link or `.ics` download

---

## 5. Saved Spaces

### Purpose
A curated personal collection. Should feel like a well-maintained shortlist, not a database export. Quality of presentation must match the Browse feed.

---

### Desktop Layout

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER                                                              ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  Saved Spaces                                    [Browse More →]     ║
║  "4 spaces saved"  ← dynamic count                                  ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 ║
║  │  [Photo]  ♥ │  │  [Photo]  ♥ │  │  [Photo]  ♥ │                 ║
║  │  Maadi      │  │  Zamalek    │  │  Heliopolis │                 ║
║  │  Space Name │  │  Space Name │  │  Space Name │                 ║
║  │  "One-liner"│  │  "One-liner"│  │  "One-liner"│                 ║
║  │  [Q][C][☕] │  │  [F][Q][🌿] │  │  [Q][☕][⚡] │                 ║
║  │  80 EGP/hr  │  │ 120 EGP/hr  │  │  60 EGP/hr  │                 ║
║  └─────────────┘  └─────────────┘  └─────────────┘                 ║
║                                                                      ║
║  ┌─────────────┐                                                     ║
║  │  [Photo]  ♥ │                                                     ║
║  │  Downtown   │                                                     ║
║  │  Space Name │                                                     ║
║  └─────────────┘                                                     ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

**Heart icon behavior on this page:** Filled heart (already saved). Tapping it opens a small confirmation popover: "Remove from saved spaces?" [Remove] [Cancel]. Removes the card from the list with a fade-out animation.

---

### Mobile Layout

Single column feed, identical to Browse card format, with filled heart icons.

---

### Empty State

```
╔═══════════════════════════╗
║  Saved Spaces             ║
╠═══════════════════════════╣
║                           ║
║         [♡ icon — 72px]   ║
║                           ║
║  Nothing saved yet        ║
║                           ║
║  Start exploring and save ║
║  the spaces that catch    ║
║  your eye.                ║
║                           ║
║  [  Browse Spaces  ▶  ]   ║
║                           ║
╚═══════════════════════════╝
```

### Loading State
Skeleton cards (3 on desktop, 1 on mobile at a time).

### Error State
If favorites fail to load: "Couldn't load your saved spaces. [Retry]" with skeleton placeholders remaining visible.

### Key Micro-Interactions
- Remove confirmation popover: fade in (150ms)
- Card removal: fade out + height collapse (300ms), surrounding cards flow into the space
- Page heading count updates live when a space is removed

---

## 6. Host Dashboard

### Purpose
The host's operational home. At a glance: what needs attention today (pending requests), what's coming up (confirmed bookings), and the health of their listing. Optimized for quick action, not comprehensive reporting.

---

### Desktop Layout

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER                                                              ║
║  [Logo]  Host Dashboard  My Workspaces  Requests [3]  [👤 Menu]    ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  Good morning, Amira.                                                ║
║  ← text-heading-lg, personalized                                     ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  STATS ROW  (4 cards)                                                ║
║  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌────────────┐ ║
║  │ 3            │ │ 2            │ │ 8            │ │ ● Active   │ ║
║  │ Pending      │ │ This week    │ │ This month   │ │ 1 listing  │ ║
║  │ Requests     │ │ Confirmed    │ │ Completed    │ │            │ ║
║  │ ← urgent     │ │ Bookings     │ │ Bookings     │ │            │ ║
║  └──────────────┘ └──────────────┘ └──────────────┘ └────────────┘ ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  ┌──────────────────────────────────┐  ┌─────────────────────────┐  ║
║  │  PENDING REQUESTS                │  │  UPCOMING BOOKINGS      │  ║
║  │  (requires action)               │  │                         │  ║
║  │                                  │  │  Thu Jul 10             │  ║
║  │  ┌────────────────────────────┐  │  │  [Avatar] Omar M.       │  ║
║  │  │ [Avatar]  Omar M.          │  │  │  10:00 AM – 12:00 PM    │  ║
║  │  │ Thu Jul 10 · 10am–12pm     │  │  │  Window Bar A3          │  ║
║  │  │ Window Bar A3              │  │  │  [CONFIRMED]            │  ║
║  │  │ ⏱ Expires in 2h 14m        │  │  │ ─────────────────────   │  ║
║  │  │ [Decline]  [Accept ✓]      │  │  │  Fri Jul 11             │  ║
║  │  └────────────────────────────┘  │  │  [Avatar] Sara K.       │  ║
║  │                                  │  │  2:00 PM – 6:00 PM      │  ║
║  │  ┌────────────────────────────┐  │  │  Half-day · Collab Zone │  ║
║  │  │ [Avatar]  Sara K.          │  │  │  [CONFIRMED]            │  ║
║  │  │ Fri Jul 11 · 2pm–6pm       │  │  │                         │  ║
║  │  │ Half-day · Collab Zone     │  │  │  [View All Bookings →]  │  ║
║  │  │ ⏱ Expires in 6h 40m        │  │  └─────────────────────────┘  ║
║  │  │ [Decline]  [Accept ✓]      │  │                              ║
║  │  └────────────────────────────┘  │                              ║
║  │                                  │                              ║
║  │  [View All Requests →]           │                              ║
║  └──────────────────────────────────┘                              ║
║                                                                      ║
║  ─────────────────────────────────────────────────────────────────  ║
║                                                                      ║
║  MY WORKSPACES                                                       ║
║  ┌──────────────────────────────────────────────────────────────┐   ║
║  │  [Thumbnail]  The Quiet Studio                ● Active       │   ║
║  │               Maadi · Coworking                               │   ║
║  │               80 EGP/hr · 12 bookings this month             │   ║
║  │               [Edit Listing]  [Manage Availability]          │   ║
║  └──────────────────────────────────────────────────────────────┘   ║
║                                                                      ║
║  [+ Add New Space]                                                   ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### Mobile Layout

```
╔═══════════════════════════╗
║  HEADER                   ║
║  [Logo]      Requests [3] ║
║              [👤 Menu]    ║
╠═══════════════════════════╣
║                           ║
║  Good morning, Amira.     ║
║                           ║
║  STATS ROW (2×2 grid)     ║
║  ┌──────────┐ ┌──────────┐║
║  │ 3 Pending│ │ 2 Confirmd║
║  └──────────┘ └──────────┘║
║  ┌──────────┐ ┌──────────┐║
║  │ 8 Compltd│ │ ● Active │║
║  └──────────┘ └──────────┘║
║                           ║
║  PENDING REQUESTS         ║
║  ┌───────────────────────┐║
║  │ Omar M.               │║
║  │ Thu Jul 10 · 10am–12pm│║
║  │ ⏱ Expires in 2h 14m   │║
║  │ [Decline] [Accept ✓]  │║
║  └───────────────────────┘║
║  [View All Requests →]    ║
║                           ║
║  UPCOMING BOOKINGS        ║
║  (compact list)           ║
║  [View All →]             ║
║                           ║
║  MY WORKSPACES            ║
║  (compact card)           ║
║  [+ Add New Space]        ║
╠═══════════════════════════╣
║  BOTTOM TAB BAR           ║
║  [🏠][🏢][📋][👤]         ║
╚═══════════════════════════╝
```

---

### Content Hierarchy
1. Pending requests requiring urgent action
2. Stats overview
3. Upcoming confirmed bookings
4. Workspace listing health

### Primary Actions
- Accept / Decline request (inline, no navigation required)
- View All Requests → Booking Requests Inbox
- Manage Availability
- Add New Space

### Empty States
- No pending requests: "You're all caught up. No pending requests right now." (positive, not an error)
- No upcoming bookings: "No upcoming bookings yet. Make sure your availability is up to date." + [Manage Availability]
- No listings: "You haven't added a space yet." + [Add Your First Space ▶]

### Loading State
Stats cards show skeleton numbers. Request cards show skeleton rows.

### Key Micro-Interactions
- Accept button: turns green with ✓ on tap, card transitions to "Confirmed" state and moves to Upcoming section (300ms)
- Decline button: opens confirmation modal before processing
- Expiry countdown: updates every minute; turns amber when under 1 hour, red when under 30 minutes

---

## 7. Host Listing Builder

### Purpose
Guide a host through creating a complete workspace listing. Multi-step wizard with progress visibility, draft persistence, and low drop-off. Each step focuses on one thing only.

---

### Wizard Chrome (all steps)

```
╔══════════════════════════════════════════════════════════════════════╗
║  HEADER (minimal)                                                    ║
║  [Logo]   Add Your Space                    [Save Draft] [× Exit]   ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  PROGRESS BAR                                                        ║
║  Step 3 of 9 — Amenities                                            ║
║  [██████████████░░░░░░░░░░░░░░░░░░░░░░░░░] 33%                     ║
║                                                                      ║
║  STEP NAVIGATOR (desktop sidebar, collapsible on mobile)            ║
║  ✓ 1. Basic Info                                                     ║
║  ✓ 2. About the Space                                               ║
║  → 3. Amenities          ← current step, highlighted               ║
║  ○ 4. Photos                                                         ║
║  ○ 5. Floor Plan                                                     ║
║  ○ 6. Pricing                                                        ║
║  ○ 7. Availability & Rules                                           ║
║  ○ 8. Vibe Patterns                                                  ║
║  ○ 9. Preview & Submit                                               ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  [STEP CONTENT — changes per step, see below]                       ║
║                                                                      ║
╠══════════════════════════════════════════════════════════════════════╣
║                                                                      ║
║  FOOTER NAV                                                          ║
║  [← Back]                              [Continue →] / [Submit]      ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

### Step 1 — Basic Info

```
  What's your space called?
  ┌────────────────────────────────────────────────────────┐
  │ e.g. The Quiet Studio                                  │
  └────────────────────────────────────────────────────────┘

  What type of space is it?
  ○ Coworking Space   ○ Café           ○ Library
  ○ Rooftop           ○ Creative Hub   ○ Study Room
  ○ Other

  Which neighborhood is it in?
  [City dropdown: Cairo ▼]  [Area dropdown: Select area ▼]

  Give it a short headline  (max 60 characters)
  ┌────────────────────────────────────────────────────────┐
  │ e.g. "A quiet rooftop studio above the city noise"    │
  └────────────────────────────────────────────────────────┘
  12 / 60
```

---

### Step 2 — About the Space

```
  Help future guests understand your space before they arrive.
  Answer each question in 1–3 sentences.

  Who typically works from your space?
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  └────────────────────────────────────────────────────────┘
  e.g. "Mostly freelance designers and writers looking for..."

  What makes your space different from others?
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  └────────────────────────────────────────────────────────┘

  What is it best for?  (work styles, session types)
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  └────────────────────────────────────────────────────────┘

  What is it NOT ideal for?  (be honest — this builds trust)
  ┌────────────────────────────────────────────────────────┐
  │                                                        │
  └────────────────────────────────────────────────────────┘
  ← This field is required and displayed prominently on your listing.
```

---

### Step 3 — Amenities

```
  What does your space offer?

  Connectivity                    Environment
  ☑ WiFi  ○ Basic  ○ Fast  ● Fiber  ☑ Air Conditioning
  ☑ Power Outlets (abundant)       ☑ Natural Light
                                   □ Outdoor Area

  Food & Drink                    Practical
  ☑ Coffee Available               □ Printing / Scanning
  □ Café on-site                   □ Lockers
  □ Kitchen / Microwave            ☑ Parking

  + Add custom amenity [____________] [Add]

  Previously added:  [Free water ×]  [Quiet hours ×]
```

---

### Step 4 — Photos

```
  Show your space at its best.

  [────────────────────────────────────────────────────]
  [                                                    ]
  [   ↑  Drag photos here, or click to upload          ]
  [   Accepted: JPG, PNG · Max 10MB per photo          ]
  [────────────────────────────────────────────────────]

  ⚠ You need at least 3 photos to publish.

  UPLOADED PHOTOS  (drag to reorder)
  ┌──────────┐ ┌──────────┐ ┌──────────┐
  │ [Photo1] │ │ [Photo2] │ │ [Photo3] │
  │ ★ Hero   │ │ Common   │ │ Detail   │
  │ [×]      │ │ [×]      │ │ [×]      │
  └──────────┘ └──────────┘ └──────────┘

  💡 Tip: Natural light photos receive significantly more bookings.
         Aim for daytime shots with real people (optional) in the space.
```

---

### Step 5 — Floor Plan

```
  Help guests picture where they'll be sitting.

  ┌──────────────────────────────────────────────────────────────┐
  │  ZONE EDITOR                                                  │
  │                                                               │
  │  [+ Add Zone]                                                │
  │                                                               │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │  Zone 1                                          [×]   │  │
  │  │  Name: [Quiet Corner_____________]                      │  │
  │  │  Description: [Near the windows, low traffic]          │  │
  │  │  Atmosphere: ○ Quiet  ● Moderate  ○ Collaborative      │  │
  │  │  Number of seats: [─ 6 +]                              │  │
  │  │  Seat types: ☑ Desk  □ Lounge  □ Bar Stool  □ Booth    │  │
  │  └────────────────────────────────────────────────────────┘  │
  │                                                               │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │  Zone 2                                          [×]   │  │
  │  │  Name: [Window Bar________________]                     │  │
  │  │  ...                                                    │  │
  │  └────────────────────────────────────────────────────────┘  │
  │                                                               │
  └──────────────────────────────────────────────────────────────┘

  [Skip for now]  ← clearly available, no shame in skipping
  💡 Listings with a floor plan get significantly more engagement.
```

---

### Step 6 — Pricing

```
  Set your rates.

  Hourly rate  (required)
  ┌──────────────────┐
  │ 80               │  EGP / hour
  └──────────────────┘

  Half-day rate  (optional — recommended)
  ┌──────────────────┐
  │ 280              │  EGP / half-day (4 hrs)
  └──────────────────┘
  💡 "Best value" is shown to users when half-day < 4× hourly.

  Full-day rate  (optional)
  ┌──────────────────┐
  │ 500              │  EGP / full-day (8 hrs)
  └──────────────────┘

  Weekend pricing
  ○ Same as weekdays
  ● Different on weekends — multiplier: [1.2×]  (= 96 EGP/hr)
```

---

### Step 7 — Availability & Rules

```
  When is your space open?

  WEEKLY SCHEDULE
  ┌────────┬──────────┬──────────┬──────────┐
  │        │  Open    │  Opens   │  Closes  │
  ├────────┼──────────┼──────────┼──────────┤
  │ Sunday │ □        │          │          │
  │ Monday │ ☑        │ 8:00 AM  │ 10:00 PM │
  │Tuesday │ ☑        │ 8:00 AM  │ 10:00 PM │
  │  ...   │ ...      │          │          │
  │ Friday │ ☑        │ 9:00 AM  │ 11:00 PM │
  │Saturday│ ☑        │ 9:00 AM  │ 11:00 PM │
  └────────┴──────────┴──────────┴──────────┘

  Booking rules
  Minimum booking duration:
  ○ 30 minutes  ● 1 hour  ○ 2 hours

  Advance notice required:
  ○ 1 hour  ● 2 hours  ○ 24 hours

  Response window (you commit to replying within):
  ○ 2 hours  ● 4 hours  ○ 24 hours
  ← This is shown to guests on your listing.

  Cancellation policy:
  ● Flexible  — Full refund up to 24h before session
  ○ Moderate  — Full refund up to 48h, 50% within 24h
  ○ Strict    — No refund within 48h of session
```

---

### Step 8 — Vibe Patterns

```
  What's the energy like at different times?
  This powers the Live Vibe Monitor that guests see on your listing.

  Weekday patterns

  Morning (8am – 12pm)
  ○ Quiet    ● Moderate    ○ Busy

  Afternoon (12pm – 5pm)
  ○ Quiet    ○ Moderate    ● Busy

  Evening (5pm – 10pm)
  ● Quiet    ○ Moderate    ○ Busy

  Weekend note  (optional)
  ┌────────────────────────────────────────────────────────┐
  │ e.g. "Fridays are our most social day. Saturdays are  │
  │ quieter and great for focused work."                   │
  └────────────────────────────────────────────────────────┘
```

---

### Step 9 — Preview & Submit

```
  Here's how your listing will look to guests.

  ┌────────────────────────────────────────────────────────────┐
  │  [FULL LISTING PREVIEW — exact user-facing rendering]      │
  │  (scrollable within the preview panel)                     │
  └────────────────────────────────────────────────────────────┘

  COMPLETION CHECKLIST
  ✓ Basic info
  ✓ Description & honesty fields
  ✓ Photos (4 uploaded)
  ✓ Amenities
  ✓ Floor plan (2 zones)
  ✓ Pricing
  ✓ Availability
  ✓ Vibe patterns
  ● Profile complete — ready to publish

  [← Edit any section]

  [      Submit for Review  →      ]

  Your listing will be reviewed within 24 hours.
  You'll receive an email when it's approved.
```

### Mobile Wizard
Same steps, single column. The step navigator collapses to a horizontal progress indicator at top. "Save Draft" is accessible via the overflow menu (⋯).

### Key Micro-Interactions
- Step navigator: completed steps show ✓ with color-success. Current step highlighted. Tapping a completed step navigates back directly.
- Photo upload: drag-and-drop zone pulses on drag-over. Uploading photo shows circular progress indicator over the thumbnail.
- "Skip for now" on Floor Plan: subtle, not shameful. Shown in neutral text style, not a CTA.
- Completion checklist on Step 9: each completed item has a ✓ check with a soft green fill behind it. Satisfying to see all items complete.

---

## 8. Admin Approval Queue

### Purpose
An efficient review tool for the admin team. Every listing pending review must be actionable in minimal steps. Designed for desktop use — tablet acceptable, mobile deprioritized.

---

### 8.1 Admin Dashboard Overview

```
╔══════════════════════════════════════════════════════════════════════╗
║  ADMIN HEADER                                                        ║
║  [Logo]  [Admin]                                       [👤 Admin]   ║
╠═══════════╦══════════════════════════════════════════════════════════╣
║           ║                                                          ║
║  SIDEBAR  ║  DASHBOARD                                               ║
║           ║                                                          ║
║  Dashboard║  Platform Overview                                       ║
║  ─────────║                                                          ║
║  Users    ║  ┌────────────┐ ┌────────────┐ ┌───────────┐ ┌───────┐ ║
║  Hosts    ║  │  1,240     │ │  87        │ │  5        │ │ 342   │ ║
║  Workspcs ║  │  Total     │ │  Active    │ │ Pending   │ │ Total │ ║
║  ● Pending║  │  Users     │ │  Listings  │ │ Review    │ │Booking║
║  Bookings ║  └────────────┘ └────────────┘ └───────────┘ └───────┘ ║
║  Settings ║                                                          ║
║           ║  QUICK ACTIONS                                           ║
║           ║  [→ Review Pending Listings (5)]                        ║
║           ║  [→ Review Flagged Users (2)]                           ║
║           ║                                                          ║
╚═══════════╩══════════════════════════════════════════════════════════╝
```

---

### 8.2 Listing Approval Queue

```
╔══════════════════════════════════════════════════════════════════════╗
║  SIDEBAR  ║  Pending Listings                       [5 pending]      ║
║           ║  Sort: Oldest first ▼    [🔍 Search by host or name]    ║
║           ║                                                          ║
║           ║  ┌──────────────────────────────────────────────────┐   ║
║           ║  │ [Thumbnail]  The Quiet Studio          ⏰ 22h ago │   ║
║           ║  │              Amira Hassan · Maadi · Coworking     │   ║
║           ║  │              Submitted: Jul 8, 2026 · 9:14 AM     │   ║
║           ║  │              [Review →]                           │   ║
║           ║  └──────────────────────────────────────────────────┘   ║
║           ║                                                          ║
║           ║  ┌──────────────────────────────────────────────────┐   ║
║           ║  │ [Thumbnail]  Rooftop Creative Hub   ⚠ Due soon   │   ║
║           ║  │              Karim Salah · Zamalek · Rooftop      │   ║
║           ║  │              Submitted: Jul 8, 2026 · 11:30 AM    │   ║
║           ║  │              Resubmission ← flagged label         │   ║
║           ║  │              [Review →]                           │   ║
║           ║  └──────────────────────────────────────────────────┘   ║
║           ║                                                          ║
║           ║  ┌──────────────────────────────────────────────────┐   ║
║           ║  │ [Thumbnail]  Study Corner               🆕 2h ago │   ║
║           ║  │              Nour Ibrahim · Heliopolis · Library   │   ║
║           ║  │              Submitted: Jul 9, 2026 · 7:45 AM     │   ║
║           ║  │              [Review →]                           │   ║
║           ║  └──────────────────────────────────────────────────┘   ║
╚═══════════╩══════════════════════════════════════════════════════════╝
```

**Queue item status indicators:**
- `🆕` — submitted in last 4 hours
- `⏰ Xh ago` — standard review
- `⚠ Due soon` — within 4 hours of 24h SLA (amber)
- `🚨 Overdue` — past 24h SLA (red)
- `Resubmission` — host has addressed feedback and resubmitted

---

### 8.3 Listing Review Screen

```
╔═══════════════════════════════════════════════════════════════════════╗
║  SIDEBAR  ║  ← Back to Queue                                          ║
║           ╠══════════════════════════════════╦════════════════════════╣
║           ║  LISTING PREVIEW                 ║  REVIEW CHECKLIST      ║
║           ║  (scrollable, user-facing view)  ║  (sticky sidebar)      ║
║           ║                                  ║                        ║
║           ║  [Hero Photo]                    ║  Quality Checklist     ║
║           ║                                  ║  ─────────────────     ║
║           ║  The Quiet Studio                ║  ☑ Min 3 photos        ║
║           ║  Maadi · Coworking               ║  ☑ Hero photo quality  ║
║           ║  [Quiet][Natural Light][WiFi]    ║  ☑ Description filled  ║
║           ║                                  ║  ☑ "Not ideal for"     ║
║           ║  ● Open  ·  8am–10pm             ║    present             ║
║           ║                                  ║  ☑ Pricing complete    ║
║           ║  About this space...             ║  ☑ Availability set    ║
║           ║  [description text]              ║  □ Floor plan present  ║
║           ║                                  ║  ☑ No misleading claims║
║           ║  Best for / Not ideal for...     ║                        ║
║           ║                                  ║  Admin Notes           ║
║           ║  Amenities...                    ║  ┌──────────────────┐  ║
║           ║                                  ║  │ Internal note    │  ║
║           ║  Pricing...                      ║  │ (not sent to     │  ║
║           ║                                  ║  │ host)            │  ║
║           ║  [Floor plan preview]            ║  └──────────────────┘  ║
║           ║                                  ║                        ║
║           ║  [Time Slot Matrix preview]      ║  ──────────────────    ║
║           ║                                  ║                        ║
║           ║  ── HOST INFO (admin-only) ──    ║  DECISION              ║
║           ║  Host: Amira Hassan              ║                        ║
║           ║  Email: amira@example.com        ║  [✓ Approve]           ║
║           ║  Phone: 010-XXXX-XXXX            ║  ← color-success btn   ║
║           ║  Submitted: Jul 8, 9:14 AM       ║                        ║
║           ║  Previous listings: 0            ║  [✏ Request Changes]   ║
║           ║                                  ║  ← secondary btn       ║
║           ║                                  ║                        ║
║           ║                                  ║  [✗ Reject]            ║
║           ║                                  ║  ← danger btn          ║
╚═══════════╩══════════════════════════════════╩════════════════════════╝
```

---

### 8.4 Request Changes Modal

```
╔═══════════════════════════════════════════════════════════════╗
║  Request Changes — The Quiet Studio                    [×]    ║
╠═══════════════════════════════════════════════════════════════╣
║                                                               ║
║  Add specific feedback for each issue. The host will see      ║
║  your comments directly on their listing draft.               ║
║                                                               ║
║  Section         Feedback                                     ║
║  ┌─────────────┬───────────────────────────────────────────┐  ║
║  │ Photos      │ ┌─────────────────────────────────────────┐ ║
║  │             │ │ Please add a photo of the outdoor       │ ║
║  │             │ │ terrace area mentioned in the desc.     │ ║
║  │             │ └─────────────────────────────────────────┘ ║
║  ├─────────────┼───────────────────────────────────────────┤  ║
║  │ Description │ ┌─────────────────────────────────────────┐ ║
║  │             │ │ The "Not ideal for" field is missing.   │ ║
║  │             │ │ Please complete this — it's required.   │ ║
║  │             │ └─────────────────────────────────────────┘ ║
║  ├─────────────┼───────────────────────────────────────────┤  ║
║  │ [+ Add      │                                            │  ║
║  │   section]  │                                            │  ║
║  └─────────────┴───────────────────────────────────────────┘  ║
║                                                               ║
║  [Cancel]                    [Send Feedback to Host]          ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
```

---

### 8.5 Reject Modal

```
╔═════════════════════════════════════════════════╗
║  Reject Listing — The Quiet Studio       [×]    ║
╠═════════════════════════════════════════════════╣
║                                                 ║
║  Select a reason:                               ║
║  ● Does not meet quality standards              ║
║  ○ Inaccurate or misleading information         ║
║  ○ Inappropriate content                        ║
║  ○ Duplicate listing                            ║
║  ○ Other                                        ║
║                                                 ║
║  Note to host  (required for "Other")           ║
║  ┌───────────────────────────────────────────┐  ║
║  │                                           │  ║
║  └───────────────────────────────────────────┘  ║
║                                                 ║
║  The host will be notified with this reason.    ║
║                                                 ║
║  [Cancel]              [Confirm Rejection]      ║
║                                                 ║
╚═════════════════════════════════════════════════╝
```

---

### Content Hierarchy
1. Queue: urgency indicator → listing thumbnail → host name → submission time → action
2. Review: listing preview (left) + checklist + admin actions (right)

### Primary Actions
- Review listing → approve / request changes / reject
- Queue sorted by oldest first, with SLA urgency surfaced visually

### Empty State (Queue)

```
  ┌────────────────────────────────────────────┐
  │                                            │
  │       ✓  All caught up                     │
  │                                            │
  │  No listings pending review.               │
  │  New submissions will appear here.         │
  │                                            │
  └────────────────────────────────────────────┘
```

### Loading State
Skeleton rows in the queue. Skeleton sections in the review preview.

### Key Micro-Interactions
- Approve: confirmation modal → listing immediately moves from queue, counter decrements (300ms)
- Queue counter in sidebar decrements in real time as items are resolved
- SLA urgency indicators update live (page doesn't need to be refreshed)
- Checklist items: auto-check what can be detected automatically (photo count, required fields), manual items left for admin judgment

---

## Wireframe Phase — Complete

### Summary of Deliverables

| Screen | Desktop | Mobile | Status |
|---|---|---|---|
| Homepage | ✓ | ✓ | Complete |
| Browse / Discovery | ✓ | ✓ | Complete |
| Space Detail Page | ✓ | ✓ | Complete |
| Booking Flow (2 steps) | ✓ | ✓ | Complete |
| Saved Spaces | ✓ | ✓ | Complete |
| Host Dashboard | ✓ | ✓ | Complete |
| Host Listing Builder (9 steps) | ✓ | Notes | Complete |
| Admin Approval Queue | ✓ | N/A | Complete |

### Open Questions for Review

1. **Mood selector persistence** — Should the selected mood filter persist across navigation (user goes to Browse, clicks back to Homepage)? Recommend yes, cleared only on explicit reset.
2. **Guest (unauthenticated) floor plan access** — Should unauthenticated users be able to explore the floor plan on the Space Detail page? Recommend yes — it's a discovery feature, not a booking feature.
3. **Booking requests inbox layout** — The PRD describes it as a separate page (`/host/bookings`). The Host Dashboard already shows pending requests inline. Should the inbox page be a full list of all requests (all statuses), or pending only? Recommend all statuses with a filter.
4. **Admin mobile** — Confirmed as desktop-first in PRD. Any admin screens needed on mobile for Phase 1?
5. **Photo gallery experience** — The "View all photos" on Space Detail was noted as "+ 4 Photos." Should this open a fullscreen gallery overlay or a separate page? Recommend overlay (no navigation cost).

*Wireframe phase complete. Awaiting review before proceeding to high-fidelity UI design.*
