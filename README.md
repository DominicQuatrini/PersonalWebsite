# Personal Website
A personal website created to practice web development fundamentals using HTML, CSS, JS, and SQL.

## Overview
**Frontend:** Personal home page and concerts page with a Leaflet map that renders venue markers, popups with specific concert details, a custom reset-view button, and fun fact stats box.

**Backend:** Cloudflare Pages Function `onRequest` querying D1 and returning data as JSON for Leaflet map.

**Database Schema (Cloudflare D1 SQLite database):**
- `venues`: Venue name and latitude/longitude coordinates.
- `concerts`: Table linking venue, concert date, tour name, and ticket price.
- `artists`: Artist names.
- `concert_artists`: Table linking artists to specific concerts along with their role ("headliner" or "opener").
