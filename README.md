# Steady 2027 — your strength & accountability app

Files: `index.html` (the whole app) · `manifest.json` + `sw.js` (make it installable and usable offline) · `icon-192.png`, `icon-512.png`.
Keep all five files together in one folder. Your data lives only on your phone (browser storage).

## 1. Open it on your phone
- **Easiest (free hosting):** put the folder on GitHub Pages (steps below), then open the link on your phone.
- Opening `index.html` straight from a computer works for a quick look, but the Home Screen install and offline mode need a web address (https).

## 2. Add it to the Home Screen
- **iPhone (Safari):** open the link → Share button → **Add to Home Screen**.
- **Android (Chrome):** menu (⋮) → **Install app** / **Add to Home screen**.

## 3. Run the tests
Add `?tests` to the end of the address (e.g. `…/index.html?tests`), or tap **Progress → Run self-tests**. You should see "All checks passed". The last check validates your plan data and tells you in plain words if something you edited is wrong.

## 4. Host it free on GitHub Pages
1. Create a free account at github.com → **New repository** (name it e.g. `steady`, keep it Public).
2. **Add file → Upload files**, drag in all five files, **Commit**.
3. **Settings → Pages** → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/steady/`.
(Pages repos are public: your *data* is never uploaded — it stays on your device — but the plan text is visible.)

## 5. How to edit your plan
Everything is in the **DATA BLOCK** at the top of the `<script>` in `index.html` (search for `DATA BLOCK`). After editing, run the self-tests.

| I want to… | Go to |
|---|---|
| **Add Month 4** | `months:` → copy one whole `{ id:3, … }` block, paste after it (add a comma), set `id:4`, `name`, `start`, `end` (day after Month 3 ends), `setsByWeek`, and the six `slots`. Any new exercise must exist in `exercises:` first. |
| **Swap an exercise** | In the month's `slots`, edit the `gym:` / `home:` lists (first item is the default; more than one gives a dropdown). To invent a new exercise, add it to `exercises:` (name, step, inc, cues). |
| **Change the weekly layout** | `weekLayout:` (1 = Mon … 0 = Sun) using keys from `activities:`. For one-off changes use the dropdown on the Today screen. |
| **Add ideas** | `ideas.workout` / `ideas.food`: copy a line, change `cat`, `by`, `title`, `url`. Add pantry items to `staples`. |
| **Adjust protein** | `nutrition.proteinLow` / `proteinHigh`, and the quick-add list `nutrition.sources` (grams also editable in Progress → Settings). |
| **Edit the minimum viable day / habits** | `minimumViableDay`, `habits`, `graceDaysPerWeek`. |
| **Meal times** | `meals:` (24-hour `HH:MM`). |

Your saved history is stored separately from the plan, so editing the plan never deletes past entries.

## Reminders — the honest version
A web page cannot reliably wake your phone in the background. The **"next meal due" banner** always works while you're in the app. Browser notifications work while the app is open/recently active (on iPhone they need the Home Screen install, iOS 16.4+). The most dependable option is **Progress → Download calendar reminders (.ics)** and opening it in your Calendar app.

## Vision board & colors
Pinterest doesn't allow private boards to be embedded. Instead: on Pinterest, screenshot or save a few images you love → Vision tab → **Upload images** (they're shrunk and kept on your phone). Tap **Palette** on an image: the app finds its dominant colors and offers **Use as my app theme**. Mark images **Header** (home banner) or **Why** (they rotate daily on Today). If your board is public you can paste its link and tick the embed box.

## Updating the app later
If you change files and your phone keeps showing the old version, open `sw.js` and change `steady2027-v1` to `steady2027-v2`.

## Backups
Progress → **Export backup** saves a JSON file (includes vision images). **Import backup** restores it on any device. Do this monthly.

## Assumptions
- Units are pounds; BMI uses 5'4" (64 in).
- Protein range 95–130 g/day = 1.6–2.2 g/kg at 130 lb (general guideline).
- Rest days: Sunday has the 10-min neck/mobility session; Saturday is a free "walk day" so the weekly layout fills all 7 days (SoulCycle Tue, hot pilates/yoga Thu, arm/low-impact Fri).
- Home options: Month 1 pull uses a one-arm row or band pulldown (no lat pulldown machine at home); Month 2–3 "A or B" choices appear as dropdowns.
- Progression nudges (Month 2+): all target sets done at the top rep, then +2.5 lb (upper body/dumbbells) or +5–10 lb (lower body/machines).
- Streak: a day counts if the minimum viable day (steps, workout, protein) is done; one missed day per rolling week is forgiven.

## Ideas for next iterations
1. Rest-timer between sets. 2. Per-set RPE/notes. 3. Deload-week suggestions. 4. Monthly "review & reset" screen with a prompt for next month's intention. 5. Photo-free measurements chart (waist/hips). 6. Haptic/sound on set-done. 7. Optional encrypted backup file. 8. Auto-detect public-board images once you decide to host a tiny proxy.
