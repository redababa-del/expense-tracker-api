# Expense Tracker API

A REST API for managing expenses across multiple users : adding, viewing, updating, and deleting expenses, plus aggregated stats by category and by month.

Each user can only access and manage their own expenses, protected by JWT authentication.

Built with **FastAPI** and **PostgreSQL**.

## Database setup

1. Install PostgreSQL and create a database named `expenses` (via pgAdmin or the command line).
2. Create a `.env` file at the root of the project with the following content:

```
DB_HOST=localhost
DB_NAME=expenses
DB_USER=postgres
DB_PASSWORD=your_password
```

⚠️ This file should never be pushed to GitHub (it's already excluded via `.gitignore`).

## Installation

```bash
pip install fastapi uvicorn psycopg2-binary python-dotenv "passlib[bcrypt]" "python-jose[cryptography]"
```

## Running the project

1. Create the tables (only needs to be done once):
```bash
python database.py
```

2. Start the server:
```bash
python -m uvicorn main:app --reload
```

3. Open the interactive docs: [http://localhost:8000/docs](http://localhost:8000/docs)

## Authentication

Most routes require a valid JWT token.

1. Create an account with `POST /register`.
2. Log in with `POST /login` to receive an `access_token`.
3. On `/docs`, click **Authorize** and paste the token to test protected routes.
4. Outside `/docs`, send the token in the `Authorization` header as `Bearer <token>`.

A user can only view, update, or delete their own expenses. Accessing another user's data returns `403 Forbidden`, even with a valid token.

## Available routes

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/register` | No | Create a new user account |
| POST | `/login` | No | Log in and receive a JWT token |
| GET | `/expenses` | Yes | List all expenses |
| GET | `/expenses/{id}` | Yes | Get a specific expense (owner only) |
| GET | `/expenses/user/{user_id}` | Yes | List expenses for a user (self only) |
| GET | `/expenses/user/{user_id}/total` | Yes | Total expenses for a user (self only) |
| POST | `/expenses` | No | Create a new expense |
| PUT | `/expenses/{id}` | Yes | Update an expense (owner only) |
| DELETE | `/expenses/{id}` | Yes | Delete an expense (owner only) |
| GET | `/stats/category` | No | Total expenses by category |
| GET | `/stats/month` | No | Total expenses by month |

## Project structure

```
expense-tracker/
├── main.py         # API routes
├── database.py      # Connection and SQL queries
├── models.py        # Pydantic models
├── auth.py          # Password hashing and JWT logic
├── .env              # Environment variables (not versioned)
└── .gitignore
```