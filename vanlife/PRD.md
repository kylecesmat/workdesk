# VanLife Command Center — Product Requirements Document

## Context

Kyle and his wife have a built-out camper van with mild suspension. They're weekend warriors based in the Western US — Colorado, Utah, California, PNW — with a 1-year-old. They want a personal command center app that helps them discover amazing spots, plan weekend itineraries, capture trip memories, and track van maintenance. Today they juggle multiple apps (iOverlander for spots, Google Maps for directions, spreadsheets or nothing for maintenance, phone camera rolls for memories) and nothing ties it together. The result: planning is friction-heavy, memories are scattered, and maintenance gets forgotten.

The goal is to build a lightweight, media-rich PWA that feels like AllTrails meets Strava — but purpose-built for a van family in the American West. Personal tool, not a social network. The kind of app you open on a Tuesday night to dream about Saturday.

---

## Who This Is For

**Primary user:** Weekend warrior van family (2 adults + 1yo) with a built-out camper van, exploring the Western US. Not hardcore overlanders, not full-timers — but serious about getting out, finding great spots, and building a library of family adventures.

**Key traits:**
- Self-described "not great at tracking things" — the app must be low-friction and do the work for you
- Loves Strava/AllTrails UX — media-rich, map-centric, beautiful, location-aware
- Needs family-friendly awareness — cell service, facilities, safety, drive times that work with a baby
- Values discovery and inspiration — "where should we go this weekend?" is the core question

---

## Product Pillars (in priority order)

### 1. Discover & Plan (Core — Day One Value)
**The problem:** "Where should we go this weekend?" currently requires cross-referencing iOverlander, Google, Reddit, and word of mouth. None of these know you have a baby, a van with mild suspension clearance, or that you've already been to that spot.

**The experience:**
- **Explore Map** — A gorgeous, AllTrails-style map of the Western US with pins for campsites, dispersed camping areas, and notable stops. Filter by: family-friendly, cell coverage, water access, shade, road surface, drive time from home base, amenities (bathrooms, showers), pet-friendly, elevation, season
- **Spot Cards** — Each spot gets a rich card: hero photo, weather forecast (3-day), cell coverage indicator, road conditions, distance from you, key amenities icons, "best season" tag, and your personal notes/rating if you've been
- **Weekend Planner** — Build a multi-day itinerary by dropping spots onto a timeline. See total drive time, weather across all days, and a route map. Save as a trip plan you can reference on the road
- **"Inspire Me"** — A curated feed of spots based on season, your location, your past trips, and conditions. Not social — algorithmically surfaced from data. "This weekend looks perfect for [spot] — clear skies, 65°F, 3hr drive"

### 2. Capture & Remember (Secondary)
**The problem:** Trip memories live in a camera roll, mixed in with grocery lists and screenshots. There's no narrative, no map, no connection to the places.

**The experience:**
- **Trip Timeline** — After a trip (or during), add photos and notes that pin to the map and the timeline. Auto-detect location from photo EXIF data. Minimal effort — drop photos, the app does the rest
- **Trip Cards** — Each completed trip becomes a beautiful card in your library: hero photo, route on map, dates, spots visited, total miles. Scrollable like a Strava activity feed but it's YOUR history
- **Trip Detail View** — Full photo timeline with map route, day-by-day breakdown, weather that day, and personal notes. Printable/shareable as a PDF or link for family
- **Year in Review** — Annual summary: miles driven, nights camped, states visited, favorite spots, photos. A family adventure report card

### 3. Van Health (Tertiary — But Woven In)
**The problem:** Maintenance tracking is a separate, boring chore that gets neglected until something breaks.

**The experience:**
- **Van Profile** — Your van's specs, photo, name (every van has a name), mileage tracker, and maintenance log
- **Smart Reminders** — Oil change, tire rotation, transmission fluid, air filters — set by mileage or date, with gentle nudges ("You've driven 2,400 miles since your last oil change — due in ~600 miles")
- **Maintenance Log** — Each entry: what was done, mileage, cost, location, date, optional photo of receipt. Tied to your trip history ("Oil changed in Moab at 47,200 mi")
- **Pre-Trip Checklist** — Configurable checklist that pops up when you start planning a trip: tire pressure, water tank, propane, fridge, first aid kit. Because with a baby, you don't want to forget the pack-n-play

