# Label Coding Template Checker

Copyright 2026 BIG COMPLEX MACHINE LTD

Licensed under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

A factory QA tool for label and pack-coding checks. An administrator creates
a template once — product code, a reference label / pack-coding photo, framed
check areas, and pass/fail criteria (text, date, time, batch code, barcode).
Colleagues then use the same template to photograph a pack, read each framed
area on the device, and get a clear PASS / FAIL / CHECK BY EYE verdict per
area. Results can be sent by email or WhatsApp, copied, or downloaded as CSV.

## Operative workflow

1. Select the product. A new check starts with the administrator's most
   recently saved template already selected — on a fresh install that is
   the built-in Demo Example (a fictional product, EXAMPLE Frozen
   Garden Peas 500g: twelve frames — 4 pack coding, 7 case label,
   1 pack barcode — on generated reference images). Picking another
   product still wins.
2. Enter the check date and time.
3. Fill in the run fields the template requires — batch number, production
   date, freezing date, packing date.
4. Photograph each category in template order: coding, label, barcode, plus
   any custom "other" category (e.g. outer case). The administrator uploads
   one reference photo per category and frames the check areas on it —
   frames drag to move and resize by their corner/edge handles. In Edit
   template a different photo can be sent in from the phone at any time
   ("Send a different photo from phone", e.g. one received by WhatsApp;
   the frames stay where they are, ready to check against the new photo),
   the reference photo zooms like a check photo (pinch or the − / +
   buttons, up to 400%, frames zooming with it over the same print), and
   "Adjust photo to grid lines" moves and resizes the photo itself under
   the frames until the pack lines up with the camera grid (below) —
   every frame moves with the photo, so lining up once here puts the
   frames in the right place when the operator lines the pack up on the
   same lines in the camera, instead of moving every frame. On a dense
   label, one frame can be shown on its own — the rest hidden — while it
   is moved and resized, by the administrator and by the operator alike.
   On the pack-coding and label check photos the frame menu defaults to
   a full row of its own, in smaller type that wraps so every word
   shows: "All N frames (show only), tap Prev or Next to select, move
   and resize individual frame", with Prev and Next on the row below
   it. Every frame is shown, but touching one selects and moves
   nothing — one finger scrolls the page (or pans the photo once
   zoomed in). Two fingers pinch to zoom, and the frames zoom
   with the photo, staying on the same print; zooming alone changes
   nothing that is read. To adjust a frame, pick it in the menu
   ("Only …") or step with Prev / Next — then one finger drags it, and
   its handles or the Width / Height buttons set that one frame's size
   on its own. After taking a check photo, the
   "Auto-straighten + snap frames to print" pill sits directly under
   the photo, in smaller type on one line, with "Undo auto-align"
   beside it on the same row when there is something to undo: one tap
   reads the whole photo once with the Reader DB,
   turns it level by the tilt of the printed lines and pulls each
   frame onto the nearest line of print (barcode frames stay put;
   Undo puts frames and rotation back, and after a verdict it forces
   a Recheck like any frame move). Edit template has the same snap
   for the reference photo ("Snap frames to print (OCR)", kept only
   on Save template). It straightens tilt and repositions frames; it
   does not un-warp perspective, and it never runs silently before
   a verdict. Every control hugs the photo in one cluster —
   Auto-straighten and Undo, then "Move photo only (frames stay
   put)" and "Group frames and move together" (below), the frame
   menu, Prev / Next, the Width / Height buttons and the rotation
   controls — and all the
   small-print explanation sits below that cluster, folded into
   collapsibles ("Frame guide — N. …", "Frame help", "How
   auto-straighten works", and the per-photo frame-guides list above
   the photo); only the auto-align result line stays visible,
   because it is the result. That matters when an old inspection
   report is opened again: the label may sit at a different scale or
   offset and auto-snap may not land the frames, so picking a frame
   by hand stays one glance and one tap from the photo. When every
   frame is off together — an old report at a different scale, or
   the print shifted — two buttons sit under the photo in that
   cluster. "Move photo only (frames stay put)" drags (one finger)
   and resizes (two-finger pinch, or the − / + buttons) the photo
   itself underneath the frames, so one drag lines every frame up
   at once; Done keeps it, and "Cancel — photo back" puts the
   photo back untouched. "Group frames and move together" groups
   frames by tapping them (a ✓ on each grouped frame and a count of
   how many are grouped, with "Select all frames" and "Clear
   group"), then dragging any grouped frame moves the whole group
   together, keeping their places relative to each other; "Undo move"
   puts every frame back where it was before grouping, and
   Done finishes. Both work on the check photo, on the verdict
   adjust-and-recheck photo and in Edit template, and their help
   sits in "Frame help" below the controls.
5. The app checks every input against the frames and gives a PASS / FAIL /
   CHECK BY EYE verdict. The operator signs on the phone; the app generates
   a signed PDF report on the device and drafts the output: send the PDF by
   WhatsApp or email via the share sheet, download it, or send the evidence
   image / text draft. The report text is printed once: heading details,
   then the results grouped under Coding, Label and Barcode (a separator
   line and heading per group, each line "item - reading - PASS / FAIL"),
   then an Appendix with every check photo complete and uncropped, caption
   below it and nothing drawn over it — the electronic version of the
   physical bag print cut out and stuck on the paper report — and the
   signature block (signature, signer, signing date/time) closing the
   report with nothing below it.

## Dot-matrix (CIJ inkjet) pack coding

CIJ inkjet coding — best-before dates, batch codes and pack times
printed as separate ink dots rather than solid strokes — is read
too. The raw crop is always read first, so solid print is
untouched. Only when that does not pass and the crop actually
looks like dot-matrix print (or the raw reading came back empty)
does the app preprocess the crop before reading it again: an Otsu
threshold separates ink from paper, dilation merges the
neighbouring ink dots into solid strokes, the result is upscaled
(and squeezed slightly horizontally, because dot-matrix
characters are wide-spaced) and read as a single line, with a
character whitelist for the frame's type (dates, times and batch
codes). Several strengths are tried in turn, each judged by the
normal PASS / FAIL / CHECK BY EYE logic, stopping at the first
PASS; a reading won this way carries the note "Read with
dot-matrix enhancement (ink dots merged before reading)" — the
dot-matrix reading is never silent.

