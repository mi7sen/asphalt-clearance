# asphalt-clearance

نموذج فحص ما بعد فرش الطبقة النهائية (Type III) — تطبيق ويب للهاتف.

Live: https://mi7sen.github.io/asphalt-clearance/

## What it does
- Engineers fill the 15 yes/no checks on the phone, add photos and sign.
- Exports a real A4 PDF on the phone and shares it (WhatsApp, email, Files) or prints it.
- Works offline after the first visit; can be added to the home screen.
- Keeps the form, photos and signatures on the phone until "نموذج جديد".
- Checks before export: unanswered items, "لا" without notes, result mismatch, missing signatures.
- GPS button and photo stamps (date, time, location).

## Files
- `index.html` — the whole app.
- `sw.js` — offline cache. Change `VERSION` when fonts or icons change.
- `manifest.webmanifest`, `icons/` — home-screen install.
- `fonts/` — Tajawal (SIL Open Font License, see `fonts/OFL-Tajawal.txt`).

## Logo
Upload `logo.png` next to `index.html`, then in `index.html` set `logo: 'logo.png'` in `ORG`.
