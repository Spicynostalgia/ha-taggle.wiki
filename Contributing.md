# Contributing

Thanks for helping. The most valuable contribution right now is a **[compatibility report](Reporting-Compatibility)**. You don't need to write any code.

The official rules are in [CONTRIBUTING.md](https://github.com/Spicynostalgia/ha-taggle/blob/main/CONTRIBUTING.md). This page is a friendly summary.

## Ways to help

- [ ] **Report your meter**, working or not ([how](Reporting-Compatibility))
- [ ] **Add your council** to the "reported working" list (pull request to the README)
- [ ] **Improve this wiki**: fix unclear steps, add photos (IDs blurred)
- [ ] **Fix bugs** in the receiver or card
- [ ] **Test the card** in different themes, phone widths and languages

## Scope: what fits and what doesn't

| Welcome | Not accepted |
| --- | --- |
| Better reception of supported Taggle meters | Decrypting or key-searching encrypted meters |
| Home Assistant integration improvements | Council portal scraping or logins |
| Card improvements | Unrelated radio decoders |
| Docs, tests, synthetic test data | Real meter IDs, recordings, captures or private logs |

## Development setup

You'll need Python 3.11–3.13 and Node.js (for the card tests).

```sh
git clone https://github.com/Spicynostalgia/ha-taggle.git
cd ha-taggle
python3 -m venv .venv
. .venv/bin/activate
pip install -e '.[dev]'
```

## Before you submit

```sh
ruff check .
pytest -q
node --test tests/card.test.cjs
python scripts/check_release.py
```

All four must pass.

- **Card changes:** edit `card/taggle-card.js`, then copy it to `dist/taggle-card.js`. The two must be identical. Test light and dark themes, narrow widths, missing or renamed entities, and keyboard access.
- **Test data:** generate fake signals with `tests/synthetic.py`. **Never** commit real frames or IDs.
- **Containers:** build `docker/Dockerfile` (from the repo root) and `addon/Dockerfile` (from `addon/`).
- **Screenshots:** `CHROME=/path/to/chromium python3 scripts/screenshots.py` regenerates the card images from fictional data.

## Pull requests

Explain what changed, any compatibility effects, and how you tested it. Contributions are under the project's MIT licence.

## Editing this wiki

The wiki is a set of Markdown files. Page names use hyphens (`Getting-Started.md`). Link pages with `[text](Page-Name)`. Use fictional IDs like `123456` everywhere. GitHub explains [how wikis work](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis) and the [callout syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) (`> [!TIP]`) used here.

## Further reading

- [CONTRIBUTING.md](https://github.com/Spicynostalgia/ha-taggle/blob/main/CONTRIBUTING.md)
- [ha-taggle README: development](https://github.com/Spicynostalgia/ha-taggle/blob/main/README.md#development)
- [HACS: plugin (dashboard) publishing requirements](https://hacs.dev/docs/publish/plugin/)
- [Home Assistant developer docs: app configuration](https://developers.home-assistant.io/docs/apps/configuration/)
- [GitHub Docs: about wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
