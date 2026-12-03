# IGS Navigator 2026
Explore. Navigate. Connect.

Developed by Prahallad Barman and Jimi Basumatary, M.Tech

## Run
Static app: `index.html` + `public/data/`. Serve over HTTPS (GPS needs it) or locally:
`python3 -m http.server` then open http://localhost:8000

## What works (code-checked only; not yet tested in a browser or on a real device)
- OpenFreeMap/OpenStreetMap vector map (MapLibre GL JS), mobile layout
- Venue + 6 accommodations with icons (coordinates supplied by project owner)
- From/To routing between venue, GPS and any accommodation via OSRM, with alternatives and step list
- Dashed connector from each pin to the snapped road
- All-accommodation routes (6 colours), sort by distance/time, show/hide, direction toggle
- Animated car along route geometry (single and all)
- GPS start/stop/follow (user-initiated, nothing stored or sent)
- Google Maps handoff links

## v2 additions (code-checked only: JS syntax verified, not yet tested in a browser)
- Venue card pinned at top of every list: University of Madras, Chepauk Campus (IGS CENTENARY CONFERENCE - 2026 Venue); venue label always visible on the map
- Other map labels appear by zoom level and free screen space (nearest first, no overlap)
- Collapsible side panel: arrow on the panel edge (desktop) / bottom-sheet handle (mobile), with tooltip
- Colour-coded cards, distance bars, stats tiles, search + type filter chips, Fit all / Go to venue / floating Venue button

## Notes
- Venue hall/gate not confirmed by organizers.
- Chepauk Hostel supplied distance (1.298 km) is below its straight-line distance (1.34 km): recheck.
- OSRM demo server: driving only, no live traffic, not for production load.
- contacts.json: organizer names and email only; phone numbers blank until verified.

## Not built yet
Nearby places, transport hubs, tourism, campus mode, shuttle, GIS tools, PWA/offline, Tamil/Hindi, tests, QR code, Python pipeline.
