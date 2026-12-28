<div align="center">

# 🌸 Little Life — Personal Life API & Digital Sanctuary 🌸

> *"A little progress, a lot of life."*

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![SQLite](https://img.shields.io/badge/SQLite-Local_Storage-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://sqlite.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple?style=flat-square)](LICENSE)

**Little Life** is a full-stack personal data ecosystem and study sanctuary. It pairs a type-safe **FastAPI REST backend** and persistent **SQLite database** with an editorial, scrapbook-inspired **React & TypeScript** dashboard.

Instead of corporate, guilt-inducing productivity streaks, Little Life visualizes consistency as a living digital garden that evolves with verified records.

</div>

---

## Table of Contents

- [Key Highlights](#-key-highlights)
- [System Architecture](#️-system-architecture)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Reference](#-api-reference)
- [Garden Progression](#-garden-progression)
- [Roadmap](#️-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Key Highlights

- **🎀 Focus Engine:** Open-ended stopwatch & study logger with browser desktop notification triggers.
- **🌱 Living Activity Garden:** A 7-tier progression system (`Acorn` → `Sprout` → `Fern` → `Tulip` → `Bonsai` → `Sakura` → `Celestial Forest`) driven by real database counts.
- **🏆 Achievement Cabinet:** 10 tiered unlockable milestone badges accompanied by encouraging lore.
- **🍀 Persistent Daily Quests:** Full CRUD to-do system stored directly in SQLite.
- **📖 Sanctuary Notepad:** Distraction-free daily reflections and journal archive.
- **🐱 Mochi the Cat:** Animated SVG companion with context-aware encouragement and breathing animations.
- **🎵 24/7 Lofi Stream:** Built-in ambient focus radio in the persistent companion sidebar.
- **📊 Topic Distribution:** Recharts visual breakdown of study minutes per subject.
- **🎨 Dual Theme:** Toggle between warm *Cream Paper* and cozy *Midnight Scrapbook*.

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                 FRONTEND CLIENT (React + Vite)              │
│                                                             │
│   [ Mochi Mascot ]  [ Jelly Portals ]  [ Lofi Radio ]       │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP / JSON
                               │ (GET, POST, PUT, DELETE)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 BACKEND SERVICE (FastAPI)                   │
│                                                             │
│   • Pydantic Schemas             • Analytics Engine         │
│   • CORS Middleware              • Business Routing         │
└──────────────────────────────┬──────────────────────────────┘
                               │ SQLModel ORM
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                 LOCAL STORAGE (SQLite Engine)               │
│                                                             │
│   • learning_sessions   • journal_entries   • todo_items    │
└─────────────────────────────────────────────────────────────┘

```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| **Frontend** | React 18, TypeScript 5, Vite | Interactive scrapbook dashboard & state management |
| **Charts** | Recharts | Topic distribution & study analytics visualizations |
| **Backend** | FastAPI, Pydantic, SQLModel | Type-safe REST API, validation, and ORM |
| **Database** | SQLite | Lightweight, local-first persistent storage |
| **Styling** | Custom CSS / SVG | Dual theme (*Cream Paper* / *Midnight Scrapbook*) & Mochi animations |

---

## 📂 Project Structure

> *Adjust folder names below if your local layout differs.*

```text
personal-life-api/
├── backend/
│   ├── main.py              # FastAPI app, routes, and CORS configuration
│   ├── models.py            # SQLModel tables (learning_sessions, journal_entries, todo_items)
│   └── database.py          # SQLite engine & session setup
├── frontend/
│   ├── src/
│   │   ├── components/      # Mochi mascot, Focus Engine, Lofi sidebar, charts
│   │   └── App.tsx          # Main dashboard layout & routing
│   └── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Python** 3.10+
- **Node.js** 18+ and `npm`

### 1. Clone the repository

```bash
git clone [https://github.com/Aishwari2/personal-life-api.git](https://github.com/Aishwari2/personal-life-api.git)
cd personal-life-api
```

### 2. Start the Backend (FastAPI)

**Windows (PowerShell):**
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

**macOS / Linux:**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API will typically be available at `http://127.0.0.1:8000` with interactive Swagger docs at `http://127.0.0.1:8000/docs`.

### 3. Start the Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

---

## 📡 API Reference

> *Core resource groups exposed by the backend (see `/docs` for exact request/response schemas):*

| Resource | Operations | Description |
| --- | --- | --- |
| `/sessions` | `GET`, `POST`, `DELETE` | Log and retrieve study/focus sessions |
| `/todos` | `GET`, `POST`, `PUT`, `DELETE` | Manage persistent daily quests |
| `/journal` | `GET`, `POST`, `PUT`, `DELETE` | Create and browse Sanctuary Notepad entries |
| `/analytics` | `GET` | Aggregated study minutes & topic distribution |

---

## 🌱 Garden Progression

```text
Acorn ➔ Sprout ➔ Fern ➔ Tulip ➔ Bonsai ➔ Sakura ➔ Celestial Forest
```

Every completed study session logged in SQLite contributes toward your garden's growth tier and unlocks corresponding badges in the Achievement Cabinet.

---

## 🗺️ Roadmap

- [ ] Export journal entries and study logs as CSV / JSON
- [ ] Weekly reflection summaries & gentle trend insights
- [ ] Custom ambient audio playlists in the Lofi companion sidebar
- [ ] Optional Docker setup for one-command local launch

---

## 🤝 Contributing

Contributions, ideas, and bug reports are welcome! Feel free to open an issue or submit a pull request against `main`.

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/your-idea`)
3. Commit your changes (`git commit -m "feat: describe your change"`)
4. Push to the branch and open a pull request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">
  <sub>Made with ☕ and calm focus by <a href="https://github.com/Aishwari2">Aishwari</a>.</sub>
</div>
