# Emergency Reporting Service — Technical Description

## Purpose

A **client-side emergency incident reporting** prototype centered on an **interactive map**. Citizens submit **name, phone, emergency type, location, optional coordinates, comments, and optional photo**. Reports appear as **map markers** and **table rows** with **OPEN/RESOLVED** workflow. Data persists in **`localStorage`** (browser-only). **Admin resolution** is gated by **MD5 password hash** (CryptoJS). **Export to Excel** uses **SheetJS (XLSX)**.

Use this for **maps/GIS lite**, **browser storage**, **security discussion (hashing)**, and **vanilla JS** interviews.

---

## Files

| File | Role |
|------|------|
| `index.html` | Public reporting UI + map container + table |
| `login.html` | Entry or admin flow (if separate from index — confirm structure) |
| `script.js` | Leaflet map, geocoding, storage, table UI, admin gate, export |
| `style.css` | Presentation |

**External libraries (from script behavior):**

- **Leaflet** — map tiles, markers, popups
- **Leaflet.Control.Geocoder** with **Nominatim** — forward geocoding from address text
- **CryptoJS** — MD5 for password comparison
- **SheetJS (XJSX)** — `XLSX.utils.json_to_sheet`, workbook download

---

## Map setup (`script.js`)

- **`L.map("map").setView([49.276765, -122.917957], 12)`** — default center near **Burnaby/Vancouver** area (SFU-adjacent coordinates)
- **Base layer:** OpenStreetMap tiles with standard attribution
- **Events:** `moveend` and `zoomend` → **`filterReportsByMapBounds`** to sync visible table rows with map viewport

---

## Data model (in-memory + localStorage)

**Array `reports`:** loaded from `localStorage.getItem("emergencyReports")` or `[]`.

**Each report object** (fields used in code):

| Field | Meaning |
|-------|---------|
| `lat`, `lng` | WGS84 coordinates |
| `name`, `phone` | Reporter contact |
| `emergency` | Emergency type (string) |
| `location` | Human-readable address or description |
| `comments` | Free text |
| `image` | Base64 data URL string or `null` |
| `time` | `new Date().toLocaleString()` at save |
| `status` | `"OPEN"` or `"RESOLVED"` |

**Persistence:** `localStorage.setItem("emergencyReports", JSON.stringify(reports))` after each add or status change.

**Limitation:** Data is **per-browser, per-origin** — not a real multi-user backend.

---

## Submit flow (public form)

**Listener on `.submitButton`:**

1. **preventDefault**
2. Reads required fields: name, phone, emergency, location — if missing, **alert** and return
3. **Branch on coordinates:**  
   - If longitude & latitude provided: `parseFloat`, validate not NaN  
   - Else: **`L.Control.Geocoder.nominatim().geocode(location, callback)`**  
     - If no results: alert with guidance (be specific or use coordinates)  
     - Else take `results[0].center` as lat/lng
4. **`handleReport(lat, lng)`**  
   - If image file selected: `FileReader.readAsDataURL` → embed in report  
   - Else `image: null`
5. **`saveAndRenderReport`** merges fields + timestamp + status OPEN, pushes to `reports`, saves localStorage, **`addMarkerAndRow`**, clears inputs

---

## Marker and table UI (`addMarkerAndRow`)

- Creates **Leaflet marker** at `[lat, lng]`, popup title = emergency, body = location
- **`markers[time]`** maps report timestamp string → marker layer (for later removal)
- **Appends `<tr>`** with columns: location, emergency, time, status, actions
- **Actions cell:**  
  - “More Info” clickable → **`moreInfoClick`** opens detail panel with optional image and full fields  
  - If status OPEN: **resolve icon** (`cross.svg`) visible

---

## Resolve workflow (admin)

- Click cross → **`showPasswordBox(onSuccess)`** displays `.admin` password UI
- **Expected password:** plaintext `"remove"` hashed with **CryptoJS.MD5** compared to constant `adminPasswordHash`  
  - **Security note:** MD5 is **cryptographically weak**; password is **hardcoded** in client JS — **anyone can read source** and crack offline. Acceptable only for **class prototype**; production needs server-side auth and strong hashing (bcrypt/Argon2) over HTTPS.
- On success:  
  - Status cell → **RESOLVED**  
  - Hide cross and “More Info”  
  - **`map.removeLayer(markers[time])`**, delete from `markers`  
  - Update `reports` in localStorage with new status

---

## Map-bound filtering (`filterReportsByMapBounds`)

- Clears table body
- For each report, if `bounds.contains([lat,lng])`, **`addMarkerAndRow(report, false)`** (false = do not duplicate marker — only table row; markers from initial load remain — **verify** consistency with design)
- If no visible reports or detail panel points outside bounds → **`hideAccidentDisplay`**

---

## Detail panel (`moreInfoClick` / `hideAccidentDisplay`)

- Sets `accidentDisplay.dataset.lat/lng` for bounds logic
- Renders image (if any), bold lines for type, location, reporter, time, comments
- **`visibility: visible`** on container

---

## Excel export (`exportToExcel`)

- If no reports: alert
- Maps `reports` to flat objects (report #, name, phone, type, location, lat/lng, time, status, comments, has image)
- Column widths set on worksheet
- Writes **`Emergency_Reports_{YYYY-MM-DD}.xlsx`**
- User alert confirmation

---

## How to summarize by role

- **Frontend:** Leaflet + OSM, geocoding fallback pattern, DOM table sync, FileReader images
- **Persistence:** localStorage JSON serialization, including base64 images (size limits apply)
- **Security (critical thinking):** client-side MD5 gate is **not real security** — discuss threat model
- **GIS:** bbox filtering, marker lifecycle

---

## Production migration path

- POST reports to **REST API** with auth and file storage (S3)
- Use **PostGIS** or Elastic for geo queries
- Replace MD5 gate with **role-based admin** session
- Add **rate limiting** and **spam protection** on public forms
