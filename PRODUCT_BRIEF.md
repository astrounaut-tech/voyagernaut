# Voyager — Trip Companion Platform

**Temporary tagline:** *Split expenses. Enjoy the trip.*

*(Voyager is a provisional working name and must pass trademark, domain, and app-store checks before public launch.)*

*Astrounaut's group-travel super-app: **the app you literally can't leave home without**. Splits money, guards documents, tracks safety, holds memories, earns stripes.*

---

## TL;DR — What we're actually building (phased)

**Long-term (v5):** A trip platform where users post trips and other travelers — especially solo travelers — can request to join. Once a group forms, the app runs everything the trip needs: expenses, photos, location, docs, safety, gamification.
*Think: JoinMyTrip + Splitwise + Google Photos + Life360, bundled as "trip mode."*

**Short-term (v1, ships in 4–6 weeks):** Just the expense-splitting utility with WhatsApp-based invites. Nothing else.

### v1 spec (first cut)
1. Create a trip (name, dates, destination, base currency)
2. Share WhatsApp invite link with the group
3. Log expenses (amount, payer, split-across, category)
4. Unequal splits (percent / shares / itemized)
5. Live "who owes whom" with debt-simplification
6. Multi-currency + live FX for international trips
7. Settle-up via UPI deep-link (PhonePe / GPay / Paytm)

**Explicitly deferred to later versions:** trip discovery, stranger matching, photo drive, document vault, location ping, SOS, itinerary, gamification, KYC. All in this brief, but not in v1.

### Phased roadmap
| Version | Timeline | What ships | Layer |
|---|---|---|---|
| **v1** | 6 weeks | Expenses + WhatsApp invite | Utility |
| **v2** | 3 months | Photos + itinerary + basic location ping | Trip mode |
| **v3** | 6 months | Discovery feed — browse trips others posted, request to join | Social layer begins |
| **v4** | 9 months | KYC + reviews + verified profiles | Trust layer |
| **v5** | 12 months | Booking fees, insurance/eSIM revenue share | Monetization at scale |

### Why utility → platform order
The v5 vision requires **trust** — people won't join strangers on a multi-day trip via an unknown startup. Trust is earned via track record. v1 builds that track record by solving an unglamorous universal problem (splitting trip money) with no strong Indian incumbent. Every v1 user is trip metadata that seeds the v3 discovery feed.

### Target users
- **v1:** Indian group travelers — college trips, friend groups going Bali/Vietnam/Thailand, wedding parties, family trips. UPI + WhatsApp native.
- **v5:** expands to solo travelers globally, wedge on solo female travelers in urban India.

### Tech stack (recommended, unconfirmed)
- Frontend: **React Native + Expo** (one codebase iOS + Android)
- Backend: **Supabase** (Postgres + auth + realtime + storage in one — fastest to MVP)
- Auth: **phone + OTP** (WhatsApp culture in India = phone-first)

---

## The Pitch (one line)
The one app your travel group installs before a trip and keeps using after — because it holds the **money**, the **documents**, the **map**, the **memories**, and the **badges**. Miss it, and something goes wrong.

## Why now
- Splitwise = money only. Feels transactional.
- Google Photos shared albums = memories only. No context.
- Life360 / Find My = safety only. Feels surveillance-y.
- TripIt / Wanderlog = itinerary only. Dead once you land.
- **Nobody has bundled these into a "trip mode" that feels essential AND fun.** Necessity is the wedge, gamification is the retention.

---

## Positioning framework — the "Necessity Tiers"

We build features across 5 tiers. Higher tier = more essential = harder to churn.

| Tier | If missing, user loses… | Example features |
|---|---|---|
| **1 — Existential** | safety, documents, health | Document vault, embassy locator, SOS, medical card |
| **2 — Financial** | real money | Expense split + reconciliation, currency, budget alarms |
| **3 — Logistical** | time, connections, sanity | Flight tracker, timezone, meeting points, roll call |
| **4 — Memorial** | photos, moments, stories | Trip drive, journal, AI recap |
| **5 — Emotional** | fun, bragging rights | Passport stamps, badges, streaks, leaderboards |

**Strategy**: lead marketing with Tier 1 & 2 ("don't lose your documents / don't lose $500 splitting bills"). Retain with Tier 4 & 5 (memories + gamification).

---

## Tier 1 — Existential (why they cannot uninstall)

### Digital Document Vault 🔑 *KILLER FEATURE*
- Encrypted offline vault for passport, visa, insurance, driver's license, vaccination card, hotel bookings, boarding passes
- **Face-ID + backup PIN** to unlock
- If phone lost: **login from any friend's phone → recover all docs**
- Auto-fills airline check-in forms