---

## UX Design Principles

Borrowed from Strava and AllTrails, adapted for van life:

1. **Map is the hero** — The map is the primary interface, not a list. Everything is spatial. Spots, trips, routes — they live on the map first
2. **Cards, not tables** — Information is presented as beautiful, photo-forward cards (like Strava activities or AllTrails trail cards). Never a spreadsheet
3. **Filters that matter** — Not 50 generic filters. The filters are tuned for a van family: cell service, family-friendly, drive time, road surface, water, shade, season
4. **Low-friction capture** — If it takes more than 30 seconds to log something, it won't get logged. Auto-detect, smart defaults, photo-first
5. **Glanceable dashboard** — Home screen shows: next planned trip (or "Plan your weekend"), van health status, recent trip, and seasonal inspiration
6. **Offline-capable** — PWA with service workers. Downloaded trip plans and maps work without signal. Sync when back in range
7. **Mobile-first responsive** — Designed for phone use on the road, but great on tablet/laptop for planning at home

---

## Key Screens

| Screen | Purpose | Inspiration |
|--------|---------|-------------|
| **Home Dashboard** | "Your van life at a glance" — next trip, van health, inspiration | Strava home feed |
| **Explore Map** | Browse and filter spots on a map | AllTrails map view |
| **Spot Detail** | Everything about a spot — photos, weather, amenities, your notes | AllTrails trail detail |
| **Trip Planner** | Build a multi-day itinerary with stops and route | Roadtrippers planner |
| **Active Trip** | On-the-road view — today's plan, next stop, nearby amenities | Google Maps trip mode |
| **Trip Library** | All your past trips as scrollable cards | Strava activity feed |
| **Trip Detail** | Photo timeline + route map for a completed trip | Strava activity detail |
| **Van Profile** | Van specs, maintenance log, health status | Vibravan vehicle page |
| **Pre-Trip Checklist** | Configurable go/no-go checklist before departure | — |

---

## Data Sources & APIs

| Data | Source | Cost | Notes |
|------|--------|------|-------|
| **Federal campgrounds** | Recreation.gov RIDB API | Free (API key required, 50 req/min) | 4,400+ federal campsites, availability data |
| **Dispersed camping areas** | USFS/BLM open data + OpenStreetMap | Free | BLM and National Forest boundaries, motor vehicle use maps |
| **Map tiles** | Mapbox GL JS | Free tier (50K loads/mo), then usage-based | Beautiful maps, offline tile packs, geocoding, directions |
| **Weather forecasts** | Open-Meteo API | Free, no key needed | Hyperlocal hourly/daily forecasts, reliable |
| **Weather alerts** | NWS API (weather.gov) | Free, no key needed | Severe weather warnings, fire weather alerts |
| **Cell coverage** | OpenSignal data or FCC broadband map | Free (FCC) / varies | Critical for family-friendly filtering |
| **Elevation / terrain** | Mapbox Terrain or USGS | Free/included | For road surface and clearance awareness |
| **Photo EXIF data** | Client-side (browser APIs) | Free | Auto-extract GPS coords and timestamps from photos |
| **Geocoding / directions** | Mapbox Directions API | Free tier included | Route planning, drive time estimates |
| **GPX import** | Client-side parsing | Free | Import routes from Gaia GPS, OnX, AllTrails |

---

## What We're NOT Building (Scope Boundaries)

- **Not a social network** — No profiles, no followers, no public feed. This is a personal/family tool
- **Not a booking engine** — We'll link out to recreation.gov for reservations, not replicate it
- **Not a navigation app** — We'll show routes and directions but hand off to Google/Apple Maps for turn-by-turn
- **Not a full expense tracker** — Maintenance costs yes, daily expense logging no (Vibravan territory)
- **Not a community database** — We pull from existing data sources, we don't crowdsource spot reviews

---

## Initial Data Seeding Strategy

Since this is a personal tool (no community contributions), we need good data from day one:

