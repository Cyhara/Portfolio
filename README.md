# Portfolio

The portfolio uses Flask to serve the Jinja HTML templates, with CSS and
JavaScript assets in `static/`. The page is divided into reusable section
templates in `templates/`.

Run locally with Python 3:

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:8080.