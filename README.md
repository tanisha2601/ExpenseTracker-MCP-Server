# 💰 ExpenseTracker MCP Server

A lightweight **Model Context Protocol (MCP) server for expense tracking**, built with Python, FastMCP, SQLite, and aiosqlite. It enables AI assistants to add expenses, retrieve expense records, and summarize spending through MCP tools.

**GitHub Repository:** [ExpenseTracker-MCP-Server](https://github.com/tanisha2601/ExpenseTracker-MCP-Server)

---

## 📌 Overview

ExpenseTracker MCP Server provides a simple way for AI assistants to interact with expense data through the Model Context Protocol (MCP).

It supports:

- Adding expense records
- Retrieving expenses within a specified date range
- Summarizing spending by category
- Accessing expense categories through an MCP resource

Expense data is stored in an SQLite database, with automatic database initialization on first use.

## ✨ Features

- **MCP Integration:** Exposes expense-management functionality through MCP tools.
- **Asynchronous Operations:** Uses FastMCP and aiosqlite for asynchronous database access.
- **Automatic Database Initialization:** Creates the required database and tables when needed.
- **Expense Management:** Add and retrieve expense records.
- **Spending Summaries:** Calculate category-wise spending totals.
- **Category Resource:** Provides expense categories in JSON format.
- **Lightweight Architecture:** Uses SQLite without requiring a separate database server.

## 🛠️ Tech Stack

- **Language:** Python
- **MCP Framework:** FastMCP
- **Database:** SQLite
- **Async Database Library:** aiosqlite
- **Dependency Management:** uv

## 📁 Project Structure

```text
ExpenseTracker-MCP-Server/
├── main.py
├── categories.json
├── pyproject.toml
├── uv.lock
├── .python-version
├── README.md
└── .gitignore
```

## ⚙️ Setup and Installation

### Prerequisites

Install the following:

- Python version specified by the project
- Git
- uv

**Install uv on Windows (PowerShell):**

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

Verify the installation:

```powershell
uv --version
```

### 1. Clone the repository

```bash
git clone https://github.com/tanisha2601/ExpenseTracker-MCP-Server.git
cd ExpenseTracker-MCP-Server
```

### 2. Install dependencies

Install the dependencies defined in the project configuration and lockfile:

```bash
uv sync
```

### 3. Run the MCP development server

```bash
uv run fastmcp dev main.py
```

This starts the FastMCP development interface, allowing you to inspect and test the server's MCP capabilities.

**Note:** The MCP Inspector is intended for development and testing. For integration with another MCP client, configure the server using the appropriate STDIO command and client configuration.

## 🚀 Available MCP Tools

### ➕ `add_expense`

Adds a new expense record.

**Parameters**

| Parameter | Description |
|---|---|
| `date` | Date of the expense |
| `amount` | Expense amount |
| `category` | Expense category |
| `subcategory` | Optional subcategory |
| `note` | Optional description or note |

**Returns:** A JSON response indicating success or failure.

### 📄 `list_expenses`

Retrieves expense records within a specified date range.

**Parameters**

- `start_date` — Beginning of the date range
- `end_date` — End of the date range

**Returns:** A list of matching expense records.

### 📊 `summarize`

Generates a summary of spending over a specified date range.

**Parameters**

- `start_date` — Beginning of the date range
- `end_date` — End of the date range
- `category` — Optional category filter

**Returns:** Aggregated spending totals.

## 📦 MCP Resource

### `expense:///categories`

Provides expense categories in JSON format.

- Loads categories from the configured JSON file when available.
- Falls back to default categories when supported by the implementation.

## 🗄️ Database

The application uses SQLite to store expense records.

- Database initialization is performed automatically on first use.
- A separate database server is not required.
- The database location is determined by the application configuration.

## 🧪 Testing

Run the development server:

```bash
uv run fastmcp dev main.py
```

Use the MCP Inspector to connect to the server, discover its tools, and test supported operations.

Recommended checks:

1. List existing expenses.
2. Add a sample expense.
3. Retrieve expenses for a date range.
4. Generate a spending summary.
5. Read the categories resource.

## 🔒 Security Notes

- Do not commit passwords, API keys, access tokens, or `.env` files.
- Keep local database files and machine-specific MCP configuration out of version control when appropriate.
- Use test data when experimenting with expense-management tools.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes.
4. Test your changes.
5. Commit and push your branch.
6. Open a Pull Request.

## 📄 License

No license has been specified yet. If you intend to allow others to reuse or modify this project, consider adding an appropriate open-source license.

---

**Developed by Tanisha**
