# Product Requirements Document
## Workspace Booking Platform — Egypt

**Version:** 1.0  
**Status:** Final — MVP  
**Date:** June 2026  
**Phase:** Product Discovery Complete

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Goals & Success Metrics](#2-goals--success-metrics)
3. [MVP Scope](#3-mvp-scope)
4. [Core User Journeys](#4-core-user-journeys-summary)
5. [Functional Requirements](#5-functional-requirements)
6. [Business Rules](#6-business-rules)
7. [Roles & Permissions](#7-roles--permissions)
8. [Information Architecture Summary](#8-information-architecture-summary)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Assumptions & Constraints](#10-assumptions--constraints)
11. [Future Roadmap](#11-future-roadmap)

---

## 1. Executive Summary

### 1.1 Product Vision

To become Egypt's leading workspace discovery and booking platform — helping freelancers, creatives, and remote workers find spaces that fit not just their schedule, but their work style, mood, and energy.

### 1.2 Positioning Statement

The workspace platform that understands your work style, not just your calendar. Unlike generic booking aggregators, this platform leads with discovery — surfacing Egyptian coworking spaces, cafés, rooftops, libraries, and creative hubs through mood-based matching, rich vibe profiles, and spatial previews before asking for a booking.

### 1.3 Problem Statement

Finding a suitable place to work or study in Egypt is currently broken:

- **Discovery is fragmented.** There is no single destination to find and compare diverse workspace types. Freelancers rely on Facebook groups, word of mouth, and trial and error.
- **Vibe is invisible.** Listings on maps or social media show locations but communicate nothing about atmosphere, noise level, or whether the space fits your work mode.
- **Availability is opaque.** Most spaces cannot be queried digitally. Users call, message on WhatsApp, or simply show up hoping for a seat.
- **Pricing is ambiguous.** Many creative and coworking spaces in Egypt do not publish clear pricing online, causing users to abandon the search before even visiting.
- **Trust is low for new platforms.** The Egyptian market requires genuine transparency and honesty from platforms before users will commit to a booking.

### 1.4 Target Personas

**Primary Persona — The Freelancer**
A professional (designer, developer, consultant, writer, content creator) who works independently and books workspaces multiple times per week. Values reliability, practical amenities (WiFi, power, quiet), and a space that fits today's work mode. Has moderate willingness to pay for the right environment. Is networked and vocal — a strong source of organic referrals if the platform delivers.

**Secondary Persona — The Creative**
A writer, photographer, artist, or creative professional who values atmosphere and inspiration as much as practical amenities. Lower booking frequency than the freelancer but deeply aligned with the platform's differentiated positioning. The creative's sensibility shapes the platform's visual and editorial tone.

**Tertiary Personas (not optimized for in MVP)**
- University student: price-sensitive, high volume, lower booking frequency per individual
- Remote employee: books occasionally, may need spaces suitable for video calls
- Small team (2–5 people): needs group booking, out of scope for MVP

---

## 2. Goals & Success Metrics

### 2.1 Business Goals

- Build a supply base of curated, high-quality workspace listings across Cairo in MVP, with expansion to other Egyptian cities in Phase 2.
- Establish the platform as the go-to discovery tool for Egypt's freelance and creative community within 12 months of launch.
- Validate the Request-to-Book model as a trust-building mechanism before introducing online payments in Phase 2.
- Achieve a host response rate that sustains user trust — measured by response time and booking completion rate.

### 2.2 User Goals

**Freelancer**
- Find a workspace that matches today's work mode in under 3 minutes.
- Understand the atmosphere and layout of a space before arriving.
- Submit a booking request with full confidence in what happens next.
- Manage upcoming and past bookings in one place.

**Host**
- Get a space listed and discoverable with minimal effort.
- Control availability accurately without daily manual intervention.
- Handle booking requests quickly and with full context about the requester.
- Understand the platform's quality standards clearly before submitting a listing.

**Admin**
- Maintain platform quality by reviewing all listings before they go live.
- Monitor platform health across users, hosts, workspaces, and bookings.
- Act quickly on quality or conduct issues with clear tools for each.

### 2.3 MVP Success Metrics

| Metric | Target |
|---|---|
| Active workspace listings at launch | 20+ curated spaces |
| Average host response time | Under 4 hours |
| Booking request completion rate | 60%+ (request → confirmed) |
| Homepage mood selection engagement | 50%+ of visitors interact |
| Space detail page to booking initiation | 20%+ conversion |
| Saved spaces per active user | 3+ |
| Admin listing review turnaround | Under 24 hours |
| Mobile usability score | No critical friction points on iOS/Android browsers |

---

## 3. MVP Scope

### 3.1 Freelancer Features

| Feature | Priority |
|---|---|
| Mood-based workspace discovery (homepage) | Critical |
| Browse and filter spaces by area, vibe, type, price, amenities | Critical |
| Space detail page with vibe profile, amenities, pricing, hours | Critical |
| Interactive floor plan with zone and seat selection | Critical |
| Time slot matrix for availability visualization | Critical |
| Live Vibe Monitor (time-of-day pattern, host-configured) | Critical |
| Save spaces to favorites (database-persisted) | Critical |
| Request-to-Book flow with seat preference and note to host | Critical |
| Booking confirmation screen with next-step guidance | Critical |
| My Bookings — upcoming and past, with status visibility | Critical |
| Booking detail with current status and cancel option | Critical |
| User account creation and login (email + password) | Critical |
| Account settings — profile and password | Optional |

### 3.2 Host Features

| Feature | Priority |
|---|---|
| Host landing page explaining the value proposition | Critical |
| Host registration (separate from freelancer registration) | Critical |
| Guided multi-step listing builder (9 steps) | Critical |
| Listing preview before submission | Critical |
| Draft state — save and continue listing later | Critical |
| Floor plan editor — zone definition and seat configuration | Critical |
| Availability manager — weekly schedule and date overrides | Critical |
| Booking requests inbox — view, accept, decline | Critical |
| Booking request detail with requester context | Critical |
| Listing editor — update live listing content | Critical |
| Host dashboard — overview of listings, requests, availability | Critical |
| Vacation mode — temporarily deactivate listing | Optional |
| Host account settings — profile and password | Optional |

### 3.3 Admin Features

| Feature | Priority |
|---|---|
| Admin dashboard — platform overview metrics | Critical |
| Listing approval queue — pending submissions | Critical |
| Listing review screen with inline feedback tools | Critical |
| Approve / Request Changes / Reject actions on listings | Critical |
| User management — view, suspend, activate | Critical |
| Host management — view, monitor response rates, suspend | Critical |
| Workspace management — view all listings, deactivate any | Critical |
| Booking overview — platform-wide booking activity | Critical |
| Booking detail — admin view | Optional |
| User detail page | Optional |
| Host detail page | Optional |

### 3.4 Out of Scope / Future Features

The following are explicitly excluded from MVP and deferred to future phases:

- Online payments and payment gateway integration
- Reviews and ratings system
- Workspace personality quiz / recommendation engine
- "Right now" spontaneous availability mode
- Curated editorial collections
- User work journals / space stories
- Team / group booking
- Corporate accounts
- Recurring bookings / membership plans
- Native mobile applications (iOS / Android)
- Multi-city expansion beyond Cairo
- Live crowd-sourced vibe check-in data
- Host earnings dashboard
- Notification center (in-app full inbox)
- Space events and workshops listings
- API for third-party host system integration

---

## 4. Core User Journeys (Summary)

### 4.1 Freelancer Journey

**Discover → Evaluate → Book → Confirm**

1. User arrives on the homepage and selects a work mode (Deep Focus / Creative Flow / Team Session / Just Browsing) or scrolls to a curated feed.
2. User browses space cards filtered by mood. Each card communicates vibe and character, not just category.
3. User opens a space detail page and reads the "About," "Best for / Not ideal for," amenities, and pricing.
4. User explores the interactive floor plan to understand the layout and optionally selects a preferred seat or zone.
5. User views the time slot matrix, selects an available date and time, and adjusts duration. A booking summary panel appears.
6. User taps "Continue to Book." If not logged in, a lightweight sign-up prompt appears. Booking context is preserved through authentication.
7. User reviews the full booking summary, adds an optional note to the host, and submits the request.
8. User receives a confirmation screen with clear next-step expectations and expected response time.
9. User can monitor booking status in My Bookings and cancel a pending request before host response.

**Save to Favorites**
At any point during browsing or on the space detail page, the user can save a space. Favorites are database-persisted. Saved spaces are accessible from the user's profile at any time.

### 4.2 Host Journey

**List → Configure → Manage**

1. Host visits the host landing page and creates an account via a separate registration flow.
2. Host completes the guided 9-step listing builder: basic info, about the space, photos, amenities, floor plan zones, pricing, availability schedule, vibe patterns, and preview.
3. Listing is submitted for admin review. Host receives a notification when approved or when changes are requested.
4. Post-approval, host manages their availability calendar — setting weekly schedules and blocking dates.
5. When a booking request arrives, the host receives a notification and reviews the request in their inbox.
6. Host accepts or declines the request. If declined, a reason is selected from a preset list with an optional note.
7. Accepted bookings are confirmed to both parties. The slot is locked in the availability matrix.
8. Unresponded requests auto-expire after the host's configured response window. The user is notified automatically.

### 4.3 Admin Journey

**Review → Approve / Feedback → Monitor**

1. Admin logs in to the admin dashboard and sees a count of pending listing submissions.
2. Admin opens the listing approval queue and selects a listing for review.
3. Admin reviews the full listing — photos, description, pricing, availability, floor plan — against platform quality standards.
4. Admin chooses one of three actions:
   - **Approve:** Listing goes live immediately. Host is notified.
   - **Request Changes:** Admin attaches inline feedback per section. Listing returns to host as a draft. Host edits and resubmits.
   - **Reject:** Admin selects a reason and adds an optional note. Host is notified. Listing is archived.
5. Admin monitors user and host activity through the management sections and takes action (suspend, deactivate) when required.

---

## 5. Functional Requirements

### 5.1 Discovery

- The homepage presents a mood selector with four options: Deep Focus, Creative Flow, Team Session, Just Browsing.
- Selecting a mood pre-filters the space feed using corresponding vibe tags.
- Skipping the mood selector defaults to a curated full feed.
- Each space card displays: primary photo, space name, neighborhood, 2–3 vibe tags, price indicator (EGP/hour range), and a one-line editorial description.
- The Browse page provides filter controls for: area/neighborhood, vibe tags, space type, amenities, and price range.
- Filters apply in real time. A live result count updates as each filter is toggled.
- Active filters are shown as removable chips above the feed.
- When no results match, the closest available results are shown with an explanation — never a blank state.
- Spaces are ordered by a relevance algorithm that considers mood selection, area, and featured status. Exact algorithm is an implementation decision.

### 5.2 Workspace Profiles

Each space detail page must include:

- Hero image or ambient video loop (above the fold)
- Space name, neighborhood tag, and vibe tags
- Open/closed status for today with current day hours
- Quick stats bar: noise level indicator, WiFi quality, price range, space type
- "About this space" — character-driven editorial description (not marketing copy)
- "Best for" — list of work styles and scenarios this space suits well
- "Not ideal for" — honest list of scenarios this space does not suit (required field, not optional)
- Amenities icon row with labels
- Full pricing breakdown: hourly rate, half-day rate (if set), full-day rate (if set), weekend pricing note (if different)
- Weekly hours schedule
- Interactive Floor Plan section
- Time Slot Matrix section
- Live Vibe Monitor section
- "Similar spaces" section at the bottom (based on area and vibe tags)
- Save to Favorites control (heart icon, persistent)

The full address of the workspace is not shown on the public profile. It is revealed in the booking confirmation after approval.

### 5.3 Favorites

- Any authenticated user can save a workspace by tapping the heart icon on a space card or detail page.
- Favorites are stored in the database and persist across sessions and devices.
- Unauthenticated users who tap the heart are shown a lightweight prompt to sign up or log in, with their intended save action preserved after authentication.
- The Saved Spaces page displays saved workspaces as rich cards, identical in quality to the browse feed.
- Users can remove a space from favorites at any time.
- No limit on the number of saved spaces per user in MVP.

### 5.4 Interactive Floor Plan

- Each workspace has one floor plan in MVP, comprising named zones and individual desks/seats.
- The floor plan is displayed as a stylized illustrated top-down view — not an architectural drawing.
- Zones are color-coded and labeled. Each zone has a name, atmosphere type, and seat count summary.
- Tapping a zone reveals its seat-level detail.
- Each desk/seat shows: label, type (desk, lounge, bar stool, booth, standing, outdoor), notes (e.g. "near window, power outlet"), and current status for the selected time slot.
- Seat status states: Available, Booked (for the selected time), Unavailable (permanently marked by host).
- The user can select a preferred seat or zone. Selection is carried into the booking request as a preference — not a guarantee. The host confirms the actual seat.
- A "No preference" option is always available for users who do not wish to specify.
- On mobile, the floor plan is accessible via a dedicated expanded view.
- The floor plan updates seat availability in response to the time slot selected in the Time Slot Matrix.

### 5.5 Time Slot Matrix

- The Time Slot Matrix is displayed on the space detail page adjacent to or below the floor plan.
- The matrix shows rows for dates (today + next 14 days) and columns for time blocks.
- Time block granularity is configurable per workspace (default: 1-hour blocks).
- Cell states: Available (open), Limited (few seats remaining — amber), Booked (fully occupied — muted), Closed (space not open at that time — neutral).
- Tapping an available cell opens a booking summary panel.
- The booking summary panel shows: selected date, start time, duration selector, seat preference (from floor plan or flexible), and calculated price. Price updates in real time as duration changes.
- Duration options: 1 hour, 2 hours, half-day, full-day (only options valid within the space's open hours and the selected start time are shown).
- If the selected duration extends into a booked cell, the system highlights the conflict and suggests the nearest available window.
- If no slots are available in the next 14 days, the earliest available date beyond that window is surfaced.
- A "Notify me when available" option is shown on fully booked spaces (post-MVP feature — UI placeholder acceptable in MVP).

### 5.6 Live Vibe Monitor

- The Live Vibe Monitor is displayed on the space detail page as an ambient contextual indicator.
- In MVP, the monitor is powered by host-configured vibe patterns — not real-time data.
- Hosts configure three time-of-day patterns per weekday: Morning (8am–12pm), Afternoon (12pm–5pm), Evening (5pm–10pm). Each is set to Quiet, Moderate, or Busy.
- Hosts can optionally add a weekend deviation note.
- The monitor displays the current time-of-day pattern as a plain-language phrase: e.g. "Usually quiet at this time," "Typically busy on weekday afternoons," "Relaxed weekend mornings."
- The visual treatment is ambient — a subtle animated indicator that communicates energy level without presenting as a data dashboard.
- In post-MVP phases, the monitor will incorporate crowd-sourced check-in data from users who have visited the space.

### 5.7 Request-to-Book Flow

The booking model for MVP is Request to Book — not instant confirmation.

**Flow steps:**

1. User selects date, time, and duration from the Time Slot Matrix.
2. User optionally selects a preferred seat or zone from the floor plan.
3. User taps "Continue to Book."
4. If unauthenticated, a lightweight sign-up or login prompt appears. Booking context (space, slot, seat preference) is preserved through the authentication step and restored afterward.
5. The Booking Request screen displays: space name, date, time, duration, seat preference, price breakdown, and the space's cancellation policy in plain language.
6. User optionally adds a note to the host (free text, with guiding prompt examples).
7. User submits the request. The CTA label is "Send Booking Request" — not "Book Now."
8. The Booking Confirmation screen confirms: request has been sent, expected response time based on host's response window setting, and instructions for cancelling before confirmation.
9. The system notifies the host of the new request.
10. A pending booking record is created. The slot is soft-blocked for other users while the request is pending.
11. The request expires automatically if the host does not respond within their configured response window. The user is notified of expiry.

### 5.8 Workspace Management (Host)

**Listing Builder — 9 Steps:**

| Step | Content |
|---|---|
| 1. Basic Info | Space name, type, neighborhood, headline (max 60 chars) |
| 2. About the Space | Guided prompts: who comes here, what makes it different, best for, not ideal for |
| 3. Photos | Upload with category prompts (Hero, Common Area, Detail, Outdoor). Min 3 required to publish. |
| 4. Amenities | Checkbox selection from predefined list + custom field |
| 5. Floor Plan | Zone editor: zone name, description, atmosphere type, seat count, seat types |
| 6. Pricing | Hourly (required), half-day, full-day, weekend multiplier |
| 7. Availability & Rules | Weekly schedule, min booking duration, advance notice, response window, cancellation policy |
| 8. Vibe Patterns | Morning / Afternoon / Evening energy level per weekday + weekend note |
| 9. Preview & Submit | Full user-facing preview with edit navigation. Submit triggers admin review. |

- Required steps to publish: Basic Info, Photos, Pricing, Availability & Rules.
- All other steps are strongly encouraged but non-blocking.
- Listings with a floor plan and vibe patterns display a "Complete Profile" indicator visible to users.
- Draft state is persisted. Hosts can save and resume at any step.
- A host may have multiple workspace listings under one account.
- Hosts can edit a live listing at any time. Edits to pricing and availability take effect immediately. Edits to core description fields (name, about, photos) trigger a re-review by admin.
- Hosts can temporarily deactivate a listing (vacation mode) without deleting it.

**Availability Management:**
- Hosts set a recurring weekly schedule (open/close time per day, or mark day as closed).
- Hosts can override specific dates: block a date, extend hours for a special event, or mark a different schedule.
- Blocking a date that has pending or confirmed bookings triggers a warning and requires explicit confirmation before proceeding.
- The availability calendar shows confirmed bookings overlaid on the schedule.

**Booking Request Management:**
- Incoming requests appear in the Booking Requests Inbox, sorted by urgency (soonest expiry first).
- Each request card shows: requester name, requested date/time/duration, time remaining to respond.
- Full request detail shows: all booking fields, requester's note, and the requested slot visualized on the availability calendar.
- Host actions: Accept or Decline.
- Accepting locks the slot and notifies the user.
- Declining requires selecting a reason from a preset list (slot unavailable, maintenance, capacity issue, other). An optional note to the user is supported.
- Requests not responded to within the response window auto-expire. Both parties are notified.

### 5.9 Listing Approval (Admin)

- All new workspace listings enter a PENDING_REVIEW state upon submission and are invisible to the public until approved.
- The admin listing approval queue shows all pending submissions, sorted oldest first.
- The review screen shows the full listing as users will see it, with a parallel admin checklist sidebar.
- Admin checklist items: photo quality and quantity, description completeness, "not ideal for" field present, pricing complete, availability configured, no misleading claims.
- Admin actions: Approve, Request Changes, Reject.
- Approve: listing status changes to ACTIVE and becomes publicly visible. Host is notified by email.
- Request Changes: admin attaches inline comments per section. Listing returns to host as an editable draft with comments visible. Host resubmits, triggering re-review. Resubmissions are flagged in the queue for context.
- Reject: admin selects from preset rejection reasons and optionally adds a note. Host is notified. Listing is archived and not publicly visible.
- Re-reviewed listings display the original submission and the change history for admin context.

---

## 6. Business Rules

### 6.1 Booking Lifecycle

The booking lifecycle follows six defined states:

```
PENDING → APPROVED
PENDING → REJECTED
PENDING → CANCELLED  (by user, or by system on expiry)
APPROVED → CANCELLED (by user, host, or admin)
APPROVED → COMPLETED (auto, when session end time passes)
APPROVED → NO_SHOW   (by host, within a window after session start)
```

**PENDING**
- Created when a user submits a booking request.
- The requested slot is soft-blocked — no other booking requests can be submitted for the exact same desk during the pending window.
- Expires automatically after the host's configured response window (default: 4 hours). Expiry transitions status to CANCELLED and notifies the user.
- User may cancel a pending request at any time before host response.

**APPROVED**
- Host accepts the request.
- The slot is hard-locked. No further requests can be submitted for that desk/time combination.
- Both parties receive a confirmation notification.
- Price is locked at the amount calculated at the time of request creation.

**REJECTED**
- Host declines the request. A reason is recorded.
- The slot becomes available again immediately.
- User is notified with the reason.

**CANCELLED**
- Can occur from PENDING (user cancels, or system expires) or APPROVED (user, host, or admin cancels).
- The party responsible for cancellation is recorded (USER, HOST, ADMIN).
- Cancellation reason is recorded.
- Cancellation against an approved booking is governed by the workspace's cancellation policy. Refund logic is deferred to Phase 2 (payments).
- The slot becomes available again upon cancellation.

**COMPLETED**
- Triggered automatically by the system when the booking's end date and time have passed and the booking is in APPROVED state.
- Completion enables the user to write a review for the workspace (future — Phase 2).

**NO_SHOW**
- The host explicitly marks a booking as no-show after the session's start time has passed.
- Distinct from CANCELLED. No cancellation policy applies.
- Recorded for host trust metrics and future policy enforcement.
- The host has a defined window (e.g. 2 hours post-session-start) to mark no-show; after that, the booking auto-completes.

### 6.2 Approval Rules

- No workspace listing is publicly visible until an admin approves it.
- Edits to a live listing's core content fields (name, description, photos) trigger re-review and the listing remains live during re-review (it does not revert to PENDING_REVIEW unless the admin flags it).
- A listing that receives a "Request Changes" response can be resubmitted unlimited times.
- A rejected listing cannot be directly reinstated. The host must create a new listing.
- The admin's review target SLA is 24 hours from submission.
- Admin decisions (approve, reject, request changes) are logged with the admin's identity and timestamp for audit purposes.

### 6.3 Favorites Persistence

- Favorites are stored in the database, linked to the authenticated user's account.
- Favorites persist across devices and sessions.
- If a workspace is deactivated or deleted, it is removed from all users' favorites gracefully — no broken references displayed.
- A user favoriting the same workspace twice has no effect (idempotent). No error is shown; the saved state is simply confirmed.

### 6.4 Authentication Rules

- Authentication is email + password for MVP.
- Email verification is required before a user can submit a booking request or publish a listing.
- Password reset is available via email link with a time-limited token.
- Freelancer and host registrations are separate flows with distinct onboarding paths, but both result in a unified user account that can hold multiple roles.
- A user with both FREELANCER and HOST roles can switch between browsing context and host dashboard without logging out.
- Admin accounts are created directly in the system — there is no public admin registration.
- All authenticated routes require a valid session. Expired or invalid sessions redirect to the login page, with the intended destination preserved in the redirect.
- Booking context (space, slot, seat) is preserved through the login/registration flow and restored immediately after authentication.

---

## 7. Roles & Permissions

### 7.1 Role Definitions

| Role | Description |
|---|---|
| FREELANCER | Default role for registered users who browse and book workspaces. |
| HOST | Users who list and manage workspace spaces. May also hold the FREELANCER role simultaneously. |
| ADMIN | Platform operators with full read and write access to all platform entities. Created directly — no public registration. |

### 7.2 Permission Matrix

| Action | FREELANCER | HOST | ADMIN |
|---|---|---|---|
| Browse spaces (public) | ✓ | ✓ | ✓ |
| View space detail pages | ✓ | ✓ | ✓ |
| Save spaces to favorites | ✓ | ✓ | ✓ |
| Submit a booking request | ✓ | ✓ (as freelancer) | ✓ |
| View own bookings | ✓ | ✓ | ✓ |
| Cancel own pending booking | ✓ | ✓ | ✓ |
| Cancel own approved booking | ✓ | ✓ | ✓ |
| Create a workspace listing | ✗ | ✓ | ✓ |
| Edit own workspace listing | ✗ | ✓ (own only) | ✓ |
| Manage workspace availability | ✗ | ✓ (own only) | ✓ |
| View incoming booking requests | ✗ | ✓ (own workspaces) | ✓ |
| Accept or decline booking requests | ✗ | ✓ (own workspaces) | ✓ |
| Mark no-show | ✗ | ✓ (own workspaces) | ✓ |
| View all platform users | ✗ | ✗ | ✓ |
| Suspend or activate user accounts | ✗ | ✗ | ✓ |
| Approve, reject, or request changes on listings | ✗ | ✗ | ✓ |
| Deactivate any workspace listing | ✗ | ✗ | ✓ |
| View all platform bookings | ✗ | ✗ | ✓ |
| Cancel any booking | ✗ | ✗ | ✓ |
| Access admin dashboard | ✗ | ✗ | ✓ |

### 7.3 Route Protection

- `/host/*` routes require HOST or ADMIN role.
- `/admin/*` routes require ADMIN role exclusively.
- `/my-bookings/*`, `/saved-spaces`, `/dashboard`, `/settings/*` require any authenticated user.
- Public routes (`/`, `/spaces`, `/spaces/{slug}`, `/host` landing page) are accessible without authentication.
- Resource ownership is enforced at the service layer — a HOST user cannot modify another host's workspace or view another host's booking requests.

---

## 8. Information Architecture Summary

### 8.1 Sitemap

**Public**
```
/                               Homepage
/spaces                         Browse / Discover
/spaces?q=&area=&vibe=&type=    Filtered search results
/spaces/{slug}                  Space detail page
/login                          Login
/register                       Freelancer registration
/register/host                  Host registration
/forgot-password                Forgot password
/reset-password                 Password reset
/host                           Host landing page (public)
```

**Freelancer (Authenticated)**
```
/spaces/{slug}/book             Booking flow — slot selection
/spaces/{slug}/book/confirm     Booking flow — confirm request
/bookings/{id}/confirmation     Booking confirmation
/dashboard                      User dashboard
/my-bookings                    Booking list
/my-bookings/{id}               Booking detail
/saved-spaces                   Saved workspaces
/settings/profile               Profile settings
/settings/password              Password settings
```

**Host (Authenticated)**
```
/host/dashboard                 Host dashboard
/host/workspaces                Workspace listings list
/host/workspaces/new            New listing wizard
/host/workspaces/{id}           Workspace detail and edit
/host/workspaces/{id}/availability    Availability manager
/host/workspaces/{id}/floor-plan     Floor plan editor
/host/bookings                  Booking requests inbox
/host/bookings/{id}             Booking request detail
/host/settings/profile          Host profile settings
/host/settings/password         Password settings
```

**Admin (Authenticated)**
```
/admin                          Admin dashboard
/admin/users                    User management
/admin/users/{id}               User detail
/admin/hosts                    Host management
/admin/hosts/{id}               Host detail
/admin/workspaces               Workspace management
/admin/workspaces/pending       Listing approval queue
/admin/workspaces/{id}          Workspace detail and review
/admin/bookings                 Booking overview
/admin/bookings/{id}            Booking detail
/admin/settings                 Admin settings
```

### 8.2 Navigation Structure

**Public header:** Logo | Browse Spaces | List Your Space | Login | Sign Up (CTA)

**Freelancer header:** Logo | Browse Spaces | Saved Spaces (heart icon) | Notifications (bell) | Profile menu

**Host header:** Logo | Host Dashboard | My Workspaces | Booking Requests (with badge) | Notifications | Profile menu

**Admin:** Persistent left sidebar navigation. Items: Dashboard / Users / Hosts / Workspaces / Bookings / Settings.

**Mobile navigation:** Bottom tab bar for primary actions. Hamburger menu for secondary items.
- Freelancer tabs: Home / Browse / Saved / Bookings / Profile
- Host tabs: Dashboard / Workspaces / Requests / Profile
- Admin: Responsive layout optimized for tablet in MVP; dedicated mobile admin experience deferred.

**Footer (public):** Logo + mission statement | Explore links | Host links | Company links (About, Contact, Privacy, Terms)

### 8.3 Core Screens

| Screen | Route | Role |
|---|---|---|
| Homepage | / | Public |
| Browse / Discover | /spaces | Public |
| Space Detail | /spaces/{slug} | Public |
| Login | /login | Public |
| Freelancer Registration | /register | Public |
| Host Landing | /host | Public |
| Host Registration | /register/host | Public |
| Booking Flow | /spaces/{slug}/book | Freelancer |
| Booking Confirmation | /bookings/{id}/confirmation | Freelancer |
| My Bookings | /my-bookings | Freelancer |
| Saved Spaces | /saved-spaces | Freelancer |
| Host Dashboard | /host/dashboard | Host |
| Listing Builder | /host/workspaces/new | Host |
| Availability Manager | /host/workspaces/{id}/availability | Host |
| Booking Requests Inbox | /host/bookings | Host |
| Admin Dashboard | /admin | Admin |
| Listing Approval Queue | /admin/workspaces/pending | Admin |
| Listing Review | /admin/workspaces/{id} | Admin |
| User Management | /admin/users | Admin |
| Booking Overview | /admin/bookings | Admin |

---

## 9. Non-Functional Requirements

### 9.1 Performance

- The homepage and Browse page must load initial content within 2.5 seconds on a standard 4G connection.
- Space detail pages — including floor plan and time slot matrix — must be interactive within 3 seconds on mobile.
- Time slot matrix availability updates (after selecting a date) must respond within 500ms.
- Floor plan seat status updates when a time slot is selected must be instantaneous (client-side derived from loaded data).
- Images must be delivered in modern formats (WebP) and at responsive sizes. Hero images must not block page rendering.
- Pagination or infinite scroll is required on the Browse page — full listing loads are not acceptable at scale.

### 9.2 Security

- All communication between client and server must use HTTPS.
- Passwords must be stored as cryptographic hashes using a modern, slow hashing algorithm. Plain-text passwords are never stored or logged.
- Password reset tokens must be time-limited (maximum 1 hour) and single-use.
- Email verification tokens must be time-limited.
- Authentication sessions must expire after a reasonable inactivity period.
- Full workspace addresses are not exposed in API responses for public or pre-booking requests. Address is revealed only in confirmed booking detail responses.
- All user-generated text inputs are sanitized before storage and display to prevent injection attacks.
- Admin routes must be protected by role validation on every request — client-side role checks alone are not sufficient.
- File uploads (images) must be validated for type and size before acceptance. Uploaded files are stored in object storage, not the application server's filesystem.
- Rate limiting is applied to authentication endpoints (login, registration, password reset) to prevent brute-force attacks.

### 9.3 Mobile-First Experience

- All user-facing screens (public, freelancer, host) must be fully functional and visually polished on mobile browsers (iOS Safari, Android Chrome) at 375px minimum viewport width.
- Touch targets must meet a minimum size of 44x44px.
- The booking flow, floor plan interaction, and time slot matrix must be fully usable on a mobile touchscreen without horizontal scrolling.
- Bottom tab navigation replaces header navigation on mobile for freelancer and host roles.
- The floor plan view on mobile opens as a dedicated expanded/fullscreen view to ensure usability at small screen sizes.
- Admin interface is designed for desktop and tablet. A basic responsive layout is acceptable for admin on mobile in MVP.

### 9.4 Accessibility

- All interactive elements must be keyboard-navigable.
- All images must include meaningful alt text (enforced in the host listing builder with a guidance prompt).
- Color is never the sole means of communicating status — all status indicators (time slot states, booking status badges) use both color and an icon or text label.
- Minimum contrast ratio of 4.5:1 for all body text against backgrounds (WCAG AA).
- Form inputs must have visible, associated labels — placeholder text alone is not a substitute for labels.
- Error messages must be descriptive and associated with the relevant input field.
- The mood selector on the homepage must be operable via keyboard and screen reader.

Note: Full WCAG compliance validation requires manual testing with assistive technologies and expert accessibility review beyond this document.

### 9.5 Scalability Considerations

The following decisions support future scale without over-engineering the MVP:

- UUIDs as primary keys support distributed record generation and safe URL exposure without sequential ID enumeration.
- Workspace address is stored in the database but controlled at the API access layer — no schema changes required to modify visibility rules.
- The roles model supports multiple roles per user — no migration required to support dual freelancer/host accounts.
- Vibe patterns are structured data (not free text) — enables algorithmic use in future recommendation features.
- The Notification entity is defined now, enabling in-app notifications to be implemented in Phase 2 without schema changes.
- The Review entity is defined now with the correct constraints (one per completed booking) to prevent retrofitting.
- The AvailabilityOverride table separates exception handling from the recurring schedule — supports complex scheduling rules in future without structural changes.
- Booking price is captured at creation time, not calculated dynamically — protects historical integrity regardless of future pricing changes.

---

## 10. Assumptions & Constraints

### Assumptions

- **Market:** Sufficient supply of distinctive, bookable workspaces exists in Cairo to seed a meaningful initial listing catalogue (target: 20+ at launch).
- **Host readiness:** Workspace hosts are willing to manage availability and respond to booking requests digitally. The platform must accommodate hosts who are not digitally sophisticated — onboarding complexity is a direct risk to supply quality.
- **Payment deference:** The Egyptian market's current trust level with new platforms is low enough that a Request-to-Book model (no online payment) is the right choice for MVP. Payment integration in Phase 2 assumes a validated transaction base from MVP.
- **Language:** The MVP is built in English first. Arabic localization is a future-phase requirement but the UI must be designed with right-to-left (RTL) layout support in mind to avoid a costly rewrite.
- **Connectivity:** Target users access the platform primarily via mobile on 4G connections. Performance standards are set accordingly.
- **Admin capacity:** In MVP, the admin approval queue is managed manually by a small internal team. The 24-hour review SLA assumes a manageable submission volume in early operation.
- **Single city:** MVP targets Cairo. The data model supports multi-city (city field on Workspace) but no multi-city browsing, filtering, or city-specific curation is built in MVP.

### Constraints

- **No payments in MVP:** The booking flow ends at request submission. Payment collection, refund processing, and cancellation fee enforcement are Phase 2.
- **No real-time data:** The Live Vibe Monitor in MVP is powered entirely by host-configured patterns. Real-time or crowd-sourced vibe data requires critical user mass and is deferred.
- **No native mobile apps:** The platform is web-first (responsive). Native iOS and Android apps are post-MVP.
- **No reviews in MVP:** Review functionality is defined in the data model but not surfaced to users until Phase 2 when sufficient booking volume exists to make reviews meaningful.
- **No team bookings in MVP:** All bookings are single-user. Group or team reservation flows are out of scope.
- **Slug immutability:** Workspace slugs are set at creation time and cannot be changed. Display names can be updated freely. This is a data integrity constraint that must be communicated clearly to hosts.
- **Single floor plan per workspace in MVP:** The data model supports future multi-floor expansion, but the MVP listing builder and floor plan editor only support one floor plan per workspace.
- **Address privacy:** The full address of a workspace is withheld from public profiles and unauthenticated API responses. It is revealed only in approved booking confirmation details. This is a platform-level policy, not a host preference.

---

## 11. Future Roadmap

### Phase 2 — Trust & Transactions

**Goal:** Replace the manual confirmation flow with real payments. Add the social proof layer that converts hesitant users.

- Online payment integration (card and mobile wallet options relevant to the Egyptian market)
- Cancellation policies enforced with refund logic
- Reviews and ratings — post-completed-booking, with context tags
- Host responses to reviews
- Verified listings badge for consistently high-quality hosts
- Email notifications — booking reminders, confirmations, status changes (transactional email system)
- In-app notification center (reads from the Notification entity already defined)
- Improved host dashboard with earnings summary
- Arabic language localization and RTL layout support
- "Notify me when available" feature for fully booked spaces

### Phase 3 — Intelligence & Community

**Goal:** Make the platform feel like it knows you. Build the community layer that creates loyalty and differentiates from any generic competitor.

- Workspace personality quiz — a short, delightful profiling experience that recommends spaces based on work style
- "Right now" mode — surfaces spaces likely available and quiet in the next 2 hours based on time-of-day patterns and availability data
- Crowd-sourced vibe check-ins — users arriving at a space can log the current energy; aggregated into the Live Vibe Monitor
- Curated editorial collections — "Best spots for deep focus in Cairo," "Affordable options near universities" — human-curated, editorially driven
- Recurring bookings — users can set up a regular slot at a favourite space
- Team booking — reserve for a group of 2–5, with seat selection for multiple people
- Space events — hosts can post workshops, community sessions, or events tied to their space listing

### Phase 4 — Scale & Ecosystem

**Goal:** Expand geographically and build the infrastructure layer for workspace culture across Egypt.

- Multi-city expansion — Alexandria, Mansoura, New Capital, and beyond
- Corporate accounts — companies booking on behalf of employees, with billing and reporting
- Host analytics — peak hours, user demographics, revenue insights, occupancy rates
- API access for hosts — sync availability from their own property management systems
- Loyalty and credits system — rewards for frequent bookers and quality hosts
- White-label or partnership opportunities with coworking networks and real estate operators
- Mobile applications — native iOS and Android, built on the validated web experience

---

*Document prepared following the product discovery and analysis phase. All decisions in this PRD represent approved product directions confirmed through iterative stakeholder review.*

*Next phase: UX Design System and Wireframes.*
