# HeadTrack+ — integrated health diary (prototype 1.1)

A separate, local-first progressive web app for iPhone. Apple Watch sleep and MyFitnessPal nutrition are linked to symptom records by Brisbane calendar date. No server, API credentials, trackers, external JavaScript libraries or build steps.

## Install without changing your existing HeadTrack

1. Open the **existing HeadTrack** from its Home Screen icon and export its JSON backup. Save it securely in Files. Do not uninstall or overwrite the original app.
2. Unzip this package. Create a **new** GitHub repository (e.g. `headtrack-plus`). Upload the contents of the `headtrack-plus` folder to its root. The `index.html` must be at the repository root. Do not upload actual health or diary exports to GitHub.
3. In repository Settings → Pages, select Deploy from a branch, `main`, `/ (root)`. Open the HTTPS address on iPhone Safari. Use Share / Page Menu → Add to Home Screen → Open as Web App.
4. Open HeadTrack+ and go to Data → Import backup JSON. Review the mapping count and verify entries before using it. The original legacy JSON is preserved inside the HeadTrack+ backup, even if no entries can be mapped. This does not modify the original app's storage. Keep the old app and original backup until migration is verified.
5. Once loaded online, the app shell is cached for offline use. Export a fresh backup regularly. The new app uses a different localStorage key (`headtrack-plus-v1`); data is not automatically copied from HeadTrack.

Local preview: from the app folder run `python3 -m http.server 8000`, then open `http://localhost:8000`. Do not expose the server publicly or put your health export in the served folder.

## Connect MyFitnessPal to Apple Health

MyFitnessPal → More (or profile icon) → Settings → Sharing & Privacy → HealthKit Sharing. Enable writing relevant nutrition categories to Apple Health. Verify values in the Health app (Nutrition and Data Sources). Apple's permissions may be changed under Health profile → Apps → MyFitnessPal, or Settings → Health → Data Access & Devices.

MyFitnessPal transfers meal summaries and most nutrients but not actual food timestamps, caffeine or vitamin A. Historical records may be incomplete. This app does not use a private MyFitnessPal API or require your login details.

## Import health data

1. Health app → Summary → profile picture → Export All Health Data → Save to Files.
2. In Files, tap the ZIP to extract it. Find `apple_health_export/export.xml` (not `export_cda.xml`).
3. HeadTrack+ → Data → Import Apple Health XML. Select that XML. Only supported Apple Watch sleep samples and MyFitnessPal-origin nutrient samples from the last 365 calendar days are processed. Raw XML is not retained. Imports happen in the browser; they are not sent to a server.
4. Review source names and counts in Data. Reimport the export as needed; matching day summaries are replaced, not added. Days absent from a new import are retained (deletions in Health are not automatically propagated). Large XML files may exceed phone memory; the app rejects files over 100 MB on any device. If needed, use a desktop to extract a smaller valid HealthData XML containing relevant Record elements; avoid online conversion services. A desktop preview has separate local storage; export its HeadTrack+ JSON and merge it on the iPhone.

Optional MyFitnessPal Premium: export data using the official MyFitnessPal export function, unzip the nutrition summary CSV, and import it via Data. Expected headers are Date (ISO YYYY-MM-DD), Calories, Protein (g), Carbohydrates (g), Fat (g), and similar nutrient columns. The importer recognises a number of header variants, but actual exports have not been tested. Only matching nutrient columns are used. Meal rows are summed by date; actual meal timestamps and notes are not used in this version. A new CSV replaces overlapping days. CSV values take precedence over Health nutrient values for the same date and metric to avoid adding the two sources together. The CSV's date range may extend beyond 365 days.

## Daily workflow

- Continue logging food in MyFitnessPal and sleeping with your Apple Watch.
- HeadTrack+ Symptoms: save ordinary check-ins or use Start episode / End episode. Start and end use the same symptom fields and history. Select actual symptom time, intensity, description, associated symptoms, contributing factors, medication and notes. Episode boundary timestamps and individual boundary deletion are restricted in this prototype.
- Food: log specific food/drink exposures and actual times on all days, including symptom-free days. The preceding-24-hour symptom form checklist is retrospective recall, separate from the timestamped exposure log.
- Today: after a day ends, select it and confirm no headache/dullness or confirm logged symptom scores. A missing record is not assumed to mean no headache. Editing/deleting symptom scores invalidates that day's confirmation.
- Patterns: 30/90/180/365-day range; 14-day linked overview, short-sleep headache rate by group, prior-day nutrition averages by next-day headache status, and exposure history during 24 hours before explicitly recorded episode starts. Backfilled exposures are labelled when logged after onset. Small samples and confounding matter.
- Data: export daily CSV, symptom CSV, full restorable JSON backup, or print the Patterns view to PDF using the browser print/share interface if available. JSON includes food exposures, imported summaries, and preserved original legacy JSON. CSV is not a backup.

