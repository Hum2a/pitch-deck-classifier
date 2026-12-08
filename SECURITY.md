# Security policy

## Supported versions

This repository is a single-maintainer application. Security fixes are applied
on `master`. There are no versioned releases yet.

| Branch  | Supported |
| ------- | --------- |
| master  | Yes       |

## Reporting a vulnerability

Please do not open a public issue for a security report.

Contact Humza Butt through GitHub ([Hum2a](https://github.com/Hum2a)) with:

- a short description of the issue
- the affected path (client, Flask API, or Firebase configuration)
- steps to reproduce, without live secrets or private pitch-deck text

You can expect an acknowledgement when the report is seen. If the issue is
confirmed, a fix will land on `master` before details are discussed in public.

## Handling secrets

The API needs an OpenAI key and a Firebase service-account file. The React app
needs Firebase web config. Keep all of those out of git:

- Put the OpenAI key and credential path in `flask-server/.env`. That directory
  already ignores `.env` and `*-firebase-adminsdk-*.json`.
- Put React values in `client/.env.local`. Create React App already ignores it.
- Never paste keys into issues, pull requests, screenshots, or logs.

`flask-server/.gitignore` lists virtual environments and service-account JSON.
A virtual environment is still present in git history. Do not treat anything
inside it, or any committed credential file, as safe to share. If a Firebase
service account has ever been pushed, revoke that key in the Google Cloud
console and create a new one for local use only.

The Flask process reads `OPENAI_API_KEY` and `FIREBASE_CREDENTIALS_PATH` from
the environment. Do not hard-code replacements for those values.
