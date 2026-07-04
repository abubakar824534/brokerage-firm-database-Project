<p align="center">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-SQL_Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LLM-Groq_Llama_3.3_70B-F55036?style=for-the-badge&logo=meta&logoColor=white"/>
  <img src="https://img.shields.io/badge/UI-Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Platform-Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white"/>
</p>

<h1 align="center">📊 PSX Market Analyst Desk</h1>
<h3 align="center">Brokerage Firm Database + AI-Powered Query Engine</h3>
<p align="center"><em>A fully normalized (0NF → 3NF) database system for Pakistan Stock Exchange with natural language SQL querying, multi-layer security, and a dark-themed terminal UI.</em></p>

---

## 🎯 Project Overview

This project implements a **complete brokerage firm database system** for the **Pakistan Stock Exchange (PSX)**, featuring:

- **23 normalized relational tables** (fully compliant with 3NF)
- **AI-powered natural language → SQL** query engine using LangChain + Groq
- **4-layer SQL injection defense** system
- **Dark-themed Gradio terminal UI** with live KSE-100 data, session history, and animated loading states
- **Real PSX domain data** — tickers (HBL, OGDC, LUCK, INDU), regulators (SECP, OGRA, NEPRA), and analyst firms

> 🏫 **University Final Project** Developed as a second-semester Database Systems project by Tayyab Ahmed and Muhammad Abubakar Abdulghani.

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        GRADIO UI (Phase 4)                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                       │
│  │ TERMINAL │  │ SQL LAB  │  │  SYSTEM  │   Dark HUD Theme      │
│  │  Tab     │  │  Tab     │  │  Tab     │   Live KSE-100 Ticker │
│  └────┬─────┘  └────┬─────┘  └──────────┘   Animated Loading    │
│       │              │                                           │
├───────┴──────────────┴───────────────────────────────────────────┤
│                   SECURITY LAYER (Phase 3)                       │
│  ┌─────────────┐ ┌──────────┐ ┌───────────┐ ┌────────────────┐  │
│  │ Blocklist   │ │ Read-Only│ │ Output    │ │ Hardened       │  │
│  │ Filter      │ │ DB Mode  │ │ Validator │ │ System Prompt  │  │
│  └─────────────┘ └──────────┘ └───────────┘ └────────────────┘  │
├──────────────────────────────────────────────────────────────────┤
│                    SQL AGENT (Phase 2)                            │
│  User Question → LangChain Agent → Groq LLM → SQL → Results     │
│  Model: llama-3.3-70b-versatile │ Temp: 0 │ Max Iterations: 12  │
├──────────────────────────────────────────────────────────────────┤
│                   SQLite DATABASE (Phase 1)                      │
│  23 Tables │ 231 Records │ Full FK Enforcement │ 3NF Normalized  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

