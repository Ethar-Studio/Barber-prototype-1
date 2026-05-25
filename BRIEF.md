# Barbershop Booking Website — Brief

Build a bilingual (English + Arabic) barbershop website prototype where visitors can reserve a chair. The site must work end-to-end without a backend — submissions are saved to `localStorage`, with a single clearly-marked function ready to be swapped to Firebase later.

**Design is fully open.** Pick your own aesthetic direction — minimal, maximalist, retro, brutalist, whatever fits. Make distinctive type/color/motion choices. The list below is functional requirements only.

---

## Stack

- Plain HTML + CSS + vanilla JS (ES modules). No framework, no build step.
- Open `index.html` via a local HTTP server (`python -m http.server 8000`) — ES modules don't load from `file://`.
- Suggested folder layout:
  ```
  ├── index.html, services.html, book.html, mine.html
  ├── README.md, BRIEF.md
  ├── assets/   — images
  ├── css/      — styles
  └── js/       — app.js, i18n.js, data.js
  ```

---

## Pages

1. **Home (`index.html`)** — hero with brand identity, intro copy, primary "Reserve" CTA, list of barbers, services teaser linking to the services page, secondary CTA band.
2. **Services (`services.html`)** — full menu of services with name, short description, duration, and price.
3. **Book (`book.html`)** — the booking flow (see below).
4. **My Bookings (`mine.html`)** — list of past/upcoming reservations from `localStorage`, with cancel action. Empty state when none.

Every page has the same header (logo wordmark, primary nav, language toggle) and footer (hours, address, legal). The active nav link is highlighted.

---

## Booking flow (the core feature)

Four steps on `book.html`, with a persistent **table-of-contents sidebar / progress indicator** that updates as the user picks each thing. A running **Total** updates in real time.

### Step 1 — Service (multi-select)
- Show all 5 services. User can pick **one or more** (toggle).
- "Continue" button is disabled until at least one service is picked.
- The sidebar shows the service name when 1 is picked, or `"N services"` when 2+.
- Total = sum of selected services' prices.

### Step 2 — Barber (single-select)
- Show all barbers. Tap to pick. **Auto-advances** to step 3 on selection.

### Step 3 — Date & Time
- A horizontally-scrollable **date strip** showing 60 days starting today. User can swipe / scroll to see future months.
- **Arrow buttons** (prev/next) above the strip page through ~7 days at a time.
- A **month label** above the strip updates to show the currently-visible month (e.g. "MAY" or "MAY / JUN" when the visible range spans two months).
- Time slots grouped into **Morning / Afternoon / Evening** sections, each in its own grid, so the layout never has a ragged trailing row.
- Slots are 10:00 → 21:00 every 30 min. Fridays before 14:00 are disabled.
- Continue disabled until both date AND time are picked.

### Step 4 — Your Details
- Form: full name (required), phone (required, regex `^[+\d][\d\s-]{7,15}$`), notes (optional).
- Continue button label changes to "Confirm Reservation" on this step.
- Validation shows inline errors; chapter sidebar updates with the user's name as they type.

### Confirmation
- After submit: replace the step content with a confirmation screen showing a generated booking ID (format `BK-XXXXXXXX`), a thank-you message, and two CTAs: "Book another" (resets the flow) and "See my bookings" (navigates to `mine.html`).
- Hide the Back/Continue nav on the confirmation screen.

### Selection feedback
- Selected service rows show a clear visual state (e.g. a subtle background tint + a marker bar), not flashy.
- All transitions feel instant — no fake network latency.

---

## Language toggle (EN / ع)

- A toggle in the header switches the entire site between English and Arabic.
- Choice persists across pages via `localStorage`.
- Arabic flips the layout to RTL (`<html dir="rtl">`).
- Implementation: every translatable element has a `data-i18n="key.path"` attribute; a single dictionary in `js/i18n.js` holds both languages; one `setLanguage()` function swaps the dictionary, the `lang`/`dir` attributes, and re-renders dynamic UI.
- Use CSS logical properties (`margin-inline-start`, `padding-inline-end`, `text-align: start`) so most layout flips for free without per-direction overrides.

