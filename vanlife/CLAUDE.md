# CLAUDE.md — Project Memory

## Project: VanLife Command Center

A personal PWA for van life trip planning, journaling, and van maintenance. Built for Kyle's family (wife + 1yo) as weekend warriors in the Western US.

## Key Decisions Made

- **Platform:** PWA (web app first, not native mobile)
- **Scope:** Personal/family tool — no social features, no community
- **Core value:** Trip discovery and planning ("where should we go this weekend?")
- **UX north star:** AllTrails meets Strava — map-centric, media-rich, card-based
- **Geography:** Western US focus (CO, UT, CA, OR, WA, AZ, NV, MT, WY, ID, NM)
- **Van type:** Built-out camper van with mild suspension — gravel roads OK, not hardcore off-road
- **Family context:** 1-year-old means cell coverage, facilities, and safety are non-negotiable filters

## User Preferences

- Kyle is "not great at tracking things" — everything must be low-friction and automated where possible
- Loves Strava and AllTrails UX patterns
- Wants media-rich experience with good location-aware planning
- Personal tool, not interested in social/community features
- Values the "Tuesday night test" — the app should be fun to browse even when not on a trip

## Technical Notes

- All weather data from Open-Meteo (free, no key) and NWS API (free, no key)
- Campsite data from Recreation.gov RIDB API (free, needs API key, 50 req/min rate limit)
- Maps via Mapbox GL JS (free tier: 50K loads/month)
- Photo geotagging via client-side EXIF extraction
- Offline support via service workers
- GPX import for routes from other apps (Gaia GPS, OnX, AllTrails)

## Repository

- PRD lives at `vanlife/PRD.md`
- Agent context lives at `vanlife/agents.md`
- Development branch: `claude/van-life-app-research-jMZGY`
