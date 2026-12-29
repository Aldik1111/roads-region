# Roads Region

**English** | [Русский](README.ru.md)

A web app that takes a road defect from the first photo to an accepted repair. Dispatchers plan inspection routes, inspectors record defects with photos and GPS, and contractors submit repairs that only an inspector can accept.

**[Live demo](https://roads.92-5-42-152.sslip.io/)**: pick a role and sign in, the credentials are filled in. The interface is in Russian and all data is for demonstration only.

![Dispatcher dashboard: defect list, map and defect card](app/docs/screenshots/dispatcher-desktop.png)

## What it does

- **Dispatcher:** builds routes on a map, assigns inspectors and contractors, tracks deadlines and links duplicate reports.
- **Inspector:** records a GPS track, reports defects with photos, and accepts a repair or returns it for rework.
- **Contractor:** sees only their own assignments, starts work and submits a photo report.

| Inspector on a phone | Contractor dashboard |
|---|---|
| <img src="app/docs/screenshots/inspector-mobile-survey.png" alt="Inspector survey screen on a phone" width="240"> | <img src="app/docs/screenshots/contractor-desktop.png" alt="Contractor dashboard with assigned defects" width="560"> |

## Engineering highlights

- Role checks run on the server, so contractors cannot open each other's defects or photos.
- Repeated requests do not create duplicate defects, even if the connection drops after the server has saved the data.
- Version checks prevent two people from silently overwriting each other's changes.
- Defect drafts and photos are kept on the device and sent when the connection returns.
- API tests cover the repair cycle, permissions, version conflicts and photo validation.

## Stack

Python, FastAPI, SQLAlchemy, SQLite · React, TypeScript, Vite, Leaflet · pytest

## Run locally

Requires Python 3.12+ and Node.js 22+. Commands are for Windows PowerShell.

```powershell
cd app
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
cd frontend
npm ci
npm run build
cd ..
.\start-local.ps1
```

Open http://localhost:8000 and pick a role on the sign-in page. Demo credentials are filled in automatically.

Run the API tests from the `app` folder:

```powershell
.\.venv\Scripts\python.exe -m pytest backend/test_api.py -q
```

## Status

A working MVP with a public demo that runs on SQLite. A PostgreSQL configuration is included but has not been tested.

More details (in Russian): [app guide](app/README.md) · [API contract](app/docs/CONTRACT.md) · [checks and limitations](app/docs/VERIFICATION.md) · [original brief](docs/PROJECT-BRIEF.ru.md)