---

## Cancel-with-confirmation (My Bookings)

- First tap on "Cancel" → button transforms to "Confirm cancel" (warning style) and a "Keep it" button appears next to it.
- Second tap on the same button → actually deletes.
- Tap "Keep it" → reverts.
- If the user walks away → auto-revert after 5 seconds.

---

## Prototype data (place in `js/data.js`)

Currency: **SAR**, easy to change in one place.

Services:
| EN | AR | Duration | Price |
|---|---|---|---|
| Classic Haircut | قصّة كلاسيكية | 30 min | 60 SAR |
| Beard Trim | تهذيب اللحية | 20 min | 35 SAR |
| Hot Towel Shave | حلاقة بالمنشفة الساخنة | 40 min | 75 SAR |
| Hair & Beard | شعر ولحية | 50 min | 90 SAR |
| Kids Cut | قصّ الأطفال | 25 min | 45 SAR |

Barbers:
- Ahmed Al-Rashid / أحمد الراشد — "Master Barber — 12 years"
- Khalid Mansour / خالد منصور — "Classic & Fades"
- Yousef Ibrahim / يوسف إبراهيم — "Beard & Shave"
- Omar Saleh / عمر صالح — "Modern Styles"

Brand name: pick anything. The prior version used "Maqaṣṣ / مَقَصّ" (Arabic for "scissors"). Replace as you like.

Tagline / hero copy: invent fresh copy that fits your chosen aesthetic.

---

## Persistence + Firebase swap-in

- Save bookings to `localStorage` under the key `bookings`.
- The save function MUST be a single dedicated function (e.g. `async function submitBooking(booking) { ... return id; }`) with a clearly-marked comment block saying "FIREBASE INTEGRATION POINT — replace this body with `addDoc(collection(db, 'bookings'), booking)`".
- Booking shape:
  ```js
  {
    id: "BK-MP8R1UUU",
    serviceIds: ["classic", "shave"],   // array, supports multi-select
    barberId: "yousef",
    date: "2026-05-16",                  // ISO yyyy-mm-dd
    time: "11:00",
    name: "Faisal Al-Sayed",
    phone: "0551234567",
    notes: "",
    createdAt: "2026-05-16T19:38:54.198Z"
  }
  ```
- `mine.html` reads from `localStorage` and tolerates both new (`serviceIds` array) and old (`serviceId` string) shapes.

---

## Mobile

- Layouts must work down to 375px wide.
- All interactive elements ≥ 44 × 44 px tap target.
- Pair every `:hover` state with an `:active` state for tap feedback.
- The primary nav becomes a fixed bottom tab bar on small screens (thumb zone), so it's reachable one-handed.
- Booking flow stacks: chapters/progress above the active step content.

---

## Accessibility

- `aria-pressed` on every selectable card / pill / row.
- `aria-current="step"` on the active step in the progress indicator.
- Keyboard navigable: every interactive element reachable via Tab, activates with Enter/Space.
- Visible `:focus-visible` ring on focusable elements (don't remove the outline blindly).
- Form fields have explicit `<label>` text and `autocomplete` attributes (`name`, `tel`).

---

## Out of scope (explicitly skip)

- Real auth or phone OTP
- Payments
- Admin / barber-side dashboard
- Real barber photos (placeholder initials in circles are fine)
- Sending real confirmation SMS / email
- Backend (you'll wire Firebase later at the marked swap-in point)

---

## Design freedom

Anything not specified above — typography, colors, layout, motion, illustration, photography, copy tone, brand name — is yours to invent. Don't reuse the previous prototype's "editorial-minimal black-and-white" direction unless you want to. Make something that feels designed, not generic.

Good directions to consider: maximalist with bold color blocks; retro-futurist with a heavy serif and warm accents; brutalist with raw type and asymmetric grids; soft / pastel; industrial / utilitarian. Pick one and commit fully.