### Emergency Toolkit
- **Local emergency number auto-detect** (911 / 112 / 999 / 100 — varies by country)
- **Nearest embassy locator** with quick-dial for your nationality
- **Medical info card** — allergies, blood type, meds, emergency contact — accessible from lock screen for first responders (Apple Medical ID style, but travel-tuned)
- **Insurance claim assistant** — photo of receipt/incident, auto-fills claim form
- **Travel advisory feed** — US State Dept / UK FCDO / MEA India — country-specific alerts

### Peer-Network "Find My"
- Log in from a friend's phone → see your device's last location, trigger loud ring
- Works cross-platform (no Apple ecosystem lock-in)
- **Your group IS the network**

### SOS Button
- Hold volume-down 3 seconds → alert + live location + auto-call to buddy + share to entire trip group
- Silent mode: sends without audible feedback (for coercive situations)
- Auto-triggers if buddy goes silent for X hours

### Battery-Friendly Location Ping
- Auto-broadcasts to trip group every 30–60 min (not continuous)
- Manual **"share live for next 15 min"** button when needed
- Buddy-only continuous mode when someone flags concern

---

## Tier 2 — Financial (why they trust it with money)

### Expense Splitting Engine
- Log payment → split across selected members
- **Unequal splits** (percent, shares, itemized)
- **Item-level receipt splitting** — snap receipt → OCR line items → assign each to who ordered
- **Debt-simplification algorithm** — minimum number of settle-up transactions (graph reduction)
- Multi-currency with **live FX at time-of-transaction** (not settlement time)
- Settle in-app via UPI / Venmo / Stripe deep-link

### Money Guardrails
- **Daily/trip budget** with progress bar
- **Budget alarms** — "you're 80% through daily budget"
- **Card fraud watch** — flag suspicious charges during trip
- **Auto-tip calculator** by country (tipping norms vary massively)
- **ATM finder + fee comparison** (fee gouging on trips is real)
- **True-cost currency display** — always shows in home currency, no mental math

### Wallet Integration
- Connect card → auto-detect trip transactions → prompt "split this?"
- Category tagging (food / transport / lodging / activity)
- **Auto-export for corporate reimbursement** (opens the business-trip market)

---

## Tier 3 — Logistical (why the group stays together)

### Itinerary Hub
- Flight, hotel, activity bookings — pulled from email or added manually
- **Smart nudges** — "flight in 3h, order Uber?"
- **Flight delay tracker + group notification** — everyone knows when the delayed flight lands
- **Timezone-auto-adjust** — meetings, alarms, notifications shift when you land

### Group Coordination
- **"I'm here" beacon** — tap once, drop location for group
- **Meeting-point pin** — group navigates to same spot
- **Roll call** — one-tap "everyone here?" before leaving venue
- **Voice-note channel** — walkie-talkie for the group (works over data)
- **Late-for-meetup timer** — auto-notify if someone's not arriving
- **Group polls** — "where to eat?", "activity vote?"
- **Buddy pairing** — assigned buddy gets nudged if you go silent

### Connectivity & Nav
- **Offline maps auto-downloaded** for destination
- **Offline translation** for key phrases + emergency phrases
- **eSIM assistant** — one-tap purchase for destination country (revenue share w/ Airalo/Holafly)
- **Airport-map + gate directions**

---

## Tier 4 — Memorial (why they come back after the trip)

### Shared Trip Drive
- Group photo/video vault — no more "send me your pics"
- Auto-organized by day, location, person
- **Face-clustering** — see all photos of you across everyone's phones
- **End-of-trip Memory Reel** — auto-curated slideshow

### Trip Journal
- Timeline auto-populated from check-ins, photos, expenses
- Manual voice/text entries
- **AI travelogue** — end-of-trip auto-written paragraph you can share

### Trip Archive
- Every past trip preserved, browsable, searchable
- **"On this day X years ago"** notifications
- **Data export** — CSV / PDF / ZIP — no lock-in

---

## Tier 5 — Emotional (why they brag & invite)

### Trip Passport 🌟
- Stamps for every city, country, landmark visited
- Visual, collectible, shareable

### Levels: Rookie → Wanderer → Explorer → Nomad → **Astronaut**
*(Hitting "Astronaut" is aspirational — direct tie-in to Astrounaut brand)*

### Badges
- "5,000 km Club", "Sunrise Hiker", "Local Foodie", "First Solo Trip", "Border Crosser", "Night Owl", "Early Riser", "Photo Master", "Big Spender", "Careful Planner"

### XP / Trip Score
- Earned by planning, checking in, uploading photos, paying on time, replying to polls

### Squad Leaderboards (per trip, opt-in)
- Most steps, most photos, top payer, best planner — playful not shaming

