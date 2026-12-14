# Emergency Reporting Service

A browser-based prototype for reporting emergencies on an interactive map. People submit the emergency type, location, contact details, comments and an optional photo, and each report appears as a marker on the map and a row in the table.

## Features

- Interactive OpenStreetMap map built with Leaflet
- Address search with the Nominatim geocoder
- Table of reports that follows the visible map area
- Password-protected admin view to mark reports as resolved
- Export of all reports to Excel

## Tech

HTML · CSS · JavaScript · Leaflet · Nominatim · CryptoJS · SheetJS

## Run it

Open `index.html` in a browser. Reports are saved in the browser's local storage, so this is a single-browser prototype with no server.

For a detailed technical write-up, see [Description.md](Description.md).
