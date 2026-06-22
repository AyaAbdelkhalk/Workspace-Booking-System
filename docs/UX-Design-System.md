# UX Design System
## Workspace Booking Platform — Egypt

**Version:** 1.0  
**Status:** Draft — Pending Review  
**Phase:** UX Design  
**Follows:** PRD v1.0

---

## Table of Contents

1. [Brand Personality](#1-brand-personality)
2. [Design Principles](#2-design-principles)
3. [Color Palette](#3-color-palette)
4. [Typography](#4-typography)
5. [Spacing & Layout System](#5-spacing--layout-system)
6. [Core Components](#6-core-components)
7. [Iconography](#7-iconography)
8. [Motion & Micro-Interactions](#8-motion--micro-interactions)
9. [IA Validation Notes](#9-ia-validation-notes)

---

## 1. Brand Personality

### Character

The platform is a trusted, local guide — not a corporate booking engine. It has taste, warmth, and genuine knowledge of the spaces it curates. It speaks like someone who actually works from these places and can tell you exactly which corner gets the best afternoon light.

**Four personality axes:**

| Axis | This platform is... | Not... |
|---|---|---|
| Tone | Warm and direct | Cold or corporate |
| Feel | Curated and local | Generic and global |
| Energy | Calm with character | Loud or aggressive |
| Trust | Honest, even when unflattering | Promotional |

### Voice Principles

- Use plain, conversational language. No jargon, no superlatives.
- Be specific. "Quiet corner with natural light" beats "premium workspace experience."
- Be honest. The "Not ideal for" section is not a weakness — it builds more trust than any positive claim.
- Speak to the freelancer as a peer, not a customer.

### Visual Personality

- Warm neutrals and earthy tones as the foundation — references Egyptian light, stone, and texture
- Bold typography that carries editorial weight without shouting
- Photography is the hero — spaces should feel alive, not staged
- Generous whitespace signals quality and focus
- Illustrations (floor plans, vibe indicators) are stylized and warm, never technical

---

## 2. Design Principles

These principles govern every UX decision. When in doubt, return here.

**1. Discovery before transaction**
Users should feel understood before they feel sold to. Every screen before the booking step should answer "is this right for me?" — not "are you ready to pay?"

**2. Vibe is information**
Atmosphere, noise level, and energy are not decorative — they are functional data that directly affect whether a user chooses a space. Treat them with the same visual priority as price and availability.

**3. Honest over optimistic**
Show real availability, real pricing, real limitations. A user who arrives at a space and finds it different from the profile is a lost user. Honesty at the cost of a booking is better than dishonesty at the cost of trust.

**4. Mobile is the primary canvas**
Design mobile first, then scale to desktop. Every interaction, every touch target, every information hierarchy decision starts from the 375px viewport.

**5. Reduce effort, not information**
Don't hide useful information to appear simpler. Reduce the effort required to find and act on information — through progressive disclosure, smart defaults, and clear visual hierarchy.

**6. Preserve context through transitions**
Never lose the user's progress. Booking context survives login redirects. Filters survive navigation. Seat selections survive page scrolls. Context loss is a UX failure.

**7. Empty states are not failures**
No results, no bookings, no saved spaces — these are onboarding moments, not error states. Every empty state should guide the user toward a meaningful next action.

---

## 3. Color Palette

### Philosophy
The palette is rooted in Egyptian warmth — sand, terracotta, deep green, and the blue of Cairo sky. It avoids the cold blues and greys of generic tech platforms. Dark mode is a future consideration; the MVP palette is light-first.

### Primary Palette

| Token | Name | Hex | Usage |
|---|---|---|---|
| `color-primary` | Cairo Sand | `#C8956C` | Primary actions, CTAs, active states |
| `color-primary-dark` | Terracotta | `#A0634A` | Hover states, pressed states |
| `color-primary-light` | Warm Blush | `#F0DDD0` | Backgrounds, hover fills, tags |
| `color-secondary` | Nile Green | `#2D6A4F` | Secondary actions, success states, vibe indicators |
| `color-secondary-light` | Sage | `#D8EDDF` | Success backgrounds, positive tags |
| `color-accent` | Cairo Sky | `#4A90B8` | Links, informational states, highlights |

### Neutral Palette

| Token | Name | Hex | Usage |
|---|---|---|---|
| `color-neutral-900` | Charcoal | `#1A1A1A` | Primary text, headings |
| `color-neutral-700` | Slate | `#3D3D3D` | Body text, secondary headings |
| `color-neutral-500` | Stone | `#757575` | Secondary text, placeholders, captions |
| `color-neutral-300` | Pebble | `#C2C2C2` | Borders, dividers, disabled states |
| `color-neutral-100` | Linen | `#F5F3F0` | Page backgrounds, card backgrounds |
| `color-neutral-000` | White | `#FFFFFF` | Surface backgrounds, cards |

### Semantic Palette

| Token | Hex | Usage |
|---|---|---|
| `color-success` | `#2D6A4F` | Confirmed bookings, approved states |
| `color-success-bg` | `#D8EDDF` | Success message backgrounds |
| `color-warning` | `#E07B39` | Limited availability, pending states |
| `color-warning-bg` | `#FDEBD0` | Warning backgrounds |
| `color-error` | `#C0392B` | Errors, rejected states, destructive actions |
| `color-error-bg` | `#FADBD8` | Error message backgrounds |
| `color-info` | `#4A90B8` | Informational messages, hints |
| `color-info-bg` | `#D6EAF8` | Info backgrounds |

### Time Slot Matrix States

| State | Color | Token |
|---|---|---|
| Available | `#D8EDDF` with `#2D6A4F` border | Positive, inviting |
| Limited (≤3 seats) | `#FDEBD0` with `#E07B39` border | Urgency without alarm |
| Booked / Full | `#EBEBEB` | Muted, clearly unavailable |
| Closed | `#F5F3F0` | Neutral, not a negative state |
| Selected | `#C8956C` with `#A0634A` border | Active selection |

### Vibe Monitor States

| Vibe | Color | Label |
|---|---|---|
| Quiet | `#D8EDDF` / Nile Green | Calm energy |
| Moderate | `#FEF9E7` / Amber | Balanced energy |
| Busy | `#FDEBD0` / Warm Orange | High energy |

---

## 4. Typography

### Philosophy
Two typefaces only. A humanist sans-serif for interface text (both Latin and Arabic), and an editorial serif for display headings and hero text that gives the platform its distinct personality.

### Latin Typefaces

**Display / Hero — Playfair Display**
Used for: Homepage headlines, space names in hero position, editorial section titles
Weights used: Regular (400), Bold (700)
Fallback: Georgia, serif

**Interface / Body — Inter**
Used for: All UI text, body copy, labels, buttons, navigation, forms
Weights used: Regular (400), Medium (500), SemiBold (600), Bold (700)
Fallback: -apple-system, BlinkMacSystemFont, sans-serif

### Arabic Typeface

**Cairo (Google Fonts)**
Used for: All Arabic text — display and interface
Weights used: Regular (400), SemiBold (600), Bold (700)
Note: Cairo is a humanist Arabic typeface designed for screen readability. It pairs well with Inter visually and has excellent Latin character support as a fallback, making it suitable as the single Arabic typeface for both display and body use.
RTL note: When Arabic is active, the entire layout flips to RTL. All directional spacing tokens (left/right padding, margins) must use logical CSS properties (`padding-inline-start`, `margin-inline-end`) rather than physical properties from day one.

### Type Scale

| Token | Size | Line Height | Weight | Usage |
|---|---|---|---|---|
| `text-display-xl` | 56px / 3.5rem | 1.15 | Bold | Homepage hero headlines |
| `text-display-lg` | 40px / 2.5rem | 1.2 | Bold | Section heroes, space name in hero |
| `text-display-md` | 32px / 2rem | 1.25 | Bold | Page titles, major headings |
| `text-heading-lg` | 24px / 1.5rem | 1.3 | SemiBold | Card headings, section titles |
| `text-heading-md` | 20px / 1.25rem | 1.4 | SemiBold | Sub-section headings |
| `text-heading-sm` | 16px / 1rem | 1.4 | SemiBold | Labels, form section headings |
| `text-body-lg` | 18px / 1.125rem | 1.6 | Regular | Long-form body text, descriptions |
| `text-body-md` | 16px / 1rem | 1.6 | Regular | Default body text, cards |
| `text-body-sm` | 14px / 0.875rem | 1.5 | Regular | Secondary info, captions, tags |
| `text-caption` | 12px / 0.75rem | 1.4 | Regular | Legal text, timestamps, fine print |
| `text-label` | 14px / 0.875rem | 1 | Medium | Button labels, form labels, nav items |
| `text-label-sm` | 12px / 0.75rem | 1 | Medium | Small badges, compact labels |

### Mobile Type Scale Adjustments

On viewports ≤ 768px, display sizes scale down:
- `text-display-xl` → 36px
- `text-display-lg` → 28px
- `text-display-md` → 24px

All other tokens remain unchanged on mobile.

---

## 5. Spacing & Layout System

### Base Unit
Base unit: **4px**. All spacing values are multiples of 4.

### Spacing Scale

| Token | Value | Usage |
|---|---|---|
| `space-1` | 4px | Micro gaps — icon to label, tight pairs |
| `space-2` | 8px | Inner padding for compact components |
| `space-3` | 12px | Default inner padding for small components |
| `space-4` | 16px | Standard component padding, card inner spacing |
| `space-5` | 20px | Medium gaps between related elements |
| `space-6` | 24px | Section padding, form group spacing |
| `space-8` | 32px | Large gaps between distinct content sections |
| `space-10` | 40px | Section vertical rhythm on mobile |
| `space-12` | 48px | Major section separation on desktop |
| `space-16` | 64px | Hero padding, above-the-fold vertical space |
| `space-20` | 80px | Large section padding on desktop |
| `space-24` | 96px | Maximum vertical section spacing |

### Grid System

**Desktop (1280px+ container)**
- 12-column grid
- Column width: flexible
- Gutter: 24px
- Outer margin: 80px

**Tablet (768px – 1279px)**
- 8-column grid
- Gutter: 20px
- Outer margin: 40px

**Mobile (< 768px)**
- 4-column grid
- Gutter: 16px
- Outer margin: 20px

### Breakpoints

| Token | Value | Target |
|---|---|---|
| `bp-mobile` | 375px | Small mobile (design baseline) |
| `bp-mobile-lg` | 480px | Large mobile |
| `bp-tablet` | 768px | Tablet portrait |
| `bp-tablet-lg` | 1024px | Tablet landscape / small laptop |
| `bp-desktop` | 1280px | Standard desktop |
| `bp-desktop-lg` | 1440px | Large desktop |

### Border Radius

| Token | Value | Usage |
|---|---|---|
| `radius-sm` | 4px | Tags, badges, small chips |
| `radius-md` | 8px | Buttons, input fields, small cards |
| `radius-lg` | 12px | Cards, panels, modals |
| `radius-xl` | 16px | Large cards, space cards in feed |
| `radius-2xl` | 24px | Hero elements, featured cards |
| `radius-full` | 9999px | Pills, avatar circles, round buttons |

### Elevation (Shadow)

| Token | Value | Usage |
|---|---|---|
| `shadow-sm` | `0 1px 3px rgba(0,0,0,0.08)` | Subtle lift for cards at rest |
| `shadow-md` | `0 4px 12px rgba(0,0,0,0.10)` | Cards on hover, dropdowns |
| `shadow-lg` | `0 8px 24px rgba(0,0,0,0.12)` | Modals, booking summary panel |
| `shadow-xl` | `0 16px 48px rgba(0,0,0,0.14)` | Full-screen overlays, drawers |

---

## 6. Core Components

### 6.1 Button

**Variants:**
- `Primary` — Filled, Cairo Sand background, white label. Used for the most important action on any screen. Max one per screen section.
- `Secondary` — Outlined, Cairo Sand border, Cairo Sand label. Used for secondary actions.
- `Ghost` — No border, no background, Cairo Sand label. Used for tertiary actions, links within content.
- `Danger` — Filled red, white label. Used for destructive actions (cancel booking, reject listing).
- `Disabled` — Neutral-300 background, Neutral-500 label. Non-interactive.

**Sizes:**
- `Large` — 52px height, 24px horizontal padding, `text-label` (14px Medium). Used for primary CTAs.
- `Medium` — 44px height, 20px horizontal padding, `text-label` (14px Medium). Default size.
- `Small` — 36px height, 16px horizontal padding, `text-label-sm` (12px Medium). Used in compact contexts.
- `Icon-only` — Square, equal to height. Must have aria-label.

**States:** Default / Hover / Pressed / Disabled / Loading (spinner replaces label)

**Touch target:** Minimum 44x44px on all interactive button sizes.

---

### 6.2 Space Card

The most repeated component in the platform. Two sizes.

**Standard Card (Browse feed)**
```
┌─────────────────────────────────┐
│  [Photo — 16:9, full width]     │
│                    [♡ Heart]    │
├─────────────────────────────────┤
│  [Area Tag]         [Price/hr]  │
│  Space Name                     │
│  One-line editorial description │
│  [Tag] [Tag] [Tag]              │
└─────────────────────────────────┘
```
- Border radius: `radius-xl`
- Shadow: `shadow-sm` at rest, `shadow-md` on hover
- Heart icon: top-right of photo, filled (saved) / outlined (unsaved)
- Area tag: `text-label-sm`, `color-neutral-500`
- Space name: `text-heading-md`, `color-neutral-900`
- Description: `text-body-sm`, `color-neutral-500`, max 2 lines, truncate with ellipsis
- Price: `text-heading-sm`, `color-primary`
- Vibe tags: pill style, `radius-full`, `color-primary-light` background, `color-primary` text

**Compact Card (Saved Spaces, Similar Spaces)**
Horizontal layout. Photo left (80x80px square), text right.

---

### 6.3 Input Field

```
[Label]
┌─────────────────────────────────┐
│  [Icon]  Placeholder text       │
└─────────────────────────────────┘
[Helper text or error message]
```
- Height: 52px
- Border: 1.5px `color-neutral-300`
- Border (focus): 2px `color-primary`
- Border (error): 2px `color-error`
- Background: `color-neutral-000`
- Border radius: `radius-md`
- Label: `text-label`, `color-neutral-700`, above field, never inside
- Helper text: `text-caption`, `color-neutral-500`
- Error text: `text-caption`, `color-error`, with warning icon

---

### 6.4 Tag / Chip

**Vibe Tag (display only)**
- Pill shape, `radius-full`
- Background: `color-primary-light`
- Text: `text-label-sm`, `color-primary`
- Padding: 6px 12px

**Filter Chip (interactive)**
- Default: `color-neutral-100` background, `color-neutral-700` text, `color-neutral-300` border
- Active: `color-primary` background, `color-neutral-000` text
- With remove icon (×) when active

**Status Badge**
- `PENDING` — `color-warning-bg` background, `color-warning` text
- `APPROVED` — `color-success-bg` background, `color-success` text
- `REJECTED` — `color-error-bg` background, `color-error` text
- `CANCELLED` — `color-neutral-100` background, `color-neutral-500` text
- `COMPLETED` — `color-neutral-100` background, `color-neutral-700` text
- `NO_SHOW` — `color-error-bg` background, `color-error` text

---

### 6.5 Navigation — Header

**Desktop structure:**
```
[Logo]  [Browse Spaces]  [List Your Space]        [Login]  [Sign Up ▶]
```
Height: 64px  
Background: White, with `shadow-sm` on scroll (transparent over hero)  
Active nav item: underline in `color-primary`

**Mobile structure:**
```
[Logo]                              [☰ Menu]
```
Height: 56px  
Mobile menu: Full-width drawer from top or side

---

### 6.6 Bottom Tab Bar (Mobile — Authenticated)

Height: 64px + safe area inset  
Background: White, `shadow-xl` (top shadow)  
Tab items: Icon (24px) + label (`text-caption`)  
Active tab: `color-primary` icon and text  
Inactive tab: `color-neutral-500` icon and text  
Badge: Red dot on Notifications / Requests tab

---

### 6.7 Modal / Dialog

- Max width: 480px (centered on desktop), full-width bottom sheet on mobile
- Overlay: `rgba(0,0,0,0.48)` backdrop
- Border radius: `radius-xl` (desktop), `radius-xl` top corners only (mobile bottom sheet)
- Shadow: `shadow-xl`
- Header: Title + close icon (×)
- Content: Scrollable if needed
- Footer: Action buttons, right-aligned on desktop, full-width stacked on mobile

---

### 6.8 Booking Summary Panel

Appears on desktop as a slide-in panel from the right. On mobile, slides up from the bottom as a partial sheet (60% screen height, expandable to full).

```
┌──────────────────────────────────────┐
│  [Space Name]              [× Close] │
│  ─────────────────────────────────── │
│  📅  Thursday, July 10               │
│  🕐  10:00 AM – 12:00 PM             │
│  ⏱   Duration:  [1h] [2h] [½ day]   │
│  💺  Seat: Window Bar A3 · Flexible  │
│  ─────────────────────────────────── │
│  Hourly rate     2 × 80 EGP          │
│  ─────────────────────────────────── │
│  Total           160 EGP             │
│                                      │
│  [    Continue to Book    ▶    ]      │
└──────────────────────────────────────┘
```

---

### 6.9 Empty State

Structure: Illustration (72px icon or spot illustration) + heading + body text + CTA button

Examples:
- No saved spaces: "Nothing saved yet — Start browsing and heart the spaces that catch your eye." → [Browse Spaces]
- No bookings: "No bookings yet — Find your next workspace and send your first request." → [Browse Spaces]
- No results: "No spaces match your filters — Try removing a filter or exploring a nearby area." → [Clear Filters]
- Host no listings: "You haven't listed a space yet — Share your space with Egypt's freelance community." → [Add Your Space]

---

### 6.10 Loading State

- **Skeleton screens** for all card-based lists (browse feed, saved spaces, booking list)
- Skeleton uses `color-neutral-100` base with a shimmer animation moving left to right
- Never use a spinner for full page loads — only for inline actions (button loading state, inline data refresh)
- Skeleton cards match the exact dimensions of the loaded cards to prevent layout shift

---

## 7. Iconography

- Icon set: **Lucide Icons** (open source, consistent stroke weight, excellent Arabic/RTL compatibility)
- Size tokens: 16px (inline), 20px (compact UI), 24px (standard), 32px (feature icons), 48px (empty states)
- Stroke weight: 1.5px for all icons at standard sizes
- Color: Inherits from text color unless specified otherwise
- All icon-only interactive elements must have an `aria-label`

**Key icons in use:**

| Context | Icon |
|---|---|
| Save / Favorite | Heart (outlined / filled) |
| Search | Search / Magnifier |
| Filter | Sliders / Filter |
| Time Slot | Calendar |
| Duration | Clock |
| Seat / Desk | Armchair |
| Location | Map Pin |
| WiFi | Wifi |
| Noise | Volume-1 / Volume-x |
| Price | Tag |
| Booking Status | Circle-check / Circle-x / Clock |
| Host / Space Owner | Building-2 |
| User / Account | User / User-circle |
| Notifications | Bell |
| Floor Plan | Layout |
| Vibe | Zap (busy) / Feather (quiet) |
| Expand view | Maximize-2 |
| Close | X |
| Arrow / Navigate | ChevronRight / ChevronLeft |
| Upload | Upload-cloud |

---

## 8. Motion & Micro-Interactions

### Principles
- Motion serves communication, not decoration
- Duration is short — 150ms for micro-interactions, 250ms for panel transitions, 350ms for page-level transitions
- Easing: `ease-out` for elements entering the screen, `ease-in` for elements leaving
- Respect `prefers-reduced-motion` — all animations degrade gracefully to instant state changes

### Key Interactions

| Interaction | Animation | Duration | Easing |
|---|---|---|---|
| Heart icon — save | Scale up 1.0→1.2→1.0, fill transition | 300ms | Spring |
| Filter chip — activate | Background fill slide from left | 150ms | ease-out |
| Booking summary panel — open (desktop) | Slide in from right | 250ms | ease-out |
| Booking summary panel — open (mobile) | Slide up from bottom | 300ms | ease-out |
| Time slot cell — select | Background color fill | 150ms | ease-out |
| Floor plan seat — select | Scale 1.0→1.15→1.0, color fill | 250ms | Spring |
| Button — loading state | Label fades, spinner fades in | 200ms | ease |
| Card — hover (desktop) | Shadow elevation change + subtle translate-y(-2px) | 200ms | ease-out |
| Skeleton — shimmer | Gradient sweep left to right, repeating | 1500ms | linear |
| Modal — open | Fade in backdrop + scale 0.95→1.0 | 250ms | ease-out |
| Bottom sheet — open | Slide up from bottom of viewport | 300ms | ease-out |
| Status badge — change | Cross-fade between states | 200ms | ease |
| Vibe indicator pulse | Opacity 0.6→1.0→0.6, repeating | 2000ms | ease-in-out |

---

## 9. IA Validation Notes

The approved IA has been reviewed against the UX design phase. The following observations and recommendations are noted before wireframing begins.

### Confirmed as Sound
- Separation of `/register` and `/register/host` is correct — the two journeys are meaningfully different and should not share a form.
- `/host` as a public landing page with `/host/dashboard` as the authenticated area is clean and correct.
- Slug-based public URLs (`/spaces/{slug}`) are correct for SEO and shareability.
- Bottom tab bar navigation for mobile (freelancer and host) is the right pattern for the core use cases.
- Admin sidebar navigation is appropriate — admin is a tool interface, not a browsable site.

### Risks Confirmed from PRD
1. **Booking context preservation through auth** — The most critical UX risk in the entire platform. The wireframe for the booking flow must explicitly show how context is preserved. This is not an implementation detail to be figured out later; the UX must design for it.
2. **Space Detail page weight on mobile** — This page carries the most content. Progressive disclosure through sticky section tabs ("About / Floor Plan / Availability / Vibe") is recommended to manage the scroll depth.
3. **Dual-role user context switching** — "Switch to Browsing" must be a first-class action in the host profile menu, not buried in settings.

### New UX Observations (not in PRD)
4. **No explicit onboarding for new freelancers** — After registration, new users land at `/dashboard` with no bookings, no saved spaces, and no context. The empty state design must carry the full onboarding weight. A 2-step welcome guide (here's how discovery works / here's how to book) should appear on first login only.
5. **Booking status page needs a "what's next" affordance** — Users in PENDING state will check their booking repeatedly. The booking detail page should show the expected response time as a countdown or progress indicator, not just a static status label.
6. **Host response window needs a visible commitment on space profiles** — "Typically responds within 4 hours" should appear on the space detail page, not just after a booking is submitted. This reduces pre-booking anxiety.
7. **Floor plan mobile interaction model** — On mobile, the floor plan within the space detail page cannot function adequately inline. The wireframes will use a dedicated "View Floor Plan" CTA that opens a fullscreen overlay, with the seat selection state returned to the parent booking flow on close.
8. **Admin approval queue needs a priority sort** — The PRD specifies "oldest first" but listings approaching 24-hour SLA should be visually elevated. A "Due soon" tag on listings approaching the review SLA is a simple addition with high operational value.

---

*Design System v1.0 — Complete. Wireframe phase follows.*
