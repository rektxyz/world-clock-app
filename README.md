# world-clock-app


World Clock — Global Time & Time Zone Converter

Lightweight, local-first world clock and time zone converter.
No sign-up, no external API, no tracking. Just open index.html in a browser.

What it does:
- Realtime global time cards
- Add city by name, IANA zone, or raw offset like +0600
- Convert between two time zones with swap support
- Known countries + zone summary
- Pause / resume live updates
- Works fully offline once loaded
- Premium dark UI with analog + digital clock

What it accesses:
- Local device time via new Date()
- UTC time
- Per-city time via Intl.DateTimeFormat
- No network calls; no external APIs

Install:
- Option 1 (fastest): download index.html and double-click to open it
- Option 2: python -m http.server 5173 then open http://localhost:5173
- Option 3: VS Code Live Server extension, open index.html

Push from local:
git clone <repo_url>
cd world-clock-app
git pull origin main
git push origin main

License: MIT
