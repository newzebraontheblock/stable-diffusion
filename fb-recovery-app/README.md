# fourth & beyond recovery diary (web app)

A private recovery diary that installs to the home screen and works offline.
Entries stay on the user's phone. No server, no accounts, nothing sent to us.

## Files
- `index.html` – the whole app
- `sw.js` – offline support (bump `VERSION` whenever any file changes, so phones update)
- `manifest.webmanifest` + `icons/` – home-screen name and icon
- `_headers` – hosting headers (Netlify / Cloudflare Pages read this)

## Put it online (free, about 5 minutes)
1. Make a free account at netlify.com.
2. Go to app.netlify.com/drop and drag **fb-recovery-app.zip** (or this folder) onto the page.
3. Netlify gives you a web address. Open it on your phone to try it.
4. Optional: in Netlify, **Domain settings → Add a domain**, e.g. `diary.fourthandbeyond.com`,
   then add the record Netlify shows you at your domain provider.
5. Point the QR code on the kit card at that address.

To update later: change the files, bump `VERSION` in `sw.js`, and drag the folder onto
**Deploys** in Netlify. Phones show "A new version is ready".

## Before real users
- Replace the draft privacy notice (in `index.html`, search "Draft: to be replaced").
- Check the help list (search `const ROUTES`) matches the printed support card.
- Add the app to the safeguarding and escalation protocol.
- Record the DPIA decision: data stays on-device, so we hold no diary data.

## Brand fonts (privacy)
Put `Alice-Regular.ttf` and `AlbertSans-VariableFont_wght.ttf` in the `fonts/` folder before uploading
(see `fonts/README.txt`). With them in place the app makes no requests to Google.
Without them it falls back to Google Fonts.

## PIN lock
Optional, set in Help → Your data. It's a privacy screen, not encryption: it stops someone casually
opening the diary on her phone. The PIN can't be reset; "Forgotten your PIN?" offers to delete the diary
so she can restore a backup. Urgent-help numbers are reachable from the lock screen without the PIN.
