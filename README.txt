INS Revision - offline phone app
================================

OPTION A: real home-screen app (iPhone or Android, works fully offline)
1. Make a new public GitHub repository, e.g. "ins-revision".
2. Upload all six files from this zip to it (index.html, manifest.webmanifest,
   sw.js, icon-192.png, icon-512.png, apple-touch-icon.png).
3. Settings > Pages > Source: "Deploy from a branch", branch "main", folder "/ (root)". Save.
4. After a minute, open https://YOUR-USERNAME.github.io/ins-revision/ on your phone
   (needs internet this once).
   - iPhone (Safari): Share button > Add to Home Screen.
   - Android (Chrome): menu > Add to Home screen / Install app.
5. Open it once from the new icon. From then on it works with no connection,
   and your scores are saved on the phone.

OPTION B: just the file (Android)
Copy index.html to the phone and open it with Chrome (or a file manager that
opens it in Chrome). Everything works offline. On iPhone, the Files app preview
does not run the quiz buttons, so use Option A.
