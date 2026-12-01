# OFFICEPULSE — Smart Employee Attendance Dashboard

Static, responsive dashboard prototype for an ESP32 + fingerprint employee attendance concept. Built with plain HTML, CSS, and JavaScript and intended for GitHub Pages.

## Files
- `index.html` — page structure
- `style.css` — styles (kept separate)
- `app.js` — demo UI interactions and sample data

## Demo interactions
- Dashboard statistics and attendance overview
- Employee table, add employee form, and demo delete action
- Fingerprint scan simulation (does not connect to a physical scanner)
- Device Online/Offline UI toggle
- Shift settings modal (demo only)
- Approve leave and overtime (demo data)
- Attendance CSV export

## Publish with GitHub Pages
1. Create a public GitHub repository named `OFFICEPULSE`.
2. Upload `index.html`, `style.css`, `app.js`, and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for the deployment and open the URL shown in Pages.


## Important
This is a front-end demo only. It does not yet connect to ESP32 hardware, a fingerprint reader, Firebase/backend, real admin authentication, or cloud sync. Do not use real employee personal or biometric data in this prototype. Biometric data should be handled securely and kept off the public repository.