### Streaks
- Consecutive trips per year, consecutive days abroad, buddy trips

---

## Growth / Virality mechanics

- **Invite-to-view** — to see the shared trip, everyone must install (viral by design)
- **Auto-generated Trip Recap Card** at end (stats + best photo) → natural Instagram/WhatsApp share
- **Family-back-home read-only mode** — expands install base beyond travelers
- **Referral rewards** — invite friends → unlock premium
- **Non-trip mode** — roommates/potluck groups can also split expenses (widens onboarding funnel)
- **Verified Voyager profile** — "Voyager since 2026, 47 trips" — a travel reputation you can flash to Airbnb hosts, hostels, local guides
- **Trip-graph** — over time, a social graph of who you've traveled with = network moat

---

## AI Differentiators

- **Trip Planner**: "5 days Kyoto, ¥100k, food + hiking" → drafted itinerary
- **Smart expense categorization** from receipt photo
- **Symptom translator** — describe medical issue in local language for pharmacist
- **Personal concierge** — "I need a vegetarian dinner near hotel in 20 min" → 3 options ranked
- **End-of-trip AI travelogue** — writes a shareable narrative from your data

---

## Health & Wellness (Tier 1.5 — often overlooked)

- **Vaccination requirements** for destination (yellow fever, MMR, etc.)
- **Jetlag manager** — sleep/light schedule to minimize jetlag
- **Water safety indicator** — is tap water drinkable here?
- **Altitude sickness warnings** for high-elevation trips
- **Pharmacy translator** — symptom → local language + generic drug name
- **Sunscreen / hydration reminders** based on local weather

---

## Monetization

| Tier | Price | Includes |
|---|---|---|
| **Free** | ₹0 | Expense split, trip drive (5GB), location ping, basic passport |
| **Voyager+** | ₹149/mo or ₹999/yr | Unlimited storage, AI planner, offline maps download, receipt OCR, wallet integration |
| **Voyager Business** | ₹499/user/mo | Corporate reimbursement export, admin dashboard, expense policy enforcement |
| **Revenue share** | — | eSIM sales, insurance referrals, hotel/activity booking commissions |

---

## Open Questions (need your input before scaffolding)

1. **Name**: `Beacon` (my rec), `Passport`, `Waypoint`, or coin a new one? See naming section below.
2. **Platform**: iOS-first, Android-first, or **React Native + Expo** for both (my rec — one codebase, native feel)?
3. **Backend**: **Supabase** (fastest to MVP — auth + Postgres + realtime + storage + edge functions) or self-hosted (Node/Fastify + Postgres + S3)?
4. **MVP scope**: I recommend v1 = **just Tier 1 & 2** (document vault + expense split + SOS + location ping). Ship in ~2 months. Add Tier 3/4/5 in v2/v3.
5. **First trip = dogfood**: any trip planned in the next 3 months where you and 4-8 friends could be the beta cohort?

---

## Suggested Build Order (MVP)

1. Auth + trip creation (week 1-2)
2. Document vault (encrypted local + cloud backup) (week 2-4)
3. Expense split engine + debt simplification (week 3-5)
4. Location ping + SOS button (week 5-6)
5. Trip drive (photo upload + shared album) (week 6-8)
6. Passport / gamification MVP (week 7-8)
7. Beta with your first dogfood trip
8. v2: itinerary, group coordination, AI planner

---

## Naming — top 10 candidates

| Name | Angle | Availability risk |
|---|---|---|
| **Beacon** ⭐ | Safety + location + light + on-brand w/ space | Low-medium |
| **Passport** ⭐ | Non-negotiable travel item — naming does marketing | Medium-high |
| **Waypoint** | Navigation, functional, memorable | Low |
| **Rally** | Verb — "Rally your crew", group energy | Medium |
| **Homeport** | Where the crew regroups, evocative | Low |
| **Escapod** | Coined (escape + pod), distinctive, ownable | Very low |
| **Kindred** | Trip crew = kindred spirits, emotional angle | Medium |
| **Trove** | Trip = collection of memories | Low |
| **Compass** | Direction, timeless, may be overused | High |
| **Nova** | On-brand, short, energetic (weak meaning) | Medium |

**My pick: `Beacon`.** Reasons:
- **Safety-first framing** aligns with the Tier 1 strategy
- Each person is a beacon on the map (visual metaphor is instant)
- Beacon = memory light in the dark (poetic)
- On-brand with space theme without being cliché
- Short, memorable, sayable

**Second: `Passport`** if the trademark clears — it makes the necessity claim in the name.

**Third: `Escapod`** if you want something totally ownable and defensible from day 1.
