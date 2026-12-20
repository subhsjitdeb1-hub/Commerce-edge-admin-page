Commerce Edge Admin

What this is
------------
A phone-first admin portal (index.html) and student portal (student.html)
for a Classes 8-12 coaching operation: students and batches, attendance,
lesson notes and MCQ tests, exam marks, fees and pending dues.

Data and sync
-------------
Records live in a Google Sheet and are loaded/saved through a Google
Apps Script web app backend. The pages are not offline record systems:
changes are sent to the backend when you save, and the admin portal
refreshes from the sheet after each save. If a save fails, the change is
rolled back on screen and you are told it was not saved.

Sign-in
-------
The admin key (admin portal) and student ID + PIN (student portal) are
checked by the backend. After a successful sign-in they are kept only in
sessionStorage for the current browser tab/session, so closing the tab
or tapping Lock / Sign Out signs you out. They are not stored in
localStorage. Anyone with access to an unlocked, signed-in tab can use
the portal, so lock it on shared devices.

Backup
------
Sync & Backup -> Download JSON Backup exports the currently loaded data
as JSON. The export contains student names and phone numbers, so keep it
private. PINs are excluded from the export. There is no restore/import
button yet; the backup is a record, not one-tap recovery.

Hosting / PWA
-------------
Host these files together on an HTTPS static host (e.g. GitHub Pages).
index.html and student.html link the web app manifest and register
sw.js, which caches only the same-origin app shell (HTML is
network-first) and never caches backend/API responses. Opening the
files directly from disk still works for the pages themselves, but PWA
install and service-worker caching need HTTPS hosting.

Known backend follow-ups (Apps Script, not in this repo)
--------------------------------------------------------
- Issue expiring session tokens instead of accepting the raw admin key /
  PIN on every request, and rotate the admin key.
- Hash student PINs server-side and rate-limit login attempts.
- Confirm MCQ correct answers are stripped from student payloads.
- Enforce uniqueness (student IDs, fee period per student) server-side.
- There is no delete for students/notes/tests/marks/fees yet; adding one
  needs backend support (soft-delete/archive) before the UI can offer it.
