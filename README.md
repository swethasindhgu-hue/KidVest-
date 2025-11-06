# KidVest Website Starter (Demo-Only, No Backend)
This is a static starter you can open locally or host on GitHub Pages/Netlify.

## Pages
- `index.html` – Home + CTAs
- `pages/school.html` – School creates student & sends digital consent (OTP simulated)
- `pages/parent.html` – Parent approves using OTP (simulated) and gets Public ID + hidden Internal ID
- `pages/student.html` – Student demo dashboard
- `pages/admin.html` – Admin demo stats

## Notes
- OTP and ID generation are simulated in `assets/app.js`.
- Replace with real backend later (Node/Express or Firebase).
- Dual-ID system: Public short ID for humans; Internal secure ID for backend.
