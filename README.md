# FISHR

A free, offline-first catch-log web app (PWA) for shore and boat fishing in
Tenerife and the Canary Islands. Log a catch in seconds — photo, species,
weight, length, kept/released — and FISHR stamps it with the conditions at
that spot and time: tide height and direction, swell, sea temperature, wind
and moon phase. Over a season it tells you when and where your fish actually
come.

No account, no server, no tracking. Everything lives on your device.

## Features

- **Fish identification** — with your own free Google Gemini API key
  (see below), tap "Identify this fish" on a catch photo and FISHR asks
  Gemini for its top 3 matches from the Canary species list, with
  confidence and a distinguishing feature. Tap one to fill the species;
  nothing is saved without your tap. Suggestion only — always check
  before keeping or eating a fish.
- **Contribute catch photos (opt-in)** — help train FISHR's own offline
  fish ID model (fishr-id). Pick saved catch photos, check the species,
  consent to CC-BY 4.0, and share/download a contribution pack. GPS, spot
  names and date caught are never included; photos are re-encoded to strip
  EXIF metadata. Nothing is uploaded by FISHR itself.
- **Log catch** — photo (auto-shrunk to max 1024 px JPEG before saving),
  searchable list of ~60 Atlantic/Canary species, weight/length,
  kept/released toggle, editable date/time, GPS location (with manual
  coordinate fallback), spot name and notes.
- **Conditions auto-stamp** — on save (and via a preview button) FISHR
  fetches hourly sea level, wave height and sea-surface temperature from the
  [Open-Meteo Marine API](https://open-meteo.com/en/docs/marine-weather-api)
  and wind from the Open-Meteo forecast API for the catch location/time,
  works out rising/falling tide from neighbouring hours, and computes moon
  phase locally. Saving is never blocked by the network: offline catches
  save with "conditions pending" and can be stamped later from the Catches
  tab.
- **Minimum-size warnings** — Canary Islands minimum sizes (see Sources)
  for the species we could source. FISHR warns, never blocks, and reminds
  you to check current rules.
- **Catches** — photo list with conditions summary, delete (with confirm),
  and one-tap **share cards**: a 1080×1350 PNG with photo, species, size,
  date and conditions line, shared via the phone share sheet or downloaded.
- **Stats** — totals, species count, personal best per species, catches by
  month chart, catches by tide direction.
- **Spots** — catches grouped by named spot or rounded coordinates, with
  counts and best fish, an offline relative-position plot (no map tiles),
  and editable spot names. Spots stay on the device — nothing is uploaded.
- **Licence card** — name, number, type, expiry and optional photo, with a
  countdown, a warning inside 30 days, and an expired state.
- **Backup** — export all catches + licence + spot names as a JSON file;
  import with merge (duplicates skipped) or replace. Storage usage shown.
- **PWA** — installable to the home screen, works offline after first load
  (service worker caches the app shell; API calls are never cached).

## Data & backup notes

- Data is stored in the browser's `localStorage` under the keys
  `fishr_catches` and `fishr_license` (compatible with the original FISHR
  app, so existing logs carry over; new fields are optional additions),
  plus `fishr_spot_names`.
- Photos are stored inline as resized JPEG data URLs. Browser storage is
  limited and can be cleared by the browser/OS — **export a backup
  regularly** (Licence tab → Export backup) and keep the JSON somewhere
  safe. Import restores it on any device.
- Network calls: Open-Meteo for conditions (catch coordinates and date),
  and — only when you tap "Identify this fish" — Google Gemini for photo
  identification (see below). No accounts, analytics or third-party CDNs.

## Fish ID: free Gemini key

Photo identification uses Google's Gemini vision model
(`gemini-2.5-flash`) with **your own free API key**:

1. Open [Google AI Studio](https://aistudio.google.com/apikey) and sign in.
2. Tap **Get API key** and create a key (free tier, no card needed).
3. In FISHR, go to the Licence tab → **Fish ID settings**, paste the key
   and save. It is stored only in this browser (`fishr_gemini_key`) and
   can be removed there at any time.
4. Add a catch photo and tap **Identify this fish**.

**Privacy:** the key never leaves your device except to authenticate to
Google. The catch photo is sent to Google only when you tap Identify.
Google's free tier may use submitted content to improve its products —
don't send anything sensitive. Identification needs a connection; offline,
pick the species manually as before.

## Deploying on GitHub Pages (free)

The app is plain static files with **relative paths** (`./manifest.json`,
`./sw.js`, `./icon-…`), so it works from a project subpath such as
`https://<user>.github.io/fishr/` — no build step.

1. Copy `index.html`, `manifest.json`, `sw.js`, `icon-192.png` and
   `icon-512.png` into the repository root (or a `docs/` folder).
2. On GitHub: **Settings → Pages → Build and deployment → Deploy from a
   branch**, choose the branch and folder, save.
3. Wait a minute, open the Pages URL on your phone, and use
   "Add to Home Screen" to install it.
4. After updating files, bump `VERSION` in `sw.js` so phones pick up the
   new shell instead of the cached one.

Local test: serve the folder with any static server, e.g.
`python3 -m http.server` in this directory, then open
`http://localhost:8000/`. (Opening `index.html` as a `file://` URL works
for most features but service workers and GPS need http(s) or localhost.)

## Minimum-size sources

Warnings use the Canary Islands table (Annex III, *caladero canario*) of
**Real Decreto 560/1995**, which sets minimum sizes for Spanish fishing
grounds; recreational fishing in external waters must respect these sizes
under Real Decreto 347/2011. Included: European sea bass 22 cm, dusky
grouper 45 cm, Canary grouper (gitano/abade) 35 cm, gilt-head bream 19 cm,
white sea bream 22 cm, black bream (chopa) 23 cm, salema 24 cm, comber
19 cm, red/striped red mullet 15 cm, Atlantic horse mackerel 12 cm,
octopus 1 kg.

- BOE, Real Decreto 560/1995 (consolidated text):
  https://www.boe.es/buscar/act.php?id=BOE-A-1995-8639
- Annex III as republished with amendments:
  https://leyes.aclarado.es/normas/BOE-A-1995-8639

Rules change, and inshore (autonomous community) rules can differ from
offshore (state) rules. **Always check the current rules** for where you
are fishing before keeping a fish. Species without a sourced Canary size
are deliberately omitted rather than guessed.
