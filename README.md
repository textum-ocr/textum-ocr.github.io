# Textum documentation hosting

This repository publishes [Textum’s documentation](https://textum-ocr.github.io/).

Edit the Markdown, screenshots, MkDocs configuration, and dependencies in
[textum-ocr/app/documentation](https://github.com/textum-ocr/app/tree/main/documentation).

The deployment workflow receives an app commit SHA, checks out that commit from
the app repository, builds the site, and deploys a GitHub Pages artifact.
Documentation changes merged into the app’s `main` branch trigger deployment
through the organization’s GitHub App.

To redeploy manually, run **Deploy Documentation** in this repository’s Actions
tab with the full SHA of an app commit on `main`.
