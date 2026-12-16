# Expense Splitter

**A full-stack, polyglot financial ledger and debt-minimization platform combining a React/Vite client, a FastAPI backend, a cloud PostgreSQL database (Supabase), and a compiled C++20 Bitmask Dynamic Programming optimization engine.**

| Resource | Endpoint | Hosting / Runtime |
| :--- | :--- | :--- |
| **Production Web App** | [expense-splitter-dusky-seven.vercel.app](https://expense-splitter-dusky-seven.vercel.app) | Vercel (Global Edge CDN, Vite SPA) |
| **API & Health Check** | [expense-splitter-4678.onrender.com](https://expense-splitter-4678.onrender.com) | Render (Dockerized `python:3.12-slim` + Linux `g++` binary) |
| **Persistence Layer** | Managed PostgreSQL | Supabase |

> **Infrastructure Note (Cold Starts):** The backend is hosted on Render's free tier, which suspends idle containers after 15 minutes of inactivity. The initial API request after an idle window incurs a ~30–50 second container spin-up latency; subsequent requests execute in milliseconds.

---

## 1. Problem Statement & Engineering Goals

Most shared-expense calculators fail along two technical axes: **accounting precision** and **settlement optimality**.

1. **Floating-Point Accounting Drift:** Standard IEEE 754 binary floating-point types cannot represent base-10 fractions like `0.1` or `100 / 3` exactly. Across multi-party bills and edits, rounding errors accumulate until the ledger violates conservation of money ($\sum \text{net balances} \neq 0$).
2. **Suboptimal Debt Settlement:** Simplifying a group's mutual debts into the *strictly minimum* number of transfers is an NP-hard combinatorial optimization problem. Naive greedy algorithms (matching the largest debtor to the largest creditor) frequently generate unnecessary extra transactions whenever a group contains disjoint zero-sum subgroups.

**Expense Splitter** addresses both problems by enforcing **fixed-point integer arithmetic (paise-level accounting)** across the persistence and API layers, and offloading debt simplification to a **native C++20 Bitmask DP solver** compiled directly inside the Linux deployment container.

---

## 2. System Architecture

The application follows a decoupled three-tier architecture with a polyglot compute boundary between Python (I/O, validation, auth, and HTTP orchestration) and C++20 (CPU-bound combinatorial optimization).

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         CLIENT TIER (Vercel CDN)                        │
│  React + Vite SPA  ·  Mobile-Responsive UI  ·  Interactive SVG Graph    │
│  Environment-aware API routing via VITE_API_URL                         │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │ HTTPS / JSON (CORS-Allowlisted)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   APPLICATION TIER (Render · Docker)                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  FastAPI + Uvicorn (Python 3.12)                                  │  │
│  │  · Pydantic request/response validation                           │  │
│  │  · Fixed-point integer paise ledger calculation                   │  │
│  │  · Authentication, Group management, & full Expense CRUD          │  │
│  └──────────────────┬─────────────────────────────┬──────────────────┘  │
│                     │ Subprocess IPC (stdin/stdout)                     │
│                     ▼                             │                     │
│  ┌────────────────────────────────────┐           │                     │
│  │  Native C++20 Binary (`./solver`)  │           │                     │
│  │  Compiled with `g++ -O3 -std=c++20`│           │                     │
│  │  Exact Bitmask DP Settlement Engine│           │                     │
│  └────────────────────────────────────┘           │                     │
└───────────────────────────────────────────────────┼─────────────────────┘
                                                    │ HTTPS (Service Credentials)
                                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       DATA TIER (Supabase Cloud)                        │
│  Managed PostgreSQL · Users, Groups, Memberships, & Expense Splits      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Request Lifecycle & Security Boundaries
* **Zero Direct Database Exposure:** The React client never holds database keys or queries Supabase directly. All reads and writes pass through FastAPI, which holds `SUPABASE_URL` and `SUPABASE_KEY` strictly as server-side environment variables.
* **Strict CORS Enforcement:** Cross-Origin Resource Sharing (`CORSMiddleware`) dynamically restricts API access to `http://localhost:5173` (local development) and the explicit `FRONTEND_URL` environment variable in production.
* **Stateful Consistency on Mutations:** Any expense creation, edit, or deletion immediately updates the underlying ledger records and recomputes net balances and optimal settlement edges from ground truth—eliminating stale cached balances.

---

## 3. Core Algorithmic & Mathematical Design

### A. Zero-Drift Fixed-Point Ledger (Integer Paise Accounting)
Binary floating-point arithmetic introduces silent representation errors (e.g., `0.1 + 0.2 = 0.30000000000000004`). In a financial ledger, this causes totals to drift by ₹0.01–₹0.02 across uneven splits.

* **Representation:** All monetary values are converted at the API boundary into exact **64-bit integer paise** (`₹1.00 = 100 paise`).
* **Deterministic Remainder Allocation:** When an amount $A$ (in paise) is split equally among $n$ participants, each participant receives $\lfloor A / n \rfloor$, and the remainder $r = A \bmod n$ is distributed deterministically (1 paisa each to the first $r$ participants). For example, splitting ₹100.00 (10,000 paise) three ways yields exact shares of `3334`, `3333`, and `3333` paise (`₹33.34`, `₹33.33`, `₹33.33`).
* **Ledger Invariant:** Every transaction preserves the zero-sum conservation invariant:
  $$\sum_{i=1}^{N} b_i = 0$$
  where $b_i \in \mathbb{Z}$ is the net balance (total paid minus total owed) of participant $i$.

### B. Exact Debt Minimization via C++20 Bitmask DP

#### Problem Formulation
Given a set of $K$ participants with non-zero net balances $B = \{b_0, b_1, \dots, b_{K-1}\}$ such that $\sum b_i = 0$, find a directed set of transfers $(u \to v, w)$ that brings every participant's balance to $0$ using the **minimum possible number of edges**.

#### Why Greedy Algorithms Are Suboptimal
A standard greedy heuristic settles the largest debtor against the largest creditor in $O(K \log K)$ time, guaranteeing at most $K - 1$ transactions. However, whenever the participants can be partitioned into $M > 1$ disjoint subsets that each sum to zero independently, the optimal solution requires only **$K - M$** transactions—which greedy matching routinely misses by bridging independent subgroups.

#### Bitmask Dynamic Programming Formulation
Any connected zero-sum subset of size $s$ requires $s - 1$ internal transactions to clear. Therefore, minimizing total transactions is mathematically equivalent to **maximizing the number of disjoint zero-sum subsets** $M$ partitioning the $K$ non-zero balances:

$$\text{MinTransactions}(B) = K - M_{\max}$$

Using a bitmask $S \in \{0, \dots, 2^K - 1\}$ to represent subsets of active participants:
1. **Subset Sum Precomputation:** Compute $\text{sum}[S] = \sum_{i \in S} b_i$ in $O(2^K)$ time using least-significant-bit decomposition.
2. **Optimal Partition Recurrence:** Define $dp[S]$ as the maximum number of disjoint zero-sum subsets contained within mask $S$:
   $$dp[S] = \begin{cases} \max_{i \in S} \big(dp[S \setminus \{i\}]\big) + \mathbb{I}[\text{sum}[S] = 0], & \text{if } S \neq \emptyset \\ 0, & \text{if } S = \emptyset \end{cases}$$
3. **Path Reconstruction & Transfer Generation:** Backtrack through parent pointers to extract the $M_{\max}$ minimal zero-sum components. Within each minimal component of size $s$, settle balances linearly in exactly $s - 1$ transfers.

#### Complexity & Polyglot Execution Trade-off
* **Time Complexity:** $O(K \cdot 2^K)$ over non-zero balance participants $K$ (space complexity: $O(2^K)$).
* **Why C++20 Instead of Python:** Pure Python's bytecode interpreter overhead makes $2^K$ state transitions sluggish as $K$ grows. Compiling `solver.cpp` with `g++ -O3 -std=c++20` executes bitwise transitions in native CPU registers—clearing typical group sizes ($K \le 18$) in sub-millisecond time while keeping the web layer clean and expressive in Python.

---

## 4. Key Architectural Decisions (ADR Summary)

| Layer | Technology / Pattern | Rationale & Trade-offs |
| :--- | :--- | :--- |
| **Optimization Engine** | **C++20 Binary (`-O3`) via Subprocess** | Provides native execution speed and predictable memory layout for Bitmask DP without introducing C-extension build fragility (`pybind11`/`ctypes`) into the Python package tree. |
| **Backend Runtime** | **FastAPI + Uvicorn (Python 3.12)** | Automatic OpenAPI schema generation, strict Pydantic input validation, and clean async HTTP handling with minimal boilerplate. |
| **Frontend Visualization** | **Custom SVG Debt Graph (React)** | Renders directed settlement flows directly in the DOM with zero heavy charting-library bundle bloat, maintaining crisp vector scaling on mobile viewports. |
| **Cross-Platform Deployment** | **Docker (`python:3.12-slim`) on Render** | Eliminates host-architecture mismatches (Apple Silicon `arm64` macOS binaries cannot execute on cloud Linux `x86_64` servers) by compiling `solver.cpp` cleanly inside the image build step. |
| **Environment Routing** | **`VITE_API_URL` + `FRONTEND_URL`** | Allows identical source code to run seamlessly in local development (`127.0.0.1:8000` / `localhost:5173`) and cloud production (Render / Vercel) without code edits. |

---

## 5. Repository Structure

```text
Expense-Splitter/
├── README.md                                  # System architecture, math, & setup documentation
├── backend/                                   # FastAPI service, C++20 solver, tests, & Docker config
│   ├── Dockerfile                             # Linux container build: installs g++, compiles solver.cpp, starts Uvicorn
│   ├── main.py                                # REST API endpoints, CORS middleware, ledger logic, & solver IPC bridge
│   ├── solver.cpp                             # C++20 Bitmask DP debt-minimization engine
│   ├── requirements.txt                       # Pinned Python runtime dependencies
│   ├── test_*.py                              # Automated pytest suite verifying ledger invariants & solver accuracy
│   └── .env                                   # Local environment secrets (gitignored)
└── frontend/                                  # React + Vite single-page application
    ├── index.html                             # SPA root document
    ├── package.json                           # Frontend dependencies & Vite build scripts
    ├── vite.config.js                         # Bundler configuration
    └── src/
        ├── main.jsx                           # React DOM mount point
        ├── App.jsx                            # Auth flow, session state, group switcher, & API integration
        └── components/
            ├── ExpenseSection.jsx             # Expense creation, inline editing, deletion, & split validation
            └── BalancesAndGraph.jsx           # Net balance breakdown, minimal settlements, & SVG Debt Graph
```

---

## 6. Verification & Automated Testing

Backend correctness is enforced via an automated `pytest` suite covering:
* **Zero-Drift Arithmetic Invariants:** Confirms uneven multi-way splits distribute remainder paise deterministically with zero rounding loss.
* **Mutation Consistency:** Verifies that adding, editing, and deleting expenses leaves net balances strictly equal to zero in aggregate.
* **C++ Solver Optimality:** Validates exact minimum-edge partitioning on edge cases including disjoint zero-sum subgroups, already-settled groups, single-payer groups, and complex cyclic debts.

Run the full verification suite locally:
```bash
cd backend
pytest -v
```

---

## 7. Local Development Setup

### Prerequisites
* **Python 3.12+**, **Node.js 18+**, and a **C++20-compliant compiler (`g++` or `clang++`)**
* A configured **Supabase** project (URL + Service Key)

### 1. Clone the Repository
```bash
git clone [https://github.com/akshanshj-2112/Expense-Splitter.git](https://github.com/akshanshj-2112/Expense-Splitter.git)
cd Expense-Splitter
```

### 2. Configure & Run the Backend
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Compile the C++20 optimization binary for your local OS/architecture
g++ -O3 -std=c++20 solver.cpp -o solver

# Configure local environment variables
cat <<EOF> .env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_service_key
EOF

# Start the FastAPI server ([http://127.0.0.1:8000](http://127.0.0.1:8000))
uvicorn main:app --reload
```

### 3. Configure & Run the Frontend
In a separate terminal:
```bash
cd frontend
npm install
npm run dev
```
The application will be available at `http://localhost:5173` and automatically falls back to `http://127.0.0.1:8000` when `VITE_API_URL` is unset.

---

## 8. Production Deployment & CI/CD Pipeline

Both tiers deploy automatically on every push to `main`:

* **Backend (Render · Docker):**
  * **Root Directory:** `backend`
  * **Build Process:** `Dockerfile` pulls `python:3.12-slim`, installs `g++`, installs Python dependencies, compiles `solver.cpp` natively for Linux (`-O3 -std=c++20`), and launches `uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}`.
  * **Required Env Vars:** `SUPABASE_URL`, `SUPABASE_KEY`, `FRONTEND_URL`.
* **Frontend (Vercel · Vite):**
  * **Root Directory:** `frontend`
  * **Build Process:** Static production bundle generated by Vite and served over Vercel's Edge CDN.
  * **Required Env Vars:** `VITE_API_URL=https://expense-splitter-4678.onrender.com`.

---

## 9. Known Engineering Trade-offs & Roadmap

### Current Scaling Boundaries
* **Exact Solver Scaling Ceiling:** Because Bitmask DP runs in $O(K \cdot 2^K)$ time and $O(2^K)$ memory, exact solving is ideal for real-world trip/hostel groups ($K \le 20$ non-zero participants). For enterprise-scale ledgers ($K > 20$), the planned production mitigation is a hybrid threshold: execute exact Bitmask DP for $K \le 18$ and gracefully degrade to an $O(K \log K)$ priority-queue greedy settlement for larger groups.

### Upcoming Milestones (Week 4)
* **Hybrid Solver Fallback:** Automatic C++ switching between Bitmask DP ($K \le 18$) and max-heap greedy matching ($K > 18$) to guarantee bounded tail latency at any group size.
* **UPI Deep-Links & Dynamic QR Settlement:** Generate RFC-compliant `upi://pay` URIs and scannable QR codes pre-filled with exact settlement amounts directly from minimized debt edges.
* **Shadow / Guest Members:** Allow adding non-registered participants to a group ledger with seamless claim-on-signup merging.
* **Stateless JWT Auth Hardening:** Harden session management with short-lived signed JWTs and refresh rotation.