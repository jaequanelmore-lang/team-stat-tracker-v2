# Royal Live Oaks Basketball Stats Tracker

## Run it
1. Unzip the folder.
2. Open `index.html` in a browser to use it.
3. To publish it with GitHub Pages, upload `index.html` to the root of a GitHub repository, then enable Pages in the repository's Settings.

## Features
- Editable player roster with jersey numbers
- Live game score and play-by-play
- Individual player stats and season totals
- Player game logs and game box scores
- Team season dashboard and top scorers
- Export season stats to CSV

## Important data note
This starter version saves data in the browser using local storage. Use the same browser and device to keep seeing the same data. It does not yet sync between coaches' phones or computers. Export CSV regularly as a backup.

## Game Film
Open the **Game Film** tab to attach a YouTube/Hudl/Drive link or upload a video clip. Film entries can be tagged to a player, a game, a timestamp, and a play description. YouTube videos may embed in the page; other services open through their own link if embedding is blocked. Uploaded files are stored locally in this browser using IndexedDB, so avoid relying on browser storage as your only archive.

## Version 3 additions
- Shot chart: select a player, choose 2PT/3PT and made/missed, then tap the court to log the shot location.
- Player profiles: player season overview and game-by-game box scores.
- Lineup & minutes: save a starting five, log substitutions, and enter minutes played per game.
- Advanced analytics: FG%, 3P%, FT%, effective FG%, assist-to-turnover ratio, and per-game averages.
- Film-to-play association: choose a recorded play when saving a film entry to associate the clip with that moment.

Minutes can be entered manually per game for accuracy. The substitution log is a record of changes and does not automatically calculate minutes. This browser-based version still stores its stats locally on the device/browser; it does not provide multi-device team syncing.


## Version 4: Film Stat Review
- Added a Film Stat Review tab for uploaded local videos.
- Select an uploaded video, pause at a play, capture its timestamp, choose the player and event, and approve it into the selected game's normal play-by-play/stat totals.
- This is a human-approved review workflow, not automatic AI detection. The website currently has no computer-vision model or server connection to identify players/actions from footage.
- Hudl/YouTube links can be stored in Game Film, but private/hosted links may need an exported video file for local review.
- Uploaded videos and stats remain in this browser; there is no cloud sync.

## What is needed for true automatic analysis
A separately hosted video-processing backend, secure video storage, player/jersey tracking, basketball event-detection models, and a review/approval API are required. Do not put private API keys in this static HTML file.
