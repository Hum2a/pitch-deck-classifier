# HTTP API

Base URL in development: `http://localhost:5000`.

The production client (`npm run build`) calls `https://pitch-deck-classifier.onrender.com`. CORS on the server allows `http://localhost:3000` only.

Requests and responses are JSON unless noted. File bodies are not accepted. Send `{ "filename": "deck.pdf" }` and let the server read Storage or the local `uploads/` folder.

## Analysis

| Method | Path | Body | Behaviour |
| --- | --- | --- | --- |
| `POST` | `/api/analyze` | `{ "filename" }` | Reads `./uploads/<filename>` on the server disk. Returns `Overview` and `DetailedAnalysis`. Uploads the detailed analysis to `analyses/`. |
| `POST` | `/api/analyze-firebase` | `{ "filename" }` | Downloads `uploads/<filename>` from Storage, writes overview, analysis, and full response JSON locally and to Storage. Returns the three filenames. |
| `POST` | `/api/round_two_analysis` | `{ "filename" }` | Downloads `successful_pitchdecks/<filename>`, scores Round 2, saves `*_r2_analysis.json` and `*_r2_response.json` locally and under `r2_analysis/` and `r2_responses/`. |
| `POST` | `/api/copy_successful_pitchdecks` | — | Copies files from the local `uploads/` directory into `r1_successful_pitchdecks/`. |

`/api/analyze` passes the overview dict into a regex parser that expects a plain-text "Geography:" block. The overview helper already returns parsed JSON, so this route can throw and respond with 500. The UI path is `/api/analyze-firebase`, which stores the overview object as returned.

## Round 1 files

List routes return the names in the matching local directory. Item routes read or delete that local file. They do not delete the Storage object.

| Method | Path |
| --- | --- |
| `GET` | `/api/local-uploads` |
| `GET` | `/uploads/<filename>` (sends the local file) |
| `GET`, `DELETE` | `/api/analyses`, `/api/analyses/<filename>` |
| `GET`, `DELETE` | `/api/overviews`, `/api/overviews/<filename>` |
| `GET`, `DELETE` | `/api/responses`, `/api/responses/<filename>` |
| `DELETE` | `/api/uploads` (every local upload) |
| `DELETE` | `/api/delete/<filename>` (local upload; registered twice, same behaviour) |

## Round 2 files

| Method | Path |
| --- | --- |
| `GET` | `/api/successful_pitchdecks` |
| `GET`, `DELETE` | `/api/r2_analyses`, and `GET`/`DELETE` `/api/r2_analyses/<filename>` |
| `GET`, `DELETE` | `/api/r2_responses`, and `GET`/`DELETE` `/api/r2_responses/<filename>` |

`DELETE` on the collection routes removes every file in that local folder. `DELETE` on a filename removes one local file. A missing file returns 404.

## Sync

`GET /api/sync_check` lists local and Storage names for `overviews`, `analyses`, and `responses`, plus the symmetric difference. It returns 500 when Storage cannot be listed.

## Errors

Handlers return `{ "error": "<message>" }` with status 400 (missing filename), 404 (missing file or failed download), or 500 (extraction, OpenAI, parse, or save failure). The message can include exception text. Do not rely on it as a stable error code.
