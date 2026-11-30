# Personal Website
A personal website created to learn and practice web development fundamentals using HTML, CSS, JS, and SQL. 

## Overview
**Frontend:** Home (`index.html`) and `concerts.html` pages with custom JS navbar and footer components, responsive design via CSS media queries for mobile, tablet, and desktop, and a Leaflet map that renders venue markers, popups with specific concert details, a custom reset-view button, and fun fact stats box.

**Backend:** Cloudflare Pages Function `onRequest` API endpoint querying D1 and returning data as JSON for the Leaflet map.

**Database Schema (Cloudflare D1 SQLite database):**
- `venues`: Venue name and latitude/longitude coordinates.
- `concerts`: Table linking venue, concert date, tour name, and ticket price.
- `artists`: Artist names.
- `concert_artists`: Table linking artists to specific concerts along with their role ("headliner" or "opener").