1. **Recreation.gov RIDB** — Bulk import federal campgrounds for Western US states (CA, CO, UT, OR, WA, AZ, NV, MT, WY, ID, NM)
2. **Curated "starter spots"** — Manually seed 50-100 exceptional spots from personal knowledge and well-known resources (BLM dispersed areas, iconic USFS campgrounds, hidden gems)
3. **User-added spots** — Easy flow to add a custom spot with coordinates, photos, and notes (for those turnoffs you almost missed)
4. **GPX import** — Bring in saved routes and waypoints from existing GPS apps

---

## Success Metrics (How We Know It's Working)

- **Weekly active usage** — Do you open the app during the week to plan?
- **Trips planned vs. trips taken** — Are plans turning into real weekends?
- **Photos captured per trip** — Is the journaling feature getting used?
- **Maintenance compliance** — Are reminders leading to on-time service?
- **"Tuesday night test"** — Would you open this on a Tuesday night just to browse? That's the bar

---

## Open Questions for Further Discussion

1. **Van name?** Every great van app starts with naming your rig. What's yours called?
2. **Home base location?** Knowing your starting point lets us show drive times and "this weekend" suggestions
3. **Existing data to import?** Do you have saved spots in iOverlander, Google Maps lists, or GPX files we should bring in?
4. **Partner access?** Should your wife have her own login, or is this a shared single account?

---

## Technical Direction (High Level — Not Yet Spec'd)

- **PWA** built with a modern JS framework (Next.js or similar)
- **Mapbox GL JS** for the map experience
- **Lightweight backend** for data persistence (could start with local storage + a simple API)
- **Service workers** for offline capability
- **Photo handling** with client-side EXIF extraction
- **Responsive design** — mobile-first, works great on desktop for planning sessions

*Technical architecture will be detailed in a separate technical spec after PRD approval.*

---

## Sources & Research

### Competitive Landscape
- [ExploreVanX — Best Van Life Apps](https://explorevanx.com/van-life-apps/)
- [Bearfoot Theory — 15 Must-Have Van Life Apps](https://bearfoottheory.com/van-life-apps/)
- [Bearfoot Theory — iOverlander Review](https://bearfoottheory.com/ioverlander-app-review/)
- [Vibravan Features](https://www.vibravan.com/en/features)
- [Sēkr on App Store](https://apps.apple.com/us/app/s%C4%93kr-vanlife-roadtrip-camp/id1447689037)
- [Best Motorhome Apps 2026](https://openvan.camp/en/news/lifestyle/best-motorhome-caravan-apps-2026)
- [TripMemo — Best Travel Journal Apps](https://tripmemo.app/blog/best-travel-journal-apps-2025)

### Data Sources
- [Recreation.gov RIDB API Docs](https://ridb.recreation.gov/docs)
- [Recreation.gov — Use Our Data](https://www.recreation.gov/use-our-data)
- [BLM Camping on Public Lands](https://www.blm.gov/programs/recreation/camping)
- [Open-Meteo Free Weather API](https://open-meteo.com/)
- [NWS Weather API](https://adafruit-playground.com/u/CGrover/pages/weather-gov-a-truly-free-weather-api)

### UX Inspiration
- [Strava UX Breakdown — Healthy Social Media](https://uxdesign.cc/a-healthy-social-media-the-ux-of-strava-bb35c0d343f6)
- [Strava User Flows & Design Patterns](https://medium.com/@loranvandenbosch/reflection-user-flows-design-patterns-on-strava-6a5c21c46e78)
- [OnX Offroad — Overlanding GPS](https://www.onxmaps.com/offroad/app/features/overlanding-gps)
- [Gaia GPS for Overlanding](https://verdanttraveler.com/gaia-gps-for-overlanding/)

### Overlanding & Route Planning
- [OnX vs Gaia GPS Comparison](https://www.overlandtrailguides.com/post/whats-the-best-mapping-app-for-overlanders)
- [Overland Expo — Best Navigation Tools](https://www.overlandexpo.com/compass/best-overland-navigation-tools/)
- [Offline Navigation Apps 2026 Guide](https://vanliving101.com/2026/03/07/the-best-offline-navigation-apps-for-camping-rv-travel-and-off-grid-adventures-2026-guide/)
