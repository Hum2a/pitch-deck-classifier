# Deployment

The client and the API are separate deployables. There is no Dockerfile and no GitHub Actions workflow in this repository. An earlier Docker experiment was removed on 14 November 2024.

## API

`flask-server/requirements.txt` includes `gunicorn`. The process must listen on `0.0.0.0` and the platform port:

```bash
gunicorn --bind 0.0.0.0:$PORT app:app
```

`python app.py` does the same bind using `PORT`, defaulting to 5000, which is what local development uses.

On Render (or any host with an ephemeral disk):

- Root directory: `flask-server`
- Build: `pip install -r requirements.txt`
- Start: the gunicorn command above
- Set `OPENAI_API_KEY`, `FIREBASE_CREDENTIALS_PATH`, and `FIREBASE_STORAGE_BUCKET` in the host's environment. Upload the service-account JSON through the host's secret file mechanism. Do not commit it to make the path exist.
- Local folders (`analyses`, `overviews`, `responses`, and the Round 2 folders) are created on boot and wiped on restart. Persisted results are the objects written to Firebase Storage.

`client/src/config.js` calls `https://pitch-deck-classifier.onrender.com` when the React app is built with `NODE_ENV=production`. Point that host at this Flask app, or change `config.js`, before shipping a production client. A request to the site root of a Flask-only service will 404; the UI is not served by `app.py`.

Flask-CORS currently allows only `http://localhost:3000`. A hosted website on another origin cannot call the API until that origin list is updated in `app.py`.

## Client

```bash
cd client
npm ci
npm run build
```

Serve `client/build` as a static site (Render static site, Firebase Hosting, or any static host). The production bundle embeds `REACT_APP_FIREBASE_*` at build time, so set those variables in the build environment before `npm run build`.

Client-side routes are `/` and `/round2`. The static host needs a fallback to `index.html` so a refresh on `/round2` works.

## Firebase

1. Create a Storage bucket and a web app.
2. Put the web config in the client's build environment.
3. Create a service account with access to that bucket and give the API its JSON key.
4. If browser uploads fail CORS checks, apply the repository `cors.json` to the bucket. That file allows every origin (`*`), every listed method, and the `Content-Type` and `Authorization` response headers. Tighten `origin` before using it on a bucket that holds private decks.

Storage prefixes the app reads and writes:

| Prefix | Role |
| --- | --- |
| `uploads/` | Pitch deck PDFs from the home page |
| `analyses/`, `overviews/`, `responses/` | Round 1 JSON |
| `successful_pitchdecks/` | PDFs Round 2 downloads |
| `r2_analysis/`, `r2_responses/` | Round 2 JSON |

## Health

There is no dedicated health route. `GET /api/local-uploads` returns the local upload directory listing and is a cheap way to see that the process is up. It does not prove that OpenAI or Firebase credentials work. `GET /api/sync_check` talks to the bucket and will fail closed if credentials are wrong.
