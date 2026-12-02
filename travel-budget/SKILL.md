---
name: travel-budget
description: >-
  Use when the user wants a trip cost estimate or budget breakdown covering
  flights, stay, food, local transit, activities, and a contingency buffer.
---
# Travel budget and cost estimate

Build a bottom-up trip budget from researched category costs — not a single “week in X costs Y” headline. Cite where each figure came from. Hand off live fares to booking skills.

## Entry points

- "How much will two weeks in Portugal cost?"
- "Build a budget before we book anything"
- "Are we overspending on hotels vs food?"

## Before you start

Resolve:

1. **Destination(s)** and **dates** (or season / shoulder vs peak).
2. **Travellers** and whether costs are shared (one room) or per person.
3. **Style** — budget / mid-range / comfort / luxury (state the assumption).
4. **Currency** for the summary (and note local currency for on-ground spend).
5. **Already booked** items (lock those as actuals).

## Category model

Estimate these rows (add/remove as needed):

| Category | Typical scaling |
| --- | --- |
| Long-haul / intercity transport (flights, trains, coaches, ferries) | Per person (or shared vehicle) |
| Accommodation | Per night × nights (+ taxes/resort fees) |
| Food & drink | Per person × days |
| Local transport | Per person × days (or car hire + fuel + parking) |
| Activities & entry fees | Mix of per person and fixed |
| Visas / eTA / documents | Per person |
| Insurance | Per person or policy |
| Connectivity (SIM/eSIM/roaming) | Per person |
| Shopping / misc | Discretionary |
| **Contingency buffer** | % of subtotal |

## Steps

### 1. Price the trip floor first

1. **Transport** — pull live or recent fare ranges via `flight-booking` search patterns, [rail-booking](../rail-booking/SKILL.md), or web search. Show a range (low / typical / flexible dates), not a fake exact.
2. **Accommodation** — nightly range × nights using `site-playbooks-accommodation` research or public rate samples; include tourist tax / resort fees when visible.
3. Do not invent sold-out “average hotel” numbers — say when the sample is thin.

### 2. Build daily on-ground costs

- Food: three bands (cheap eats / mix / restaurants) × days × travellers; adjust with recent cost-of-living or official tourism guidance when available.
- Local transit: day-pass vs pay-as-you-go vs taxis/rideshare; for road trips use [car-rental-road-trip](../car-rental-road-trip/SKILL.md) cost stack (hire + fuel + tolls + parking).
- Activities: list must-pay anchors (tickets, tours) separately from optional spend.

### 3. Add one-off and buffer

- Visas, insurance, gear, airport transfers, baggage fees.
- **Buffer**: default **10–15%** of subtotal; use **15–20%** for first-time international, multi-city, remote, or adventure trips. State which rate you used and why.

### 4. Present the estimate

Always show:

1. **Assumptions** (style, dates, party size, currency).
2. **Table**: category → low / likely / high (or estimated vs already booked).
3. **Totals**: trip total, **per person**, **per person per day** (on-ground and all-in).
4. **Sources** — URLs or “airline site / hotel search on DATE”.
5. **Sensitivities** — what moves the number most (peak flights, neighbourhood choice, car vs transit).

Offer one **cost-cut** and one **upgrade** lever (e.g. shoulder dates; fewer paid tours).

### 5. Optional tracking sheet

If useful, write a simple estimated vs actual CSV/markdown in the trip folder the user names with columns: Category, Estimated, Actual, Difference — for the user to fill during the trip.

## Pitfalls

- Quoting a blog’s single “daily budget” without category maths.
- Forgetting taxes, booking fees, baggage, and card/FX margins (~1–3%).
- Treating flight screenshots as locked prices — fares move; label as quote-time.
- Sharing accommodation cost as per-person when the user needs a household total (or the reverse).
- Skipping the buffer.
- Mixing currencies without labelling conversions and the rate date.

## Related

- Planning the days → [trip-itinerary-planning](../trip-itinerary-planning/SKILL.md)
- Booking components → `flight-booking`, `site-playbooks-accommodation`, [rail-booking](../rail-booking/SKILL.md), [car-rental-road-trip](../car-rental-road-trip/SKILL.md)
