# Chromebook Usage Dashboard

A client-side web dashboard for visualizing Chromebook usage data from Google Admin Console CSV exports (via GAM).

## Features

- **Upload CSV** — drag in your GAM export
- **OU Filter** — filter by organizational unit (when using combined multi-OU exports)
- **Usage Calendar** — color-coded daily usage: green (<2h), yellow (2–6h), red (6h+)
- **Click any date** for per-device session breakdown with user details
- **Total Hours chart** — line chart of all-device usage, last 3 months
- **Device Stats table** — per-device total hours, last 3 months
- **Student vs staff coloring** — easy visual distinction

## GAM Export Command

```
gam print cros limittoou "OU_PATH" fields deviceId,serialNumber,recentusers,activeTimeRanges
```

## How to use

1. Run the GAM command above with your OU path
2. Open `dashboard.html` in a browser
3. Upload the CSV
4. Explore the calendar and charts

## Tech

- FullCalendar (calendar)
- Chart.js (charts)
- Bootstrap 5 (styling)
- No server, no database, no tracking — everything runs in your browser

## Embedding in SharePoint

Upload to a SharePoint document library, then embed via a modern page with the Embed web part.

## License

MIT
