Visual Poetry — Portfolio Website

A minimal portfolio site with a crafted frontend (HTML/CSS/JS) inspired by the provided design and a Python Flask backend using SQLite. Built to run inside a `venv`.

**Architecture**
- **Frontend**: templates/index.html, static/css/style.css, static/js/main.js
- **Backend**: app.py (Flask) with a small SQLite database at data/app.db
- **Setup**: setup_venv.bat (Windows) to create a virtual environment and install dependencies

**Run (Windows)**
1. Create and activate venv:
   - `python -m venv venv`
   - `venv\\Scripts\\activate`
2. Install dependencies:
   - `pip install -r requirements.txt`
3. Run the app:
   - `python app.py`

**Files of interest**
- templates/index.html
- static/css/style.css
- static/js/main.js
- app.py

**Hero image**
- Replace `static/images/hero.svg` with your actual hero image (JPG/PNG). The template uses `/static/images/hero.svg` by default.

**Notes / Review**
- The frontend follows the visual language of the supplied image: large display typography, high contrast black/white, and yellow accent. It's responsive but intentionally minimal.
- Backend uses SQLite for portability; contact messages are saved to data/app.db.
- Next improvements: add authentication for an admin view, pagination for projects, image optimization, and deploy instructions (Gunicorn + reverse proxy).
