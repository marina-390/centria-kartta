# Centria koulutuskartta & Suuntavisa

An interactive programme map and quiz for school visits by a student ambassador at **Centria University of Applied Sciences**, Finland.

**Live site:** https://marina-390.github.io/centria-kartta/
**Quiz only:** https://marina-390.github.io/centria-kartta/#visa

> 🇫🇮 Interaktiivinen koulutuskartta ja visa Centria-ammattikorkeakoulun opiskelijalähettilään koulukäynneille. Pelaaja vastaa 10 kysymykseen, saa sopivan alan ja lahjakoodin, jolla voi valita pienen palkinnon.

## Features

- **Programme map** – Centria's three campuses (Kokkola, Pietarsaari, Ylivieska) and all bachelor's (AMK) programmes, filterable by campus, field, study mode (day / blended / online) and language, with search.
- **Quiz "Mikä ala sopii sinulle?"** – 10 questions; scores five fields and shows matching programmes. Includes an "open direction" result for undecided students.
- **Gift code** – each finished quiz shows a code (e.g. `TEK-4821`) that students show to the ambassador to pick a small prize. The code stays the same on one device.
- **Statistics** – every finished quiz is sent to a private Google Sheet via Google Apps Script, with daily, monthly and per-field summaries. No personal data is collected.
- **Responsive & accessible** – works on phones, keyboard-friendly, light and dark themes, reduced-motion support.
- **Print materials** – A3/A4 posters and an A5 table sign with QR codes (made separately).

## Tech

- Plain **HTML, CSS and JavaScript** in a single `index.html` – no frameworks, no build step
- **GitHub Pages** for hosting
- **Google Apps Script + Google Sheets** for anonymous quiz statistics

## How the statistics work

1. When a quiz ends, the page sends `{ field, lang, code }` to a Google Apps Script web app (`SHEET_URL` in `index.html`).
2. The script accepts only known field values and appends one row to a private sheet.
3. Formulas in the sheet count quizzes per day, per month and per field.

The sheet is private to the owner; the script only accepts data and never returns it.

## Data

Programme information is collected from Centria's public website (AMK degrees, November 2026). Study modes may vary by campus – always check the programme page on centria.fi.

## Author

**Maryna Yehereva** – ICT student and student ambassador (opiskelijalähettiläs) at Centria UAS, 2026–2027.

© 2026 Maryna Yehereva. All rights reserved. Please contact me before reusing this code.

*This is a student project and not an official Centria website.*
