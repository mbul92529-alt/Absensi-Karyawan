# OFFICEPULSE — Interactive Attendance Prototype

A static browser-based employee attendance simulation UI. This is a frontend demo; it does not yet connect to an ESP32/fingerprint reader or cloud backend.

## Included files
- `index.html` — page structure
- `style.css` — styles (kept separate)
- `app.js` — interactions and demo state

## Interactive features
- Dashboard counters recalculate from employee records
- Employee add, search, delete
- Fingerprint scan simulation: choose employee and check-in/check-out
- Duplicate check-in prevention; check-out requires a check-in
- Late status calculation using configured shift start and tolerance
- Attendance scan log with reset and CSV export
- Shift schedule editing and saved settings
- Leave/permission requests with approve/reject actions
- Overtime entries with approve/reject actions
- ESP32 Online/Offline toggle
- Attendance and scan-log CSV downloads
- State is persisted locally using browser `localStorage`

## Run locally
Open `index.html` in a browser, or publish the repository using GitHub Pages.


## Reset demo data
Use the browser DevTools console and run:
```js
localStorage.clear(); location.reload();
```

## GitHub Pages
Upload `index.html`, `style.css`, `app.js`, and this README at the repository root. In repository Settings → Pages, choose Deploy from a branch → `main` → `/ (root)`.


## Limitations
- Scan is simulated; no physical biometric sensor is read.
- Demo records are stored in the browser on the current device only.
- Online/offline is a UI toggle, not a live ESP32 connection.
- No authentication or cloud sync is included.
