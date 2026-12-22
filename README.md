# FINORA — Indian Market Intelligence

![Node.js](https://shields.io)
![Express.js](https://shields.io)
![SQLite](https://shields.io)
![JavaScript](https://shields.io)
![HTML5](https://shields.io)
![CSS3](https://shields.io)

**FINORA (Indian Market Intelligence)** is an end-to-end, full-stack educational dashboard for exploring India's stock market (**NSE** and **BSE**). Engineered with a decoupled client-server architecture, FINORA pairs a responsive, modern frontend interface with a **Node.js & Express** REST API and an embedded **SQLite** relational database for persistent watchlist management.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [System Architecture](#system-architecture)
4. [Tech Stack](#tech-stack)
5. [Directory Structure](#directory-structure)
6. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
   - [Installation & Setup](#installation--setup)
   - [Running the Application](#running-the-application)
7. [API Reference](#api-reference)
8. [Database Schema](#database-schema)
9. [Design & Documentation](#design--documentation)
10. [Roadmap](#roadmap)
11. [Author & License](#author--license)

---

## Project Overview

**FINORA** was developed across three progressive engineering milestones—UI/UX wireframing and responsive dashboard design, RESTful backend API construction, and SQLite relational database integration—to provide a clean, fast, and interactive Indian equity intelligence platform.

### Core Objectives
* **Interactive Market Intelligence UI:** Present NSE/BSE equities, market insights, and watchlists with crisp typography (`DM Sans` & `Manrope`) and a responsive sidebar layout.
* **RESTful Client-Server Communication:** Decouple frontend state from backend persistence using asynchronous `fetch()` calls to a dedicated Express API.
* **Persistent Watchlist Storage:** Store and synchronize user watchlist additions and removals in real time using SQLite.

---

## Key Features

* **Indian Equity Explorer (NSE & BSE):** Browse major Indian stocks (including *State Bank of India*, *Bharti Airtel*, *Asian Paints*, and more) complete with ticker symbols and exchange identifiers.
* **Real-Time Watchlist CRUD:** Add equities to your personal watchlist (`POST`), fetch saved items (`GET`), and remove entries (`DELETE`) with instant UI updates backed by SQLite persistence.
* **Responsive Multi-Device Layout:** Engineered with semantic HTML5, custom CSS3 variables, and responsive grids for seamless viewing across desktop and mobile screens.
* **Structured Backend Logging:** Built-in HTTP request logging (`GET`, `POST`, `DELETE`) for transparent API debugging and monitoring.
* **Complete Project Artifacts:** Includes UI wireframes, full project documentation, and a technical audit report.

---

## System Architecture

```text
+-------------------------------------------------------------------+

|                   CLIENT (Frontend - Port 5500)                   |
|         HTML5  |  CSS3 (DM Sans / Manrope)  |  Vanilla JS         |
+---------------------------------+---------------------------------+
                                  |
                    REST API Calls (http://localhost:5000)
                                  |
                                  v
+-------------------------------------------------------------------+

|               API SERVER (Node.js + Express - Port 5000)          |
|        /api/stocks & /api/watchlist  |  CORS & JSON Middleware    |
+---------------------------------+---------------------------------+
                                  |
                          Prepared SQL Queries
                                  |
                                  v
+-------------------------------------------------------------------+

|                     DATA LAYER (SQLite Database)                  |
|       Auto-Initialized Tables  |  Persistent Watchlist State      |
+-------------------------------------------------------------------+
```

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript (ES6+) | Semantic dashboard layout, custom typography, and asynchronous `fetch()` API integration |
| **Backend** | Node.js, Express.js | RESTful API endpoints (`/api/watchlist`, `/api/stocks`), CORS handling, and request logging |
| **Database** | SQLite | Embedded relational storage for stock records and persistent user watchlists |
| **Tooling** | Git, GitHub, VS Code, Live Server | Version control, local development server, and milestone integration |

---

## Directory Structure

```text
FINORA/
├── audit-report/               # Architecture, performance, and verification audit reports
├── backend/                    # Node.js + Express server & SQLite database layer
│   ├── database.js             # SQLite connection, schema creation, and initial equity seeding
│   ├── server.js               # Express app configuration, middleware, and REST routes
│   └── package.json            # Backend dependencies and scripts
├── wireframe/                  # Early UI/UX wireframes and layout prototypes
├── index.html                  # Main FINORA Indian Market Intelligence dashboard
├── style.css                   # Responsive stylesheets and theme tokens
├── script.js                   # Frontend interactivity, state updates, and REST API calls
├── PROJECT_DOCUMENTATION.md    # Technical specifications and milestone documentation
├── README.md                   # Project overview and setup instructions
└── .gitignore                  # Excludes node_modules, local DB artifacts, and environment files
```

---

## Getting Started

### Prerequisites
* **Node.js** (v16.x or higher) — [Download Node.js](https://nodejs.org)
* **npm** (included with Node.js)
* **VS Code** with the **Live Server** extension (recommended for serving the frontend)

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd FINORA
   ```

2. **Install backend dependencies:**
   ```bash
   cd backend
   npm install
   ```

### Running the Application

1. **Start the Express & SQLite backend server:**
   ```bash
   node server.js
   ```
   Confirm the server is active in your terminal:
   ```text
   FINORA SQLite database connected successfully!
   FINORA API running at http://localhost:5000
   ```

2. **Launch the Frontend:**
   * Open the project in VS Code, right-click `index.html`, and select **Open with Live Server** (runs at `http://127.0.0.1:5500`).

---

## API Reference

Base URL: `http://localhost:5000`

### Watchlist Endpoints

| Method | Endpoint | Description | Request Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/watchlist` | Retrieve all stocks currently saved in the watchlist | *None* |
| `POST` | `/api/watchlist` | Add a stock to the persistent SQLite watchlist | `{ "name": "Bharti Airtel", "symbol": "BHARTIARTL", "exchange": "NSE" }` |
| `DELETE` | `/api/watchlist/:id` | Remove a stock from the watchlist by its record ID | *None* |

### Market Data Endpoints

| Method | Endpoint | Description | Request Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/stocks` | Retrieve all seeded NSE/BSE equities | *None* |

---

## Database Schema

FINORA automatically initializes and seeds its SQLite database on startup via `backend/database.js`:

```sql
CREATE TABLE IF NOT EXISTS stocks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    symbol TEXT NOT NULL UNIQUE,
    exchange TEXT NOT NULL
);
```

---

## Design & Documentation

* [`PROJECT_DOCUMENTATION.md`](./PROJECT_DOCUMENTATION.md) — Detailed architectural breakdown across UI, API, and database milestones.
* [`wireframe/`](./wireframe/) — Initial dashboard layout wireframes.
* [`audit-report/`](./audit-report/) — Technical audit and quality verification reports.

---

## Roadmap

- [ ] Integrate live NSE/BSE market price feeds and intraday percentage changes.
- [ ] Add interactive historical price charts using Chart.js.
- [ ] Implement user authentication (JWT) for multi-user watchlists.
- [ ] Deploy full-stack application to Render / Railway with unified static serving.

---

## Author & License

**Srija Basu**
* GitHub: [@srijabasu2006-oss](https://github.com)

This project is open-source and available under the [MIT License](LICENSE).
