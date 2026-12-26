# Points Tracker

Generic PWA for tracking attendance points for a roster of people. A full-shift absence is 1 point, a half-shift absence is 0.5 points, and each point falls off 181 days after the absence date. Fallen-off points are marked "off" and no longer count toward a person's total.

Features:

- Roster with each person's current active total and next fall-off date
- Per-person table: absence date, full/half, running total, fall-off date
- Add, edit, and delete points; add, rename, and remove people
- Make a shareable PNG image of one person's points
- Starts empty — add your own roster

## Install

Open the site in your phone browser, then use Share -> Add to Home Screen. It runs full-screen and works offline after the first load.

## How saving works

Your roster and points live only on your device (IndexedDB) — nothing is uploaded anywhere by default, and each device has its own separate data. Use Settings -> Export JSON to save a backup file, and Import JSON to restore it or move it to another device. Optionally, Settings also supports automatic backup to your own private GitHub repo with a fine-grained token that stays on your device.
