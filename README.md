# Cricket Stats

A Flask cricket scores and statistics demo with CricAPI integration and sample data in parts of the frontend.

**Tech stack:** Python, Flask, Requests, Jinja, HTML/CSS and JavaScript.

## Run locally

```sh
git clone https://github.com/abinaavk/cricket.git
cd cricket
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
# Set CRICAPI_KEY privately in the environment; app.py does not load .env.
python app.py
```

Open `http://127.0.0.1:5500`. `.env.example` documents the required API key variable; configure it through your shell or host's private environment settings. Without a valid key, live provider calls will fail. Never paste a real key into `app.py`.

## Status

TODO: Owner to confirm active / finished / archived. This is a demo with sample data; real-time updates and full production integration are not verified. TODO: replace contributor placeholders, confirm live-data coverage and document provider limits.

## Credential rotation

A CricAPI credential was committed in `app.py`. Rotate it with the provider. The cleanup reads `CRICAPI_KEY` from the environment; old Git history retains the previous value.

## Reuse

TODO: Confirm reuse intent and choose a license. Previous notes described educational/personal use without granting a reusable software license.
