FINORA — Indian Market Intelligence






FINORA (Indian Market Intelligence) is an end-to-end, full-stack educational dashboard for exploring India's stock market (NSE and BSE). Engineered with a decoupled client-server architecture, FINORA pairs a responsive, modern frontend interface with a Node.js & Express REST API and an embedded SQLite relational database for persistent watchlist management.

Table of Contents

1. Project Overview
2. Key Features
3. System Architecture
4. Tech Stack
5. Directory Structure
6. Getting Started
	• Prerequisites
	• Installation & Setup
	• Running the Application
7. API Reference
8. Database Schema
9. Design & Documentation
10. Roadmap
11. Author & License

Project Overview

FINORA was developed across three progressive engineering milestones—UI/UX wireframing and responsive dashboard design, RESTful backend API construction, and SQLite relational database integration—to provide a clean, fast, and interactive Indian equity intelligence platform.

Core Objectives

• Interactive Market Intelligence UI: Present NSE/BSE equities, market insights, and watchlists with crisp typography (DM Sans & Manrope) and a responsive sidebar layout.
• RESTful Client-Server Communication: Decouple frontend state from backend persistence using asynchronous fetch() calls to a dedicated Express API.
• Persistent Watchlist Storage: Store and synchronize user watchlist additions and removals in real time using SQLite.

Key Features

• Indian Equity Explorer (NSE & BSE): Browse major Indian stocks (including State Bank of India, Bharti Airtel, Asian Paints, and more) complete with ticker symbols and exchange identifiers.
• Real-Time Watchlist CRUD: Add equities to your personal watchlist (POST), fetch saved items (GET), and remove entries (DELETE) with instant UI updates backed by SQLite persistence.
• Responsive Multi-Device Layout: Engineered with semantic HTML5, custom CSS3 variables, and responsive grids for seamless viewing across desktop and mobile screens.
• Structured Backend Logging: Built-in HTTP request logging (GET, POST, DELETE) for transparent API debugging and monitoring.
• Complete Project Artifacts: Includes UI wireframes, full project documentation, and a technical audit report.

System Architecture

Show Code
Download diagram SVG

Tech Stack


Layer	Technology	Purpose
Frontend
	HTML5, CSS3, JavaScript (ES6+)	Semantic dashboard layout, custom typography, and asynchronous fetch() API integration
Backend
	Node.js, Express.js	RESTful API endpoints (/api/watchlist, /api/stocks), CORS handling, and request logging
Database
	SQLite	Embedded relational storage for stock records and persistent user watchlists
Tooling
	Git, GitHub, VS Code, Live Server	Version control, local development server, and milestone integration

Tech StackExport to Sheets

Directory Structure

Show Code
Download diagram SVG

Getting Started


Prerequisites

• Node.js (v16.x or higher) — Download Node.js
• npm (included with Node.js)
• VS Code with the Live Server extension (recommended for serving the frontend)

Installation & Setup

1. Clone the repository:bash
git clone https://github.com/SrijaBasu/Finora.git
cd Finora
Use code with caution.
2. Install backend dependencies:bash
cd backend
npm install
Use code with caution.

Running the Application

1. Start the Express & SQLite backend server:bash
node server.js
Use code with caution.
Confirm the server is active in your terminal:text
FINORA SQLite database connected successfully!
FINORA API running at http://localhost:5000
Use code with caution.
2. Launch the Frontend:
	• Open the project in VS Code, right-click index.html, and select Open with Live Server (runs at http://127.0.0.1:5500).

API Reference

Base URL: http://localhost:5000

Watchlist Endpoints


Method	Endpoint	Description	Request Body
GET
	/api/watchlist	Retrieve all stocks currently saved in the watchlist	None
POST
	/api/watchlist	Add a stock to the persistent SQLite watchlist	{ "name": "Bharti Airtel", "symbol": "BHARTIARTL", "exchange": "NSE" }
DELETE
	/api/watchlist/:id	Remove a stock from the watchlist by its record ID	None

Watchlist EndpointsExport to Sheets

Market Data Endpoints


Method	Endpoint	Description	Request Body
GET
	/api/stocks	Retrieve all seeded NSE/BSE equities	None

Market Data EndpointsExport to Sheets

Database Schema

FINORA automatically initializes and seeds its SQLite database on startup via backend/database.js:
sql
CREATE TABLE IF NOT EXISTS stocks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    symbol TEXT NOT NULL UNIQUE,
    exchange TEXT NOT NULL
);
Use code with caution.

Design & Documentation

• PROJECT_DOCUMENTATION.md — Detailed architectural breakdown across UI, API, and database milestones.
• wireframe/ — Initial dashboard layout wireframes.
• audit-report/ — Technical audit and quality verification reports.

Roadmap

• [ ] Integrate live NSE/BSE market price feeds and intraday percentage changes.
• [ ] Add interactive historical price charts using Chart.js.
• [ ] Implement user authentication (JWT) for multi-user watchlists.
• [ ] Deploy full-stack application to Render / Railway with unified static serving.

Author & License

Srija Basu
• GitHub: @SrijaBasu
This project is open-source and available under the MIT License.
