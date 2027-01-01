# Machine Learning Cognitive Games Based Analysis

A browser based cognitive games project that records game sessions and presents performance summaries. It includes three interactive games, a dashboard, and an optional Flask service for machine learning analysis and PDF report generation.

## Features

- **Cognitive Boost Challenge** — route and math challenges with score tracking.
- **Visual Memory Matrix** — memory and pattern challenges with session scores.
- **Adaptive Reaction Game** — color, sound, and catch reaction tasks with timing metrics.
- **Game hub and dashboard** — sign in with a local username, launch games, review session history and charts, and request analysis or a downloadable report.
- **Session storage** — game results are stored in the browser's `localStorage`, separately by username.
- **Flask analysis API** — calculates performance trends and clusters and generates PDF reports from submitted session data.

## Project layout

```text
.
├── ml project/
│   ├── README.md
│   └── ML_Game/
│       ├── index.html           # Game hub and dashboard
│       ├── dashboard.html       # Standalone dashboard page
│       ├── Game1/index.html     # Cognitive Boost Challenge
│       ├── Game2/index.html     # Visual Memory Matrix
│       └── Game3/               # Adaptive Reaction Game
└── server/
    ├── requirements.txt
    └── server.py                # Flask analysis and PDF report API
```

## Run locally

### 1. Start the Flask analysis service

Python 3 is required. From the repository root, create and activate a virtual environment, install the server dependencies, then run the API:

```bash
cd server
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python server.py
```

On macOS or Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python server.py
```

The frontend expects the API at `http://127.0.0.1:5000`. Keep this service running to use the ML analysis and PDF report features.

### 2. Serve the game pages

In a second terminal, return to the repository root and serve the static files over HTTP:

```bash
python -m http.server 8000
```

Open [http://localhost:8000/ml%20project/ML_Game/](http://localhost:8000/ml%20project/ML_Game/) in a browser. Enter a username to open the hub, then select a game or view the dashboard.

Serving the files over HTTP avoids browser restrictions that can affect pages opened directly from disk. Chart.js and the Google Fonts used by the pages load from external CDNs, so those elements need internet access.

## Data and analysis

Game session data is kept in the current browser profile's `localStorage`; it is not automatically saved to the Flask server. The dashboard sends session data to the local API when analysis or report generation is requested. The CSV files alongside the games are included project datasets.

## Dependencies

The Python API dependencies are listed in [`server/requirements.txt`](server/requirements.txt): Flask, Flask-CORS, NumPy, pandas, scikit-learn, Matplotlib, and ReportLab. The frontend uses HTML, CSS, and JavaScript, with Chart.js loaded from a CDN.

## Notes

- The username screen is a local profile selector; it does not provide server-backed authentication.
- Analysis and reports operate on session data supplied by the browser.
- This project is an educational demonstration and its game metrics should not be treated as a clinical cognitive assessment.
