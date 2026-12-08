# Contributing

Thanks for helping improve Pitch Deck Classifier. The project is maintained by Humza Butt ([Hum2a](https://github.com/Hum2a)).

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Before you start

1. Read the [README](README.md) and get both apps running locally. Details are in [docs/development.md](docs/development.md).
2. Look through [open issues](https://github.com/Hum2a/pitch-deck-classifier/issues).
3. For anything that changes scoring, storage layout, or public API shape, open an issue first so the approach can be agreed.

## Making a change

1. Fork [Hum2a/pitch-deck-classifier](https://github.com/Hum2a/pitch-deck-classifier) and create a branch from `master`.
2. Keep the change focused. Do not commit `client/node_modules`, `flask-server/venv`, `.env` files, or Firebase service-account JSON.
3. Match the style already in the file you touch. [`.editorconfig`](.editorconfig) sets spaces (2 for most files, 4 for Python) and LF line endings.
4. Update the README or `docs/` when setup, routes, or scoring behaviour changes.
5. Add an entry under `Unreleased` in [CHANGELOG.md](CHANGELOG.md).

## Checks

There is no continuous integration workflow in this repository. Before you open a pull request, run what your change can affect:

```bash
# from client/
npm test -- --watchAll=false

# from flask-server/, with the virtual environment activated
python -m py_compile app.py
```

`npm test` runs the Create React App smoke test in `client/src/App.test.js`. The Flask app has no automated test suite. Exercise upload and analysis by hand when you change those paths, using a PDF you are allowed to share with the OpenAI API.

## Pull requests

Use the pull request template. Describe what changed, how you tested it, and any environment variable or Firebase path a reviewer must know about. Do not include secrets.

CODEOWNERS requests review from `@Hum2a`.

## Reporting bugs and requesting features

Use the templates in `.github/ISSUE_TEMPLATE`. Security issues go through [SECURITY.md](SECURITY.md), not the public tracker.