## Important analytical limitations

- This is exploratory, not a migraine diagnosis or a predictive clinical model. A doctor should interpret symptoms and investigate other causes. Avoid eliminating foods solely based on these associations.
- Dates are aligned to Australia/Brisbane (UTC+10), even if travelling. Entry controls use the device's local timezone and store timestamps in UTC; the daily display is in Brisbane time. Sleep is grouped noon-to-noon and labelled with the ending calendar date. A late nap therefore belongs to the next window. Watch sleep stage intervals are merged for total asleep duration to avoid double-counting. Stage totals can overlap where source records conflict; not all sleep stages are available. First/last asleep timestamps are not time in bed. No extrapolation of missing sleep.
- The sleep/headache rate is a same-day association and may include sleep recorded after an early headache onset. Previous-day nutrition averages reduce obvious same-day time leakage but do not prove exposure occurred before an episode, and the source data can be incomplete. No p-values, adjusted regressions, confidence intervals or automated trigger rankings are implemented.
- Food exposures are user-entered; there is no proof of absence on days without food records, so the app does not calculate food-specific risk rates. The trigger list is a list of possible exposures, not a list of proven migraine triggers.
- Health source matching is deliberately narrow (Apple Watch in source/device name; MyFitnessPal in source name). Nutrient records are deduplicated by type/time/source/value and incompatible units ignored. Some legitimate identical samples might be collapsed, or changed/corrected samples double-counted. Check totals against Apple Health and MyFitnessPal. Hydration and caffeine often will not be present because only MyFitnessPal source records are read for nutrients. Other Health data (steps, exercise, HRV, weather) is not implemented yet.
- Native HealthKit sync would be a separate development step; this is manual file import, not automatic syncing. No official food-item API integration is included. Native iOS deployment needs a Mac/Xcode and signing; direct HealthKit requires capabilities/entitlements and device testing.

## Security and storage

Health data stays in browser localStorage; no server or analytics. Browser storage is not separately encrypted by this application; it can be wiped by browser/device settings or storage pressure. The code hosted by GitHub Pages is public if your repo is public. Backups contain sensitive information in plain JSON: use private, secure storage and never commit them. Only install code you trust, review updates, and keep backups. The app shell cache does not store imported health files. Import limits are deliberately conservative; very large legacy backups can exceed localStorage quota. In that event a visible error appears and data remains in memory until the app closes; export immediately. No direct access to the original tracker data or original v7 source code was available: migration is best-effort and does not claim complete feature/field compatibility. Never replace the original tracker until checked.

## Tests

`node test-core.cjs` runs synthetic tests for date alignment, overlapping sleep, nutrition source filtering, duplicate records, quoted CSV, missing data, source precedence, confirmation and legacy mapping. No real Apple Health or MFP data was used. Test on your actual iPhone before relying on the app. An in-memory Chromium UI smoke test passed (episode start/end, food logging, nutrition CSV, legacy JSON import and day confirmation using mocked localStorage). Hosted navigation was blocked by the test environment, so service-worker caching, real persistent storage, downloads and Safari/iOS remain unverified.

Official references:
- https://support.myfitnesspal.com/hc/en-us/articles/360032271092-Apple-Health-connection-and-syncing
- https://support.myfitnesspal.com/hc/en-us/articles/360032273352-Export-your-nutrition-progress-and-exercise-data
- https://support.apple.com/en-au/guide/iphone/iph5ede58c3d/27/ios/27

## v1.1 — HeadTrack v7 migration fix

For an existing HeadTrack+ deployment, replace the source files in the same repository; do not change the localStorage key or remove the Home Screen app. Export a HeadTrack+ backup first. Reopen online after Pages deploys until the header shows v1.1, then import the original v7 JSON again. The mapper preserves original records, closed episode boundaries, check-in links, custom options and questionnaire responses. Imported questionnaires are visible in history and JSON/CSV exports; they are not editable as structured questionnaires in this release. Original recall responses are not converted into timestamped food exposures or confirmed days. Reimporting uses stable IDs to avoid duplicates. Never upload personal JSON to GitHub.