Separators get their own attempts. A slash or colon is only a few
sparse dots, and the stronger dilation above can merge it into the
neighbouring digits until it vanishes — the date then reads as
digits alone ("31082027"). So after the first few strengths, if
nothing has passed yet, the app also tries separator attempts:
light dilation with radii taken from the ink-dot diameter itself,
taller than wide so a diagonal slash (or a colon's two dots) joins
up vertically without reaching sideways into the digits, and a
small shear each way to stand slanted CIJ print upright so the
separator reads as its own stroke. That reads the date in full,
slashes included. The safeguard stays: if the digits match but no
attempt can actually read the separators, the verdict is CHECK BY
EYE — a separator is never invented to make a PASS.

Framing and glare get their own handling too. A wide frame, or one
that catches the neighbouring line's dot tops, can stop the date
reading even when the print is clear, so attempts also run on the
isolated main line — the line the frame is centred on, with wide
margins and the neighbouring line trimmed away. Dot coding on a
can bottom sits on curved, reflective metal where one global
threshold loses the dots to glare, so a local-mean threshold is
tried as well, with oversized non-dot ink (can rim, glare edges)
dropped; a heading printed on the same line ("BBE DEC 2027") is
recognised even when reading drops the spaces. Where glare has
washed the dots out until only a fragment reads, the verdict is
CHECK BY EYE — reframe closer with less glare, or confirm by eye —
never a PASS the print did not earn.

## Finding a template (search and drop-down list)

With more templates than fit on one screen, both places templates are
picked have a "Search templates" box. On the Templates tab it filters
the template cards as you type, and the "Jump to a template"
drop-down list beside it scrolls straight to the chosen card and
highlights it. In step 1 of a check, the same search sits above the
"Select the product" drop-down list and filters its options; typing
never changes the product by itself — the product already selected
stays in the list until another one is picked. The search matches
the product code, product name, frame labels and fixed values such
as the barcode number; every word typed must match, in any order,
ignoring case, accents and punctuation, and an exact product code
comes first. "Clear" empties the search and brings the full list
back.

## Camera grid

Settings → Camera grid can switch photo-taking to a camera inside the
app (a web app cannot draw a grid over the phone's own camera app; the
phone camera stays the default). The viewfinder shows three lines: a
left edge line 5% in from the left, a right edge line 5% in from the
right, and a baseline / bottom edge line 5% up from the bottom. Line
the pack up between the edge lines with its bottom on the baseline,
then take the photo — the same lines "Adjust photo to grid lines"
shows in Edit template. Photos can be landscape (the default, a wide
4:3 frame, phone turned sideways) or portrait (a tall 3:4 frame),
chosen in Settings or in the camera itself; the choice is kept on the
device, and the grid is the same 5% lines either way. "Take photo" is
one long pill across the middle of the camera screen, with "Use system
camera app" underneath it for the phone's own camera (no grid) — that
is also the fallback if the in-app camera cannot open.

## Settings

Settings holds five things only:

- **Admin lock** — see below.
- **Pre-fill** — name and job title, filled into a new check's "Your
  name" as "Name, Job title" (and into the skip confirmation).
- **Interface language** — Traditional Chinese, Simplified Chinese,
  Polish, Ukrainian and Urdu are built into the app and work offline,
  with no signal (Urdu reads right-to-left). Other languages use
  Google Translate as a fallback and need signal; with no signal the
  choice is saved on the device and applied when signal returns.
  Product codes, dates and numbers stay as printed in every language.
- **Camera grid** — the in-app camera grid and photo orientation,
  above.
- **Interface colour** — Original (Pantone 116 C yellow, warm cream
  tiles, black), Britain (white with black, deep navy and deep red),
  Monochrome (white ground, black text, grey lines and grey small
  text) and Dark (dark ground, cream text, yellow buttons). Verdict
  chips and frame colours keep their pass/fail colours in every theme.

Settings are kept on the device and ride along in the work-records
backup `.zip`. The Reader DB and template import/export live in the
DB I/E tab, not in Settings.

## DB I/E (database import / export)

Everything moves between phones as a file, from the DB I/E tab.
It is laid out in three groups, six numbered items, in this
order:

**Import**

1. **Import a DB .zip (User Settings DB / Templates DB)** — one
   picker for both DB .zip files; the app works out which it is
   and imports it to the right place. A User Settings DB
   (`LCC_User..._DB_...`) brings settings plus completed and
   unfinished checks (checks already on record are skipped); a
   Templates DB (`LCC_template_DB_...`) brings all templates
   with their reference photos (a product code already here is
   updated). A Reader DB .zip picked here is recognised too —
   its own card is 5 below. Beside it, **Import a template
   .json** imports one product's template file, reference
   photos included.

**Backup and export**

2. **Backup and export User Settings DB (.zip)** — your
   settings (pre-fill, language, camera grid, interface
   colour, user UUID and Reader DB version record — not the
   admin password) plus completed and unfinished checks on
   this device, packed as one .zip (JSON + CSV + evidence
   photos). This is the User Settings DB file that 1 imports
   back. No password.
3. **Backup and export ALL templates in 1 file (.zip)** —
   administrator only: all templates with reference photos
   and a manifest in one .zip, the Templates DB file that 1
   imports back. The admin password must be re-entered to
   export, even if Admin mode is already unlocked.
4. **Export template of only 1 product (.json)** — search,
   pick the one product from the drop-down list, and change
   the file name if you like (`.template.json` is always the
   ending). Its reference photos ride inside the .json, so
   the one file is the whole standard.

**Reader DB and app package**

5. **Reader DB (offline OCR)** — the Tesseract.js reader:
   import a Reader DB .zip package, renew it online, or make
   a Reader DB .zip to share by WhatsApp to phones without
   signal.
6. **GitHub public app package** — this package: download
   the Apache 2.0 `LICENSE`, `NOTICE` and `README.md` that
   sit beside `index.html`.

## Admin password (v1)

Template editing sits behind a simple admin password, set by the admin on
first run and stored only as a salted hash in that device's on-device
database (IndexedDB, below) — never in this repository. It is a gate against accidental edits, not real
security on a public app. Operators, QA and production staff do not log in;
they enter their name or initials on each check for traceability. Real
accounts are deferred to a later version.

## Design: A2UI-style declarative templates

A template is one declarative JSON document — product, regions with
normalised coordinates, and check criteria — rendered by a generic renderer.
No iframe, no WebView, usable on old phones and poor connectivity. Templates
are portable files: download a `.template.json` (the Demo Example included),
send it to a colleague, import it on their phone — the reference photos are
embedded in the file, so the frames and the photos they sit on travel
together, and importing restores both. Older template files without
embedded photos still import. The app shows the payload size of every
template.

## Running as a static app (GitHub Pages)

The client is self-contained. With no server it keeps everything on the
device in IndexedDB — templates (reference photos included), completed and
unfinished checks, settings and the admin password record — and works from
template files, so it can be hosted on GitHub Pages as a public app.
IndexedDB has room for the photos; the browser's local storage (about
5 MB) did not, and templates and settings could silently fail to save and
be gone on the next visit. Anything an older version left in local storage
is moved into IndexedDB on first load, never thrown away, and if a save
ever cannot be kept the app now says so on screen instead of claiming
success. This folder is that package, ready to publish as-is:

