# Expense Splitter

A full-stack, polyglot financial ledger and debt-minimization platform built with **React/Vite**, **FastAPI**, **Supabase (PostgreSQL)**, and a compiled **C++20 Bitmask Dynamic Programming** optimization engine.

Designed for real-world group expenses, it pairs frictionless entry and visual clarity with strict mathematical guarantees: **zero floating-point rounding drift** and the **provably minimum number of settlement transfers**.

---

## Live Deployment

| Service | Live Endpoint | Infrastructure |
| :--- | :--- | :--- |
| **Web Application** | [expense-splitter-dusky-seven.vercel.app](https://expense-splitter-dusky-seven.vercel.app) | Vercel Global Edge CDN (Vite SPA) |
| **Backend API** | [expense-splitter-4678.onrender.com](https://expense-splitter-4678.onrender.com) | Render Docker Container (`python:3.12-slim` + Linux `g++`) |
| **Database** | Managed PostgreSQL | Supabase Cloud |

> **Cold-Start Notice:** The API runs on Render's free tier, which suspends idle containers after 15 minutes of inactivity. If your first request after an idle period takes **30–50 seconds**, the container is waking up—every subsequent request executes in milliseconds.

---

## Why Expense Splitter?

Most expense-splitting apps look simple on the surface, yet break down on two classic software engineering challenges: **accounting precision** and **settlement optimality**.

### 1. Eliminating Floating-Point Drift ("Ghost Paise")
Standard IEEE 754 floating-point math cannot represent base-10 decimals like `0.1` or `100 / 3` cleanly (`0.1 + 0.2 = 0.30000000000000004`). Across dozens of multi-person bills, edits, and deletions, tiny rounding errors silently accumulate until total money owed no longer equals total money paid.

**Expense Splitter** enforces **fixed-point integer arithmetic** throughout the entire backend. Every rupee is represented in exact integer paise (`₹1.00 = 100 paise`), guaranteeing conservation of money down to the final paisa.

### 2. Eliminating Redundant Payments
Suppose four people finish a trip with these net balances:

* **Alice:** `+₹500` (owed ₹500)
* **Bob:** `-₹500` (owes ₹500)
* **Charlie:** `+₹200` (owed ₹200)
* **Dave:** `-₹200` (owes ₹200)

An obvious split takes just **2 transfers** (`Bob → Alice ₹500` and `Dave → Charlie ₹200`). Now imagine slightly different balances where subgroups cancel out quietly inside a larger 8-person trip.

Standard greedy algorithms—which repeatedly match the largest debtor to the largest creditor—often cross-wire independent subgroups and produce extra unnecessary transfers. **Expense Splitter** solves the exact combinatorial optimization problem using a native **C++20 Bitmask DP engine**, guaranteeing the mathematically smallest possible number of transactions.

---

## Core Engineering Innovations

### 1. Interactive SVG Debt Flow Graph

Reading a long table of pairwise balances forces users to mentally reconstruct who pays whom. To make settlements immediately legible, the frontend renders an **interactive, directed SVG Debt Graph** directly from the C++20 solver's minimized output.

* **Zero Heavy Charting Dependencies:** Rather than shipping a multi-megabyte visualization library, the graph is engineered directly in React (`BalancesAndGraph.jsx`) using native scalable vector graphics (`<svg>`). This keeps the frontend bundle lightweight and ensures razor-sharp rendering on both mobile and desktop screens.
* **Direct Topological Clarity:** Participants are plotted as clean nodes with directed edges and exact rupee transfer labels, transforming a raw set of ledger rows into an intuitive visual money flow.
* **Reactive Ground-Truth Sync:** Whenever a user adds, edits, or deletes an expense, the backend recomputes net balances, runs the C++20 optimizer, and updates the graph topology immediately—ensuring the visual state never drifts out of sync with the underlying ledger.

---

### 2. Natural Language Expense Parser (NLP)

Recording shared bills in real time—at a restaurant table, in a cab, or at a hostel—fails when users are forced through tedious multi-step forms and dropdown menus. To remove that friction, **Expense Splitter** incorporates a **Natural Language Expense Parser** that converts casual, human-written sentences directly into structured ledger entries.

* **Conversational Input to Structured Ledger Data:** Users can enter expenses the way they naturally speak or text—for example:
  > *"Dinner 1800 paid by Alice split between Alice, Bob, and Charlie"*  
  > *"Airport cab 650 paid by Rahul"*
* **Deterministic Normalization Pipeline:** The parser extracts key entities from raw text—**expense description**, **monetary amount**, **payer**, and **participating members**—and maps them cleanly into structured API payloads before validation.
* **Strict Accounting Safety Net:** Natural language handles the human UX layer, while the backend still enforces strict schema validation and exact integer-paise conversion. Ambiguous inputs never corrupt the ledger, combining conversational speed with financial-grade precision.

---

## System Architecture

The platform uses a clean, decoupled **three-tier architecture** with a **polyglot compute boundary** separating web I/O (Python) from CPU-bound combinatorial search (C++20).

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         CLIENT TIER (Vercel CDN)                        │
│                                                                         │
│   React + Vite SPA · Mobile-Responsive UI · Interactive SVG Graph       │
│   Natural Language Expense Input · Environment-Aware API Routing        │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ HTTPS / JSON (CORS-Allowlisted)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   APPLICATION TIER (Render · Docker)                    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  FastAPI + Uvicorn (Python 3.12)                                  │  │
│  │  · Pydantic schema validation & auth handling                     │  │
│  │  · Full Expense CRUD (Create, Edit, Delete)                       │  │
│  │  · Fixed-point integer paise ledger engine                        │  │
│  └──────────────────┬─────────────────────────────┬──────────────────┘  │
│                     │ Subprocess IPC (stdin/stdout)                     │
│                     ▼                             │                     │
│  ┌────────────────────────────────────┐           │                     │
│  │  Native C++20 Binary (`./solver`)  │           │                     │
│  │  Compiled with `g++ -O3 -std=c++20`│           │                     │
│  │  Exact Bitmask DP Settlement Engine│           │                     │
│  └────────────────────────────────────┘           │                     │
└───────────────────────────────────────────────────┼─────────────────────┘
                                                    │ HTTPS (Service Key)
                                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       DATA TIER (Supabase Cloud)                        │
│                                                                         │
│   Managed PostgreSQL · Users, Groups, Memberships, & Expense Splits     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Security & Consistency Boundaries

* **Strict Secret Isolation:** The browser never communicates with Supabase directly and never sees database credentials. All database operations route through FastAPI using server-side environment variables (`SUPABASE_URL`, `SUPABASE_KEY`).
* **Dynamic CORS Allowlisting:** `CORSMiddleware` strictly limits cross-origin requests to local development (`http://localhost:5173`) and the production frontend origin defined in `FRONTEND_URL`.
* **Derived-State Consistency:** Balances and settlement edges are always recomputed deterministically from persisted ledger records after any create, edit, or delete operation—preventing stale cache bugs.

---

## Algorithmic & Mathematical Deep Dive

### 1. Fixed-Point Paise Accounting

Every monetary input is converted immediately at the API boundary into a **64-bit integer** representing paise:

$$\text{Amount}_{\text{paise}} = \text{round}(\text{Amount}_{\text{INR}} \times 100)$$

When an expense of $A$ paise is split equally among $n$ participants:

* Base share per person: $q = \lfloor A / n \rfloor$
* Remainder paise: $r = A \bmod n$
* Deterministic allocation: the first $r$ participants receive $q + 1$ paise, and the remaining $n - r$ participants receive $q$ paise.

**Worked Example:** Splitting **₹100.00** (`10,000` paise) among 3 people yields exact shares of **`3334`**, **`3333`**, and **`3333`** paise (`₹33.34`, `₹33.33`, `₹33.33`).

Sum of shares: `3334 + 3333 + 3333 = 10,000` paise (`₹100.00` exact). Across every group and every mutation, the ledger strictly preserves the zero-sum invariant:

$$\sum_{i=1}^{N} b_i = 0$$

---

### 2. Exact Debt Minimization via C++20 Bitmask DP

#### Problem Formulation
Given $K$ participants with non-zero net balances $B = \{b_0, b_1, \dots, b_{K-1}\}$ where $\sum_{i=0}^{K-1} b_i = 0$, find a set of directed transfers $(u \to v, w)$ that clears all balances using the **strictly minimum number of transactions**.

#### Core Mathematical Insight
Any connected zero-sum group of $s$ people can always be settled in at most $s - 1$ transactions (each transfer fully settles at least one person, except the final transfer which settles the last two simultaneously).

Therefore, if the $K$ participants can be partitioned into $M$ disjoint subsets that each sum to zero independently, the total transactions required drops from $K - 1$ to:

$$\text{MinTransactions}(B) = K - M_{\max}$$

Finding the fewest transfers is mathematically equivalent to **maximizing the number of disjoint zero-sum subsets $M_{\max}$**.

#### Dynamic Programming Formulation
Represent any subset of the $K$ non-zero participants as a $K$-bit integer mask $S \in \{0, \dots, 2^K - 1\}$:

1. **Subset Sum Precomputation — $O(2^K)$:**  
   Compute $\text{sum}[S] = \sum_{i \in S} b_i$ in constant time per state by stripping the lowest set bit.

2. **Optimal Partition Recurrence — $O(K \cdot 2^K)$:**  
   Let $dp[S]$ denote the maximum number of disjoint zero-sum subsets achievable within mask $S$:
   $$dp[S] = \begin{cases} \max_{i \in S} \big(dp[S \setminus \{i\}]\big) + \mathbb{I}[\text{sum}[S] = 0], & \text{if } S \neq \emptyset \\ 0, & \text{if } S = \emptyset \end{cases}$$

3. **Backtracking & Edge Emission:**  
   Reconstruct the optimal partition into $M_{\max}$ minimal zero-sum components. Within each component of size $s$, settle balances linearly in exactly $s - 1$ transfers.

#### Complexity & Polyglot Engineering Trade-off

| Dimension | Detail |
| :--- | :--- |
| **Time Complexity** | $O(K \cdot 2^K)$ over participants $K$ with non-zero balances |
| **Space Complexity** | $O(2^K)$ |
| **Execution Engine** | Native C++20 binary compiled with `g++ -O3 -std=c++20` |
| **Why C++20 over Python?** | Python's interpreted loop overhead degrades rapidly across $2^K$ bitmask transitions. Native C++ executes bitwise transitions directly in CPU registers, solving typical group sizes ($K \le 18$) in sub-millisecond time while keeping the web API clean and maintainable in Python. |
| **Scaling Ceiling** | Exact Bitmask DP excels for practical trip, hostel, and dinner groups ($K \le 18$). For very large enterprise ledgers ($K > 20$), an $O(K \log K)$ priority-queue greedy fallback bounds tail latency cleanly. |

---

## Key Architectural Decisions

| Area | Choice | Engineering Rationale |
| :--- | :--- | :--- |
| **Solver Integration** | Compiled C++20 binary via Subprocess IPC | Delivers native `-O3` performance with clean process isolation and zero C-extension packaging fragility (`pybind11`/`ctypes`) across OS upgrades. |
| **Backend Framework** | FastAPI + Uvicorn (Python 3.12) | Enforces runtime type safety via Pydantic, generates live OpenAPI docs automatically, and keeps I/O orchestration concise. |
| **Cross-Platform Builds** | Docker (`python:3.12-slim`) on Render | A binary compiled on macOS (`arm64`) cannot run on cloud Linux (`x86_64`). The `Dockerfile` installs `g++` and compiles `solver.cpp` natively for the target Linux container during deployment. |
| **Frontend Bundling** | React + Vite on Vercel | Instant HMR locally and aggressively optimized static production bundles deployed over Vercel's Edge CDN. |
| **Environment Routing** | `VITE_API_URL` & `FRONTEND_URL` | Enables identical source code to switch seamlessly between local development (`127.0.0.1:8000`) and cloud production with zero code changes. |

---

## Project Structure

```text
Expense-Splitter/
├── README.md                                  # Architecture, innovations, math deep dive, & setup guide
│
├── backend/                                   # FastAPI service, C++20 solver, tests, & Docker config
│   ├── Dockerfile                             # Linux container build: installs g++, compiles solver.cpp, starts Uvicorn
│   ├── main.py                                # REST API endpoints, CORS config, paise ledger engine, & solver bridge
│   ├── solver.cpp                             # C++20 Bitmask DP debt-minimization solver
│   ├── requirements.txt                       # Python runtime dependencies
│   ├── test_*.py                              # Automated pytest suite for ledger invariants & solver optimality
│   └── .env                                   # Local environment secrets (gitignored)
│
└── frontend/                                  # React + Vite single-page application
    ├── index.html                             # SPA root document
    ├── package.json                           # Frontend dependencies & build scripts
    ├── vite.config.js                         # Vite bundler configuration
    └── src/
        ├── main.jsx                           # React DOM entry point
        ├── App.jsx                            # Authentication flow, group workspace, & session management
        └── components/
            ├── ExpenseSection.jsx             # Expense creation (form + NLP), inline editing, & deletion
            └── BalancesAndGraph.jsx           # Net balance summary, minimal transfers, & SVG Debt Flow Graph
```

---

## Automated Testing & Verification

Backend financial logic and solver correctness are verified with an automated **`pytest`** suite covering:

* **Zero-Drift Remainder Distribution:** Confirms uneven multi-way splits allocate remainder paise deterministically with zero rounding loss.
* **CRUD Conservation Invariants:** Verifies that adding, editing, and deleting expenses consistently preserves $\sum b_i = 0$.
* **Exact Solver Optimality:** Tests the compiled C++20 binary against disjoint zero-sum subgroups, cyclic debt chains, single-payer trips, and already-settled ledgers.

Run the suite locally:

```bash
cd backend
pytest -v
```

---

## Local Development Setup

### Prerequisites
* **Python 3.12+**
* **Node.js 18+**
* **C++20-compliant compiler** (`g++` or `clang++`)
* A configured **Supabase** project (`SUPABASE_URL` and `SUPABASE_KEY`)

### 1. Clone the Repository
```bash
git clone [https://github.com/akshanshj-2112/Expense-Splitter.git](https://github.com/akshanshj-2112/Expense-Splitter.git)
cd Expense-Splitter
```

### 2. Start the Backend (FastAPI + C++20 Solver)
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Compile the C++20 debt solver natively for your machine
g++ -O3 -std=c++20 solver.cpp -o solver

# Add your local Supabase credentials to backend/.env
cat <<EOF> .env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_key
EOF

# Launch the API at [http://127.0.0.1:8000](http://127.0.0.1:8000)
uvicorn main:app --reload
```

### 3. Start the Frontend (React + Vite)
Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. When `VITE_API_URL` is unset, the client automatically targets `http://127.0.0.1:8000`.

---

## Production Deployment & CI/CD

Every push to `main` triggers automated deployments across both cloud tiers:

* **Backend (Render · Docker):**
  * **Root Directory:** `backend`
  * **Build Pipeline:** `Dockerfile` pulls `python:3.12-slim`, installs `g++`, installs Python dependencies, compiles `solver.cpp` (`-O3 -std=c++20`), and launches `uvicorn` on Render's assigned `$PORT`.
  * **Environment Variables:** `SUPABASE_URL`, `SUPABASE_KEY`, `FRONTEND_URL`.

* **Frontend (Vercel · Vite):**
  * **Root Directory:** `frontend`
  * **Build Pipeline:** Vite compiles and minifies the React SPA and deploys it to Vercel's Edge CDN.
  * **Environment Variables:** `VITE_API_URL=https://expense-splitter-4678.onrender.com`.

  Links: https://dashboard.render.com/web/srv-dch830bl550s739ce570/deploys/dep-dch881hksfps738rgtfg?r=2026-12-16%4012%3A27%3A54%7E2026-12-16%4012%3A30%3A18
  https://expense-splitter-4678.onrender.com/
  