| File | Description |
|------|-------------|
| `Group07.ipynb` | 📓 **Main notebook** — complete source code (all 4 phases) |
| `Group07_Report.pdf` | 📄 Final project report with ER diagrams, normalization steps, and analysis |
| `Deliverable 1 — Report (Group07_Report.pdf).docx` | 📝 Editable report document |
| `Deliverable 2 — Source Code (Group07.ipynb).ipynb` | 📓 Deliverable copy of the notebook |
| `Brokerage_DB_Normalization_0NF_to_3NF.docx` | 📊 Detailed normalization walkthrough (0NF → 1NF → 2NF → 3NF) |
| `0 nf to 3 nf.pdf` | 📋 Normalization reference (PDF version) |
| `erd diagram of brokerage frm.drawio` | 🗺️ Entity-Relationship Diagram (open with [draw.io](https://draw.io)) |
| `db_final_project.pdf` | 📑 Additional project documentation |
| `Group07_Video.mp4` | 🎥 Project demonstration video |

---

## 🗄️ Database Schema — 23 Tables

The database is organized into **8 logical groups**:

| Group | Tables | Purpose |
|-------|--------|---------|
| 📈 **Market** | `Equities`, `Sectors`, `MarketIndices` | PSX-listed stocks, sector classification, index tracking |
| 🔬 **Research** | `FundamentalMetrics`, `EarningsProjections` | EPS, P/E, ROE, analyst targets & recommendations |
| 💹 **Price** | `DailyPriceHistory`, `DividendHistory`, `CorporateActions` | OHLCV candles, dividend payouts, splits & mergers |
| 👥 **Clients** | `Clients`, `TradingAccounts`, `Watchlists` | Investor profiles, Cash/Margin accounts, price alerts |
| 📋 **Trading** | `Orders`, `Transactions`, `OrderExecutions` | Buy/Sell orders, settlement records, execution linking |
| 🏢 **Operations** | `Employees`, `Branches`, `AccountBrokers` | Brokers, managers, branch offices, commission splits |
| 💰 **Finance** | `FundTransfers`, `LinkedBankAccounts` | Deposits, withdrawals, verified IBANs |
| 🔐 **Auth & Audit** | `UserCredentials`, `UserSessions`, `AuditLogs` | Hashed passwords, session tokens, security event logs |

### Key Design Features

- ✅ **Full 3NF compliance** — no transitive or partial dependencies
- ✅ **Foreign key enforcement** — `PRAGMA foreign_keys = ON`
- ✅ **CHECK constraints** — e.g., `cash_balance >= 0`, `status IN ('Pending','Filled','Cancelled')`
- ✅ **Composite primary keys** — `AccountBrokers(account_id, employee_id)`
- ✅ **231 mock records** with realistic Pakistani market data

---

## 🤖 AI Query Engine (Phase 2)

Ask questions in **plain English** — the AI converts them to SQL automatically:

```
💬 "Show me the top 5 equities by ROE with a Buy recommendation"
💬 "Which clients have margin accounts with balance over 500,000?"  
💬 "Total brokerage fees collected per equity"
💬 "List all branches in Punjab with their employee count"
```

### How It Works

```
User Question
     │
     ▼
┌─────────────────┐
│ LangChain Agent  │ ← Prompt with full 23-table schema
│ (openai-tools)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Groq LLM       │ ← llama-3.3-70b-versatile
│  Temperature: 0  │ ← Deterministic SQL generation
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ SQL Validation   │ ← SELECT-only, sensitive column blocking
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ SQLite Execution │ ← Read-only connection (mode=ro)
└────────┬────────┘
         │
         ▼
   Formatted Answer + Summary
```

---

## 🛡️ 4-Layer Security (Phase 3)

| Layer | Defense | What It Does |
|-------|---------|--------------|
| **Layer 1** | 🚫 Keyword Blocklist | Blocks `DROP`, `DELETE`, `INSERT`, `UPDATE`, `ALTER` pre-LLM |
| **Layer 2** | 🔒 Read-Only Database | SQLite `mode=ro` URI — writes rejected at driver level |
| **Layer 3** | 🔍 Output Validator | Blocks access to `password_hash`, `session_token`, `cnic`, `locked_until` |
| **Layer 4** | 🧠 Hardened Prompt | System prompt instructs agent: SELECT-only, no credential exposure |

```
✅ Layer 3 confirmed — write rejected at driver level
   Error: (sqlite3.OperationalError) attempt to write a readonly database
```

---

## 🎨 Terminal UI (Phase 4)

A **dark-themed, HUD-style** Gradio interface with 3 tabs:

| Tab | Features |
|-----|----------|
| **`[ TERMINAL ]`** | Natural language input, formatted answer output, AI summary badge, session history panel, API key pool status |
| **`[ SQL LAB ]`** | Generated SQL viewer, schema reference table, key rotation protocol display |
| **`[ SYSTEM ]`** | Architecture details, multi-key rotation system info, security constraints |

### UI Highlights

- 🎯 **Live KSE-100 ticker** pulled from the database
- ⚡ **Animated loading overlay** with step-by-step progress indicator
- 🔄 **Auto key rotation** — seamless failover across multiple Groq API keys
- 📜 **Result history panel** — scrollable log of past queries & answers
- 🎨 **Markdown table → HTML** renderer for clean data presentation

---

## 🚀 Getting Started

### Prerequisites

- [Google Colab](https://colab.research.google.com/) account
- [Groq API key(s)](https://console.groq.com/) — free tier available

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Brokerage-firm-database-Project.git
   ```

2. **Open `Group07.ipynb` in Google Colab**

3. **Add your Groq API key(s) to Colab Secrets:**
   - Go to 🔑 Secrets (left sidebar)
   - Add `GROQ_API_KEY_1` (and optionally `GROQ_API_KEY_2`, `GROQ_API_KEY_3` for rotation)

4. **Run all cells sequentially:**
   - **Phase 1** → Creates the database and inserts mock data
   - **Phase 2** → Sets up the LangChain SQL agent
   - **Phase 3** → Enables security layers
   - **Phase 4** → Launches the Gradio UI with a public share link

---

## 🧪 Normalization Process

The database went through a rigorous normalization process:

```
📋 0NF (Unnormalized)
 │   Flat table with repeating groups, multi-valued attributes
 ▼
📋 1NF (First Normal Form)
 │   Atomic values, unique rows, no repeating groups
 ▼
📋 2NF (Second Normal Form)
 │   Remove partial dependencies on composite keys
 ▼
📋 3NF (Third Normal Form)
     Remove transitive dependencies — every non-key attribute
     depends only on the primary key
```

> 📄 See `Brokerage_DB_Normalization_0NF_to_3NF.docx` for the complete step-by-step breakdown.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Database** | SQLite 3.37+ |
| **Language** | Python 3.10+ |
| **LLM** | Groq — Llama 3.3 70B Versatile |
| **Agent Framework** | LangChain SQL Agent (openai-tools) |
| **UI** | Gradio (Blocks API) |
| **Data Processing** | Pandas, SQLAlchemy |
| **Platform** | Google Colab |
| **Diagram Tool** | draw.io |

---

## 👥 Team — Group 07

University Database Systems Final Project

---

## 📄 License

This project is developed for academic purposes as part of a university course.

---

<p align="center">
  <b>⭐ If you found this project helpful, give it a star!</b>
</p>