- `index.html` — the whole app as one file (CSS, JS, the BCM LCC logo and
  the example photos inlined; generated from the client build —
  regenerate, don't hand-edit). The BCM LCC logo sits in the app's title
  bar and doubles as the browser / home-screen icon.
- `LICENSE` and `NOTICE` — Apache License 2.0, copyright BIG COMPLEX
  MACHINE LTD. Keep them beside `index.html` at the repository root.
- `README.md` — this file.

1. Publish this folder to a GitHub Pages branch or `docs/` folder.
2. First use needs the Reader DB (the Tesseract.js OCR engine, about
   11 MB) installed once, by either route: download/renew online from
   the CDN while there is signal, or import a Reader DB `.zip` package
   with no signal at all — sent by WhatsApp as a document, saved to
   Files (iPhone) or picked from the WhatsApp folder (Android), then
   "Import DB (.zip)" in the DB I/E tab (the Reader DB card lives
   there too). The package carries
   `version.json` (version number + release date/time); the tile shows
   the version, release date/time and import time. A connected phone
   can make a package `.zip` to share onwards ("Make a Reader DB
   .zip to share"). The same "Import DB (.zip)" also restores a
   template DB `.zip` (`LCC_template_DB_...`, templates with reference
   photos; an existing product code is updated) and a work records
   backup `.zip` (`LCC_User..._DB_...`, completed and unfinished
   checks; ones already on record are skipped) — the app tells the
   three apart by their contents.
   After that, reading and checking run on the device and photos never
   leave it.
3. The Demo Example on the Templates view is a demo only — a wholly
   fictional product (EXAMPLE Frozen Garden Peas 500g; twelve frames
   on generated pack-coding, case label and pack barcode reference
   images, with fictional batch, dates and barcodes that still
   decode), used as the default template until a template of your
   own is saved; the built-in copy is session-only, never saved or
   shared.

Barcode areas are read on the device: the browser's built-in
BarcodeDetector where available (Chrome on Android), otherwise a bundled
ZXing decoder (@zxing/library) — so barcodes read on iPhone too, offline.
Manual entry remains as fallback.

## Modifications

Per Apache License 2.0 §4(b), modified files must carry prominent notices
stating that they were changed. Keep the copyright and licence header at the
top of each source file and add a `Modified:` line describing the change.
