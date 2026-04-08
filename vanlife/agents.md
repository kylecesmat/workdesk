# VanLife Command Center — Agent Context

## Project Overview

Building a personal van life command center PWA for a weekend warrior family (Kyle, wife, 1yo) in the Western US. The app combines trip discovery/planning, trip journaling, and van maintenance tracking into a single media-rich, map-centric experience inspired by Strava and AllTrails.

## User Profile

- **Who:** Kyle + wife + 1-year-old baby
- **Van:** Built-out camper van with mild suspension (not hardcore off-road, but gravel/forest roads are fine)
- **Style:** Weekend warrior — 2-5 day trips, home base between adventures
- **Region:** Western US — Colorado, Utah, California, PNW, Arizona, Nevada, Montana, Wyoming, Idaho, New Mexico
- **Personality:** Self-described "not great at tracking things" — needs low-friction, automated capture. Loves the UX of Strava and AllTrails
- **Key need:** "Where should we go this weekend?" — discovery and planning is the core value
- **Social preference:** Personal/family tool only — no social network, no public profiles, no community feed

## Product Pillars

1. **Discover & Plan** (core, day-one value) — AllTrails-style map, smart filters for family-friendly spots, weekend planner, seasonal inspiration
2. **Capture & Remember** (secondary) — Low-friction trip journaling with auto-geotagged photos, trip cards, year-in-review
3. **Van Health** (tertiary, woven in) — Maintenance log tied to trip history, mileage-based reminders, pre-trip checklist

## Technical Stack (Planned)

- **Platform:** PWA (web app, installable, offline-capable)
- **Framework:** Next.js (or similar modern JS framework)
- **Maps:** Mapbox GL JS
- **Weather:** Open-Meteo API (free, no key) + NWS API (alerts)
- **Campsite data:** Recreation.gov RIDB API (free, key required, 50 req/min)
- **Public lands:** USFS/BLM open data
- **Photos:** Client-side EXIF extraction for auto-geotagging
- **Offline:** Service workers for downloaded trip plans and maps

## UX Principles

- Map is the hero — everything is spatial
- Cards, not tables — photo-forward, never a spreadsheet
- Filters that matter for a van family — cell service, family-friendly, drive time, road surface, water, shade, season
- Low-friction capture — if it takes >30 seconds, it won't get logged
- The "Tuesday night test" — would you open this app just to browse and dream?
- Mobile-first responsive — phone on the road, laptop for planning at home

## Key Design Inspirations

| Feature | Inspired By | What We Borrow |
|---------|-------------|----------------|
| Explore map | AllTrails trail map | Pin-based browsing, filter chips, photo previews |
| Trip cards | Strava activity feed | Beautiful scrollable cards with map + stats |
| Spot detail | AllTrails trail detail | Hero photo, conditions, amenities, reviews |
| Trip planner | Roadtrippers | Multi-stop itinerary with route visualization |
| Van profile | Vibravan | Vehicle specs, maintenance log, service alerts |
| Dashboard | Strava home | Glanceable status: next trip, van health, inspiration |

## Competitive Landscape Summary

| App | Strength | Gap |
|-----|----------|-----|
| iOverlander | Best dispersed camping database | Clunky UX, no trip planning or journaling |
| The Dyrt | Largest campground directory | Not van-specific, no maintenance |
| Sēkr | Van life community + social | Social-focused, not a personal tool |
| Gaia GPS / OnX | Best backcountry navigation | Pure nav tool, no lifestyle features |
| Roadtrippers | Good route planning | Tourist-oriented, not van/camping specific |
| Vibravan | Closest all-in-one (routes + maintenance + expenses) | European-focused, utilitarian UX |
| TripMemo / Journi | Beautiful trip journals | No van awareness, no planning |

**Our position:** The Strava of van life — nobody has combined beautiful UX + van-specific intelligence + personal family tool.

## Data Sources

- **Recreation.gov RIDB API** — https://ridb.recreation.gov/docs — Federal campgrounds and facilities
- **Open-Meteo** — https://open-meteo.com/ — Free hyperlocal weather
- **NWS API** — https://api.weather.gov — Free weather alerts, no key needed
- **BLM/USFS** — Public land boundaries and dispersed camping areas
- **Mapbox** — Map tiles, geocoding, directions, offline support
- **FCC Broadband Map** — Cell coverage data for family-friendly filtering
- **GPX format** — Import/export routes from Gaia GPS, OnX, AllTrails

## What We're NOT Building

- Not a social network
- Not a booking engine (link out to recreation.gov)
- Not turn-by-turn navigation (hand off to Google/Apple Maps)
- Not a full expense tracker
- Not a community review database

## Open Questions

1. What's the van's name?
2. Where is home base? (for drive time calculations and "this weekend" suggestions)
3. Any existing saved spots to import? (iOverlander bookmarks, Google Maps lists, GPX files)
4. Shared account or separate logins for Kyle and wife?
