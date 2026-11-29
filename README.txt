TT Player Library v1.6.8

Install / host:
- Upload the contents of this folder to the root of a GitHub Pages repository.
- Open the HTTPS Pages address in Safari (iPhone) or Firefox/Chrome (Android/desktop).
- On iPhone: Safari Share > Add to Home Screen.

New in v1.6.8:
- Finnish ranking page includes Download all club logos (ZIP). Load/import the Finnish ranking first. The app downloads only logos where the official club_name matches the nested club name, avoiding known mismatches in the source data.
- Fetch latest ranking now tries the current browser session (cookies included) without saving passwords or access tokens.
- Ranking search lets you select an individual player and add that player to your personal library. Search the loaded ranking by name or club.
- The app still supports importing a saved ranking JSON response when direct retrieval is blocked by authorisation or CORS.

Important:
- The Pingisliitto ranking API may still reject requests from GitHub Pages with HTTP 401 or CORS restrictions. Open Pingisliitto in the same browser and sign in if required, then try Fetch latest ranking. If it fails, use Firefox Network > select published-list request > Copy Response, save as JSON, then import it in Finnish ranking.
- Logo ZIP downloads require the browser to be able to fetch the logo image host. If the host blocks cross-origin downloads, the app reports this; logos may still display online.
- Keep TT_Player_Database.json private. Do not upload your personal database to a public GitHub repository.
- Back up your database before replacing the app files.
