---
name: trip-itinerary-planning
description: >-
  Use when the user wants an end-to-end trip plan, multi-day itinerary, or
  research-to-day-by-day outline for a destination or multi-city journey —
  before booking transport or lodging.
---
# Trip itinerary planning

Build a reusable, geography-aware multi-day plan: research → outline → day-by-day. Hand off booking to specialised skills; do not invent prices or immigration rules.

## Entry points

- "Plan a week in Tokyo" / "Build me a 10-day Italy itinerary"
- "I have flights and hotels — fill the days"
- "Compare two route options for this trip" (multi-city / open-jaw)

## Before you start

Resolve only what changes the plan shape:

1. **Dates and duration** — start/end dates or flexible window; mark arrival and departure as half-days when times are known.
2. **Travellers** — count, ages (kids/seniors), mobility or pace constraints.
3. **Bases** — one city vs multi-city; how many nights per base.
4. **Style and priorities** — must-dos, nice-to-haves, deal-breakers (museums, food, outdoors, nightlife, rest days).
5. **Budget band** — rough daily on-ground spend or total ceiling (detail belongs in [travel-budget](../travel-budget/SKILL.md)).
6. **Hard anchors** — already-booked flights, hotels, events, meetings.

Infer harmless defaults (leisure pace, mid-range) and state them. Ask only when the answer changes which days or cities qualify.

## Steps

### 1. Lock the skeleton

- Confirm destinations, nights per base, and usable days (exclude travel days that are not full sightseeing days).
- List fixed anchors first: flights, long-haul trains, timed tickets, reservations.
- If intercity transport is undecided, note options (flight / rail / car) and hand off later to `flight-booking`, [rail-booking](../rail-booking/SKILL.md), or [car-rental-road-trip](../car-rental-road-trip/SKILL.md).

### 2. Research into a master list

- Pull attractions, neighbourhoods, day trips, and meal areas from official tourism boards, recent reputable guides, and maps — not a single top-10 list.
- Tag each item: neighbourhood/district, typical duration, advance booking needed (yes/no), indoor/outdoor, energy level.
- Separate **must / want / skip** with the user before assigning days.

### 3. Cluster by geography

- Plot or group items by neighbourhood. Geography decides co-scheduling — not enthusiasm.
- Aim for one district (or adjacent pair) per half-day to avoid cross-city zigzags.
- Flag day-trip candidates that need an early start or a reserved seat.

### 4. Build day-by-day (60/40 rule)

For each full day:

- **Theme** — e.g. historic centre, museums + park, coastal day trip.
- **1–2 anchors** — timed or ticketed experiences only.
- **1–2 supporting stops** — nearby, lower commitment.
- **Flex block** — deliberately empty for rest, weather, or discovery.
- **Meal slot** — at most one booked or bookmarked meal per day unless the user wants more.
- **Weather backup** — one indoor alternative for outdoor-heavy days.

Cap major stops at **2–3 per day**. Plan roughly **60%** of waking time; leave **40%** open. Distribute highlights across the trip — do not front-load every must-do on day one.

### 5. Present the plan

Deliver in this order:

1. Trip summary (bases, nights, pace, open questions).
2. Outline by day (theme + anchors only).
3. Full day-by-day with transit notes between stops, opening-hour caveats when known, and booking deadlines.
4. Booking hand-offs checklist (what to book next and which skill).

Stop for approval before treating the itinerary as final. Offer a tighter vs looser pace variant when the user seems unsure.

### 6. Hand off booking

When the user is ready to book:

- Flights → follow `flight-booking` (and `site-playbooks-google-flights` / `site-playbooks-flights` as needed).
- Stay → `site-playbooks-accommodation`.
- Trains → [rail-booking](../rail-booking/SKILL.md).
- Car / road trip → [car-rental-road-trip](../car-rental-road-trip/SKILL.md).
- Restaurants → `restaurant-booking` / `restaurant-recommendations`.
- Local rides → `rideshare`.
- Docs / health / packing → [visa-entry-requirements](../visa-entry-requirements/SKILL.md), [pre-trip-checklist](../pre-trip-checklist/SKILL.md), [packing-list](../packing-list/SKILL.md).
- Costing → [travel-budget](../travel-budget/SKILL.md).
- Context → [destination-brief](../destination-brief/SKILL.md).

## Pitfalls

- Over-scheduling: five “quick” sights usually means seeing entrances only.
- Ignoring half-days on arrival/departure.
- Assigning days before clustering on a map.
- Treating blog “perfect days” as opening hours or ticket availability — verify timed entries.
- Inventing transit times; look up realistic walk/metro/drive estimates.
- Mixing planning with checkout in one turn — get the outline approved first.
