# Client

React UI for [Pitch Deck Classifier](https://github.com/Hum2a/pitch-deck-classifier). Setup, environment variables, and scripts for the whole project are in the [root README](../README.md). Local detail is in [docs/development.md](../docs/development.md).

From this directory:

| Command | Purpose |
| --- | --- |
| `npm start` | Dev server at http://localhost:3000 |
| `npm test` | Jest through Create React App |
| `npm run build` | Production bundle in `build/` |

The dev server talks to the Flask API at `http://localhost:5000`. A production build calls `https://pitch-deck-classifier.onrender.com` (`src/config.js`). Firebase web config comes from `REACT_APP_FIREBASE_*` in `.env.local`.

This app was bootstrapped with Create React App (`react-scripts` 5). Avoid `npm run eject` unless you intend to take over the toolchain permanently.
