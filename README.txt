TT Player Library v1.6.3

Install / host:
- Upload the contents of this folder to the root of a GitHub Pages repository.
- Open the HTTPS Pages address in Safari (iPhone) or Chrome (Android).
- On iPhone: Safari Share > Add to Home Screen.

New in v1.6.3:
- Finnish ranking imports now fill birth year from birth_date when the profile's year is blank.
- Existing manually entered birth years are preserved during ranking updates.
- Player profiles and the Club directory can display a saved club logo.
- Find club logo online opens an image search for the entered club. Choose/download a suitable image from the search, then use Choose logo image in the app to save it.
- Logos are resized/compressed and stored in the player database, so they remain available offline.

Important:
- Pingisliitto's ranking API may require browser authorisation. If Fetch latest ranking returns HTTP 401, import the JSON response saved from Firefox Network tools.
- Keep TT_Player_Database.json private. Do not upload your personal database to a public GitHub repository.
- Back up your database before replacing the app files.
