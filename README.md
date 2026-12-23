# CareTrail Pillbox

Remote medicine tracking (H-II, Paati's Pillbox) with a picture-and-voice medicine plan (Track 2).
This is a new build written from the project guides, not an edit of earlier source code.

## Technology
Node.js (built-in HTTP server and SQLite), plain HTML/CSS/JavaScript, Server-Sent Events. No npm packages.
The frontend and backend run together as one server.

## Run it in VS Code
1. Install Node.js 22.13 or newer.
2. Open this folder in VS Code, then open a terminal (Terminal > New Terminal).
3. Run:

       npm install      # nothing to download; there are no dependencies
       npm test
       npm run demo     # fictional data, or: npm start  (empty real database)

4. Open http://localhost:3000. On Windows you can also double-click demo.bat or start.bat.

## Demo accounts (demo mode only, password Demo@1234)
paati@demo.local (patient), meena@demo.local (caregiver), doctor@demo.local (doctor).
Sign in to each in a different browser or a private window, as tabs share one login.

## Real use (npm start)
1. Create a patient account and a caregiver account.
2. Create a doctor/pharmacist account using the code printed in the terminal (or set REVIEWER_CODE).
3. Patient: open "Family setup", create an invite code (valid 15 minutes, one use). Caregiver enters it.
   Create a second code for the doctor/pharmacist.
4. Caregiver adds medicines. Doctor/pharmacist approves them. Only then does the patient see them.

Doses start from the approval time: a medicine approved at 3 pm creates no 8 am dose that day.

## Environment variables and database
Copy .env.example to .env to change the port, alert delay, time zone or doctor code.
The database is created automatically at data/pillbox.db. Back up that file. Schema changes are not migrated.

## Testing on a phone
Set HOST=0.0.0.0 in .env and open the address printed in the terminal, on the same Wi-Fi.
This is plain HTTP: use it only for testing with fictional data. Do not set it in demo mode on a shared network.

## Limits (please read)
- Alerts appear while the app is open. There are no push notifications to a closed app or locked phone.
  Browser alerts work on localhost or HTTPS only, and some phone browsers do not support them.
- The server must be running for the 30-minute check.
- Spoken instructions use the device's voices. Install a Tamil or Hindi voice and test it.
- Offline: taps made while the page is already open are saved and sent later. The page cannot load offline,
  and taps sent more than 24 hours later are recorded with the sending time.
- "Taken" is the patient's own report, not proof of swallowing.
- Not included: prescription photo OCR, ASHA and pharmacy portals, voice analysis, emergency access.
- Not reviewed for clinical or privacy compliance. Internet hosting needs HTTPS and further security work.

## Troubleshooting
- "No such built-in module: node:sqlite": update Node.js.
- Port busy: change PORT in .env.
- SQLite "experimental" warning: harmless.
- No sound: tap the large speaker button once, and check the volume.
- Reset demo data: stop the server and delete data/demo.db.
