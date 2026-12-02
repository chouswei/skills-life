---
name: travel-routing
description: >-
  Use first when a travel ask arrives and the format is unclear — routes to
  trip itinerary, destination brief, visa and entry requirements, travel
  budget, packing list, pre-trip checklist, rail booking, or car rental and
  road trip.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Travel skill routing

Use when a travel ask arrives and the ask is unclear. Prefer one primary skill; hand off to the others only when the primary skill says so.

## Route

| Ask | Skill |
|-----|--------|
| End-to-end trip plan, multi-day itinerary, research-to-day-by-day outline, before booking | [trip-itinerary-planning](../trip-itinerary-planning/SKILL.md) |
| Destination briefing: safety advisories, weather seasonality, tipping, local transit, cultural notes, with cited sources | [destination-brief](../destination-brief/SKILL.md) |
| Visa, eTA, transit visa, passport validity, health or entry documents | [visa-entry-requirements](../visa-entry-requirements/SKILL.md) |
| Trip cost estimate or budget breakdown: flights, stay, food, local transit, activities, contingency buffer | [travel-budget](../travel-budget/SKILL.md) |
| Packing list by trip type, climate, duration, or activities | [packing-list](../packing-list/SKILL.md) |
| Pre-departure checklist: documents, apps, payments, health, insurance pointers | [pre-trip-checklist](../pre-trip-checklist/SKILL.md) |
| Find, compare, or book trains or rail passes | [rail-booking](../rail-booking/SKILL.md) |
| Hire a car, plan a road trip, compare self-drive logistics | [car-rental-road-trip](../car-rental-road-trip/SKILL.md) |

## Defaults

- Language: follow the user's language.
- Never invent facts, figures, prices or sources — mark unknowns.
- Hub order: trip-itinerary-planning is the hub for an end-to-end plan; it fans out to destination-brief, visa-entry-requirements, travel-budget, packing-list and pre-trip-checklist. rail-booking and car-rental-road-trip are transport options beside it.
- Visa and entry questions go to official sources, never from memory.
