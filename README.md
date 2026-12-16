# Expense Splitter

A full-stack, mobile-friendly web application that tracks shared group expenses and mathematically minimizes the number of payments required to settle everyone's debts down to the exact paisa.

### Live Links
* **Live Website (Frontend on Vercel):** https://expense-splitter-dusky-seven.vercel.app
* **Live API Health Check (Backend on Render):** https://expense-splitter-4678.onrender.com

> **Note for first-time visitors:** The backend runs on Render's free tier, which puts the server to sleep after 15 minutes of inactivity. If your very first sign-in takes **30–50 seconds**, the server is just waking up—every click after that will be instant.

---

## Explain It Like I'm 5: What Does This App Do?

Imagine you and 3 friends go on a weekend trip:
* **Alice** pays ₹1,200 for the cab.
* **Bob** pays ₹800 for dinner.
* **Charlie** pays ₹400 for coffee.
* **Dave** didn't pay for anything yet.

At the end of the trip, instead of everyone sending 6 messy transfers back and forth and arguing over ₹0.33 rounding errors, you put every bill into **Expense Splitter**.

The app instantly figures out:
1. Exactly how much each person is up or down (to the exact paisa, with zero rounding mistakes).
2. The **absolute smallest number of payments** needed so everyone ends up completely even.
3. A clean visual graph showing **who pays whom, and how much**.

---

## How the Whole System Works (The Restaurant Analogy)

Think of this project like a restaurant with 4 parts working together:

```text
  [ Your Phone / Laptop ]
             │
             ▼
  ┌─────────────────────────────┐
  │   FRONTEND (React + Vite)   │  ◄── The Dining Room & Menu (Hosted on Vercel)
  │   What you see and tap on   │      Handles buttons, forms, and the visual Debt Graph
  └──────────────┬──────────────┘
                 │  HTTPS API Calls (JSON)
                 ▼
  ┌─────────────────────────────┐
  │   BACKEND (Python FastAPI)  │  ◄── The Waiter & Kitchen Manager (Hosted on Render)
  │   Checks rules & routes data│      Validates splits, secures logins, talks to DB
  └──────┬───────────────┬──────┘
         │               │
         ▼               ▼
┌────────────────┐  ┌──────────────────────┐
│ C++20 SOLVER   │  │ SUPABASE (PostgreSQL)│
│ The Math Genius│  │ The Filing Cabinet   │
│ Finds minimum  │  │ Permanently stores   │
│ # of payments  │  │ users, groups, bills │
└────────────────┘  └──────────────────────┘
```

1. **The Dining Room (`frontend/` on Vercel):** This is the website your browser loads. It draws the dark-mode ledger, forms, buttons, and debt graph. It never touches the database directly.
2. **The Kitchen Manager (`backend/main.py` on Render):** Whenever you sign in, add an expense, edit a bill, or delete one, the frontend sends a message here. It checks the math, talks to the database, and sends back updated totals.
3. **The Math Genius (`backend/solver.cpp`):** A tiny, super-fast C++20 program compiled inside the server. The Python backend hands it everyone's net balances, and C++ calculates the mathematically fewest possible transfers to settle the group.
4. **The Filing Cabinet (Supabase):** A cloud PostgreSQL database that safely remembers every user, group, and expense even if the server restarts.

---

## Project Structure (Every File Explained Simply)

```text
Expense-Splitter/
├── README.md                              # You are here! Project guide & documentation
├── .gitignore                             # Tells Git which secret/junk files NOT to upload (like .env & __pycache__)
│
├── backend/                               # The server, math engine, and tests (runs on Render)
│   ├── main.py                            # FastAPI server: handles login, groups, expenses, balances & CORS
│   ├── solver.cpp                         # C++20 Bitmask DP engine that finds the minimum settlement transfers
│   ├── test_ledger.py                     # Automated pytest suite verifying zero-drift math & C++ solver accuracy
│   ├── Dockerfile                         # Blueprint that tells Render to install g++, compile solver.cpp on Linux, & run FastAPI
│   ├── requirements.txt                   # List of Python libraries the backend needs to install
│   └── .env                               # (Local only, never uploaded) Secret Supabase database keys
│
└── frontend/                              # The website UI (runs on Vercel)
    ├── index.html                         # The single webpage shell that loads React
    ├── package.json                       # List of JavaScript/React packages & run scripts
    ├── vite.config.js                     # Vite bundler configuration for fast dev & production builds
    └── src/
        ├── main.jsx                       # Entry point that mounts React into index.html
        ├── App.jsx                        # Main controller: login/signup screen, group selector & overall layout
        ├── App.css / index.css            # Styling & mobile-responsive dark ledger theme
        └── components/
            ├── ExpenseSection.jsx         # Add, edit, and delete group expenses (equal or custom splits)
            └── BalancesAndGraph.jsx       # Net balance summary, minimal settlement list & interactive SVG Debt Graph
```

