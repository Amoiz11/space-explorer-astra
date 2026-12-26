# 🚀 Space Explorer — Lunar Landing Site Navigator

<p align="center">
  <img src="https://img.shields.io/badge/NASA%20Space%20Apps-2026%20Hackathon-0B3D91?style=for-the-badge&logo=nasa&logoColor=white" alt="NASA Space Apps 2026" />
  <img src="https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
</p>

> **Space Explorer** is a full-stack planetary exploration intelligence platform and lunar landing site navigator grounded in official NASA scientific archives, geospatial data, and a citation-backed AI research assistant.

> 🏆 **Hackathon Project:** Built for the **NASA Space Apps 2026 Hackathon** by **Team Astra Motion**.

> **Repository Status:** Maintained as source code only (previous live deployments have been removed). See [Local Setup](#-local-setup) to run the project locally.

---

## ✨ Key Features

- **🌙 Lunar Landing Site Navigator:** Evaluates candidate lunar south pole sites using real **LRO LOLA DEM** terrain data and **NAIF SPICE** ephemerides — including illumination, Earth visibility, horizon profile, terrain slope, and solar power estimates.
- **🪐 Missions & Explorer Profiles:** Browse Mars and Moon missions (`mars-2020`, `msl`, `lro`, `apollo-11`) with launch/landing metadata, timeline events, health status, and latest published positions.
- **⏳ Time Machine:** Sol-driven historical position explorer linking localized rover poses with nearby raw camera imagery while explicitly preserving data gaps without fabrication or interpolation.
- **📸 Mars 2020 Raw Image Gallery:** Filterable gallery of verified Perseverance camera imagery sourced from NASA's Mars 2020 Raw Images feed, with camera, sol, and date filters plus archive provenance links.
- **🗺️ Coordinate Map & Provenance Drawer:** Interactive traverse plotting on Mars planetocentric axes (IAU 2000) with click-to-inspect data product provenance and NASA-AMMOS MMGIS-compatible layer configs.
- **🤖 Citation-Grounded AI Mission Assistant:** Answers exploration queries using database evidence and optional Groq LLM generation, strictly enforcing source citations and safe fallback behavior.
- **🌐 3D Celestial Visualization:** Interactive 3D globes and smooth motion built with Three.js, React Three Fiber, Framer Motion, and GSAP.

---

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router 7 |
| **3D & Data Viz** | Three.js, React Three Fiber, Drei, D3.js, Recharts |
| **Motion & State** | Framer Motion, GSAP, Lenis, Zustand |
| **Backend** | FastAPI, SQLAlchemy, Alembic (Python 3.10+) |
| **Database** | SQLite (local dev) / PostgreSQL + PostGIS (production-ready) |
| **AI / LLM** | Groq API (OpenAI-compatible) with grounded evidence retrieval |
| **NASA Data** | NASA PDS PLACES, Mars 2020 Raw Images, LRO LOLA DEM, NAIF SPICE, MMGIS |

---

## 📁 Project Structure

```text
space-explorer-astra/
├── BACKEND/            # FastAPI service, data pipelines, AI assistant, tests & DB setup
│   ├── README.md       # Detailed backend setup, API docs, and data pipeline guide
│   ├── backend/        # Application routes, models & services
│   ├── ai/             # Evidence retrieval and citation-grounded assistant
│   ├── data_pipeline/  # NASA PDS PLACES & Mars 2020 image import pipelines
│   └── run.ps1         # Local backend runner (Windows PowerShell)
├── frontend/           # React 19 + TypeScript + Three.js web client
├── docs/               # Final verification & integration notes
└── scripts/            # Utility scripts
```

---

## 🚀 Local Setup

### Prerequisites

- **Python** ≥ 3.10
- **Node.js** ≥ 18 and **npm**

### 1. Clone the repository

```bash
git clone https://github.com/Amoiz11/space-explorer-astra.git
cd space-explorer-astra
```

### 2. Backend Setup

```powershell
cd BACKEND
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
Copy-Item .env.example .env
# Optional: add GROQ_API_KEY / GROQ_MODEL and NASA_API_KEY in .env
.\run.ps1
```

For full backend configuration, data import pipelines, and testing (`.\test.ps1`), see [`BACKEND/README.md`](./BACKEND/README.md).

### 3. Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

---

## 🛰️ NASA Data Credits & Disclaimer

This project uses publicly available scientific data products from NASA archives:

- **NASA Planetary Data System (PDS) — Geosciences Node** (Mars 2020 Rover PLACES Localization Products)
- **NASA Mars 2020 Mission Raw Images Archive**
- **LRO LOLA** (Lunar Reconnaissance Orbiter — Lunar Orbiter Laser Altimeter)
- **NAIF SPICE** ephemerides and geometry kernels
- **NASA-AMMOS MMGIS** map layer configuration reference

> All positions are labelled *"latest published"* or *"last recorded"* from official NASA archives. No position is fabricated or extrapolated in real time. This software is a research and educational tool developed for the **NASA Space Apps 2026** hackathon and is not an official NASA product.
