# Expense Tracker MCP Server

An AI-powered expense management backend built using **Python, FastMCP, SQLite, and the Model Context Protocol (MCP)**. It enables AI assistants to record expenses, retrieve transaction history, and generate spending summaries through natural-language interactions.

## 1. Project Overview

The Expense Tracker MCP Server connects an AI assistant with a structured expense-management system.

Instead of manually interacting with a database or application interface, users can ask an MCP-compatible AI assistant to:

- Record daily expenses.
- Retrieve expenses for a particular date range.
- Calculate total spending.
- Generate category-wise expense summaries.
- Access predefined expense categories and subcategories.

The server exposes these capabilities through MCP tools and resources, allowing compatible AI clients to interact with the expense database.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Core programming language |
| FastMCP | MCP server implementation |
| SQLite | Lightweight relational database |
| aiosqlite | Asynchronous database operations |
| JSON | Expense category configuration |
| HTTP | Communication transport |

## 3. System Architecture

The project follows an MCP-based client-server architecture.

### Architecture Flow

```text
          USER
            |
            v
      AI ASSISTANT
     (MCP Client)
            |
            v
     MCP PROTOCOL
            |
            v
    FASTMCP SERVER
            |
     +------+------+
     |      |      |
     v      v      v
   Add    List   Summarize
 Expense Expenses Expenses
     |      |      |
     +------+------+
            |
            v
       aiosqlite
            |
            v
       SQLite DB
       (expenses)
```

### How It Works

1. The user provides an expense-related request to an MCP-compatible AI assistant.
2. The AI assistant identifies the appropriate MCP tool.
3. The request is forwarded to the FastMCP server.
4. The server executes the corresponding Python function.
5. The function interacts with the SQLite database.
6. The server returns the result to the AI assistant.
7. The assistant presents the information in a human-readable format.

## 4. Project Structure

```text
mcp_server/
│
├── main.py
│   └── Main application and MCP server implementation
│
├── categories.json
│   └── Expense categories and subcategories
│
├── expenses.db
│   └── Database file included in the repository
│
├── pyproject.toml
│   └── Project metadata and dependencies
│
├── uv.lock
│   └── Locked dependency versions
│
└── .gitignore
    └── Git exclusion rules
```

## 5. Core Functionalities

### 5.1 Add Expense

**MCP Tool:** `add_expense`

Allows the AI assistant to record a new expense in the SQLite database.

Parameters:

| Parameter | Description |
|---|---|
| `date` | Date of the expense |
| `amount` | Expense amount |
| `category` | Main expense category |
| `subcategory` | Optional expense subcategory |
| `note` | Optional description |

Example:

```json
{
  "date": "2026-12-20",
  "amount": 500,
  "category": "food",
  "subcategory": "groceries",
  "note": "Monthly grocery shopping"
}
```

Expected successful response:

```json
{
  "status": "success",
  "id": 1,
  "message": "Expense added successfully"
}
```

### 5.2 List Expenses

**MCP Tool:** `list_expenses`

Retrieves expense records within an inclusive date range.

Parameters:

- `start_date`: Beginning of the date range.
- `end_date`: End of the date range.

Example:

```json
{
  "start_date": "2026-12-01",
  "end_date": "2026-12-20"
}
```

The returned records include:

- Expense ID
- Date
- Amount
- Category
- Subcategory
- Note

Results are ordered by date in descending order.

### 5.3 Summarize Expenses

**MCP Tool:** `summarize`

Generates spending summaries grouped by expense category.

Parameters:

- `start_date`: Beginning of the reporting period.
- `end_date`: End of the reporting period.
- `category`: Optional category filter.

Example:

```json
{
  "start_date": "2026-12-01",
  "end_date": "2026-12-20",
  "category": "food"
}
```

Example response:

```json
[
  {
    "category": "food",
    "total_amount": 2500,
    "count": 8
  },
  {
    "category": "transport",
    "total_amount": 1200,
    "count": 5
  }
]
```

The summary provides:

- Total spending per category.
- Number of transactions per category.
- Spending categories ranked by total expenditure.

### 5.4 Expense Categories Resource

**MCP Resource:** `expense:///categories`

Provides structured JSON data containing predefined expense categories and their respective subcategories.

The `categories.json` file organizes expenses into categories such as:

- Food
- Transport
- Housing
- Utilities
- Health
- Education
- Entertainment
- Shopping
- Subscriptions
- Personal Care
- Gifts and Donations
- Finance and Fees
- Business
- Travel
- Home
- Pet
- Taxes
- Investments
- Miscellaneous

Each category contains relevant subcategories to support more granular expense classification.

## 6. Database Design

The project uses SQLite to store expense records.

### Expenses Table

| Column | Data Type | Description |
|---|---|---|
| `id` | INTEGER | Primary key, auto-increment |
| `date` | TEXT | Expense date |
| `amount` | REAL | Expense amount |
| `category` | TEXT | Main expense category |
| `subcategory` | TEXT | Optional subcategory |
| `note` | TEXT | Additional description |

### Database Initialization

The database table is automatically initialized when the application starts.

The implementation also enables SQLite Write-Ahead Logging (WAL) mode.

Database operations are performed asynchronously using `aiosqlite`.

**Storage note:** The current implementation uses Python's temporary directory to determine the database location. Consequently, the database location may differ across operating systems, and temporary-file cleanup can affect data persistence. The `expenses.db` file in the repository is not automatically selected by the current database-path configuration.

## 7. Installation and Setup

### Prerequisites

- Python 3.11 or later.
- Git.
- uv package manager.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sachin-kumar-ds/mcp_server.git
```

### Step 2: Navigate to the Project

```bash
cd mcp_server
```

### Step 3: Install Dependencies

```bash
uv sync
```

This installs the dependencies defined in `pyproject.toml`.

### Step 4: Run the Server

```bash
uv run python main.py
```

The MCP server starts using HTTP transport.

Default configuration:

```text
Host: 0.0.0.0
Port: 8000
```

## 8. MCP Client Configuration

The server can be connected to an MCP-compatible client.

For an HTTP-capable MCP client that supports URL-based server configuration, use:

```json
{
  "mcpServers": {
    "expense-tracker": {
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

The server must be running before the client connects. The exact configuration format can vary between MCP clients.

## 9. Example Natural Language Interactions

Once connected, users can interact with the expense tracker through natural language.

**Adding an expense**

> Add ₹500 to my food expenses for groceries today.

**Retrieving transactions**

> Show me all my expenses from December 1 to December 20.

**Generating spending summaries**

> Summarize my expenses category-wise for this month.

**Category-based filtering**

> How much have I spent on transportation this month?

These examples illustrate how an AI assistant can translate natural-language requests into structured MCP tool calls.

## 10. Key Technical Concepts Demonstrated

This project demonstrates practical implementation of:

1. **Model Context Protocol (MCP):** Exposing backend functionality to AI assistants through standardized tools and resources.
2. **FastMCP:** Creating and registering MCP tools and resources.
3. **Asynchronous Programming:** Managing database operations using asynchronous Python functions.
4. **Database Integration:** Implementing CRUD-oriented expense recording and retrieval using SQLite.
5. **SQL Aggregation:** Using `SUM()`, `COUNT()`, and `GROUP BY` for expense analytics.
6. **Structured Data Management:** Organizing expense classifications using JSON.
7. **Client-Server Communication:** Connecting AI applications with external backend functionality.

## 11. Current Scope and Future Improvements

The current implementation focuses on recording, retrieving, and summarizing expenses.

Potential improvements include:

- Persistent database storage with configurable database paths.
- Expense update and deletion functionality.
- Monthly and yearly spending reports.
- Budget creation and budget tracking.
- Spending-limit alerts.
- Advanced expense analytics.
- Input validation and improved error handling.
- User authentication and multi-user expense management.
- Automated expense categorization using LLMs.
- Integration with financial dashboards.

## 12. Project Information

| Detail | Information |
|---|---|
| Project | Expense Tracker MCP Server |
| Language | Python |
| MCP Framework | FastMCP |
| Database | SQLite |
| Database Library | aiosqlite |
| Transport | HTTP |
| Python Requirement | 3.11+ |
| Version | 0.1.0 |
| Repository | [GitHub – mcp_server](https://github.com/sachin-kumar-ds/mcp_server) |

## 13. Conclusion

The Expense Tracker MCP Server demonstrates how the Model Context Protocol can bridge AI assistants and traditional backend applications.

By exposing database operations as MCP tools and structured information as resources, the project enables an AI assistant to interact with an expense-management system without requiring users to write SQL queries or manually operate the database.

It serves as a practical implementation of MCP-based backend integration and provides a foundation for developing more advanced AI-powered personal finance applications.