---

## Core Engineering Highlights

### 1. Zero-Drift Integer Arithmetic (Paise Accounting)
Computers cannot represent fractions like `0.1` or `100 / 3` accurately in standard floating-point math (`0.1 + 0.2 = 0.30000000000000004`). Over dozens of group bills, floating-point math creates "ghost pennies" where totals no longer sum to zero.

* **How we solve it:** Every rupee amount is converted into **exact integer paise** (`₹1.00 = 100 paise`) before any arithmetic happens.
* Remainder paise (such as splitting ₹100 three ways into `₹33.34`, `₹33.33`, `₹33.33`) are distributed deterministically so the sum of all shares always equals the exact bill total—verified by automated tests in `backend/test_ledger.py`.

### 2. Optimal Debt Simplification via C++20 Bitmask DP
Finding the absolute minimum number of cash transfers to settle a group is an **NP-hard** problem (closely related to the Partition / Subset-Sum problem). Simple greedy algorithms work fast, but they often produce extra unnecessary transfers when a group splits cleanly into independent sub-groups.

* **How we solve it:** `backend/solver.cpp` implements an exact **Bitmask Dynamic Programming** algorithm ($O(3^N)$ / $O(N \cdot 2^N)$ over non-zero net-balance participants) to find the maximum number of zero-sum subsets.
* If $K$ people have non-zero balances and can be partitioned into $M$ independent zero-sum subsets, the mathematically minimum number of transactions is guaranteed to be **$K - M$**.
* Compiled with `g++ -O3 -std=c++20` inside the Linux container and invoked cleanly by FastAPI via `subprocess`.

### 3. Cross-Platform Cloud Deployment (Docker + Vercel + Supabase)
A compiled C++ binary built on macOS (`arm64`) cannot run on cloud Linux servers (`x86_64`).
* `backend/Dockerfile` builds a lightweight `python:3.12-slim` image, installs `g++`, compiles `solver.cpp` natively for Linux during deployment, and launches `uvicorn`.
* Environment-aware routing (`VITE_API_URL` on Vercel and `FRONTEND_URL` CORS allowlisting on Render) keeps local development (`127.0.0.1:8000` / `localhost:5173`) and live cloud production completely seamless.

---

## Features

* **User Accounts & Groups:** Sign up, sign in, create groups (e.g., *Trip*, *Hostel*, *Dinner*), and manage group members.
* **Full Expense CRUD:** Add new bills, **edit** past expenses if someone made a typo, or **delete** them—balances recalculate instantly.
* **Interactive SVG Debt Graph:** Visual node-and-arrow diagram showing simplified money flow across the group.
* **Mobile-Responsive Design:** Clean dark ledger UI designed to work comfortably on phones and desktops alike.
* **Automated Test Suite:** `pytest` suite covering ledger invariants, zero-drift remainder distribution, and C++ solver edge cases.

---

## Running Locally on Your Machine

### Prerequisites
* Python 3.12+, Node.js 18+, and `g++` (supporting C++20)
* A Supabase project with your database tables configured

### 1. Clone the Repository
```bash
git clone [https://github.com/akshanshj-2112/Expense-Splitter.git](https://github.com/akshanshj-2112/Expense-Splitter.git)
cd Expense-Splitter
```

### 2. Start the Backend (`FastAPI + C++20 Solver`)
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Compile the C++20 debt solver locally
g++ -O3 -std=c++20 solver.cpp -o solver

# Create backend/.env with your Supabase credentials:
# SUPABASE_URL=your_supabase_project_url
# SUPABASE_KEY=your_supabase_service_role_key

uvicorn main:app --reload
```
The API will run at `http://127.0.0.1:8000`.

### 3. Run the Automated Test Suite
```bash
cd backend
pytest -v
```

### 4. Start the Frontend (`React + Vite`)
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## Roadmap

- [x] **Week 1–2:** Core authentication, group management, Supabase integration, and React UI foundation
- [x] **Week 3:** Full Expense Edit/Delete CRUD, zero-drift integer paise ledger, C++20 Bitmask DP solver, interactive SVG Debt Graph, `pytest` suite, and mobile-responsive layout
- [x] **Cloud Deployment:** Live production deployment across Vercel (frontend), Render + Docker (backend + C++20 binary), and Supabase (database)