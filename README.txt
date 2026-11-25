TT PLAYER LIBRARY v1.6.1 — PWA PACKAGE

FILES
- index.html                 The app itself
- manifest.webmanifest       Installable-app details and display settings
- sw.js                      Offline service worker
- icons/                     App icons for iPhone and Android

IMPORTANT
A Progressive Web App must be served from an HTTPS website (or localhost).
Opening index.html directly from Files or a computer folder will not enable PWA
installation or service-worker offline support.

FREE HOSTING OPTION: GITHUB PAGES
1. On a computer or phone, create/sign in to a free GitHub account at github.com.
2. Create a new repository. A name such as tt-player-library is suitable.
3. Set it to Public, then create the repository.
4. Choose Add file > Upload files.
5. Unzip this package. Upload the CONTENTS of the folder (index.html,
   manifest.webmanifest, sw.js, and the icons folder). Do not upload the ZIP
   itself. Keep index.html at the top level of the repository.
6. Commit the uploaded files.
7. Open the repository's Settings > Pages.
8. Under Build and deployment, choose Deploy from a branch.
9. Select branch main and folder /(root), then Save.
10. Wait a minute or two. GitHub will show a Pages address, normally like:
    https://YOUR-USERNAME.github.io/tt-player-library/
11. Open that address in Safari on your iPhone. Wait for the app to load once.
12. In Safari tap Share (square with upward arrow) > Add to Home Screen.
    If offered, leave Open as Web App enabled, then tap Add.
13. Open TT Player Library from the new Home Screen icon. Visit the hosted
    address again whenever you want to check for an updated app version.

ANDROID
Open the HTTPS app address in Chrome. Use the browser menu and choose
Install app or Add to Home screen (wording varies by device).

COST AND PRIVACY
GitHub Pages is free for public repositories. The source app files are publicly
accessible in a public repository. Do NOT upload TT_Player_Database.json or
player backups to the repository. Keep the database file privately on your
phone/computer and in your own backup location. The PWA code does not send your
player database to GitHub Pages; the hosting service serves the app files.

DATABASE
The app's portable database filename is TT_Player_Database.json. Continue to
use the app's database open/save and JSON backup/restore features. Keep a copy
before updating or changing devices.

UPDATING THE APP
When a new app version is supplied, replace index.html and sw.js in the GitHub
repository (and replace any changed manifest/icons), then commit the changes.
The service worker cache name must be changed for each release so installed
copies refresh cleanly. Keep the app URL/repository the same; this does not
change the separate JSON database file.

TROUBLESHOOTING
- If installation is not offered, confirm that you opened the HTTPS Pages URL
  in Safari (not the local HTML file or an in-app preview).
- Load the page online once before testing offline.
- If the old version remains visible after an update, close the app fully,
  reopen it while online, and refresh the page.
- If Pages shows a 404, confirm index.html is in the repository root and that
  Settings > Pages is configured for main /(root).
