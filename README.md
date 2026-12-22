# Expense Tracker API

A REST API for managing personal expenses across multiple users. Users can add, view, update, and delete expenses, as well as retrieve aggregated statistics by category and month.

Each user can only access and manage their own expenses. Authentication is handled using JSON Web Tokens (JWT).

Built with **FastAPI** and **PostgreSQL**.

## Features

- User registration and login.
- Password hashing for secure storage.
- JWT-based authentication.
- Personal expense management (CRUD operations).
- User-specific expense access.
- Total expenses calculation per user.
- Expense statistics by category.
- Monthly expense statistics.
- PostgreSQL database integration.

## Tech Stack

- **Python**
- **FastAPI**
- **PostgreSQL**
- **Psycopg2**
- **Pydantic**
- **JWT Authentication**
- **Passlib**

## Database Setup

1. Install PostgreSQL.
2. Create a database named `expenses` using pgAdmin or the command line.
3. Create a `.env` file at the root of the project:

```env
DB_HOST=localhost
DB_NAME=expenses
DB_USER=postgres
DB_PASSWORD=your_password
```

Never commit your `.env` file to GitHub. Add it to `.gitignore`.

You can use `.env.example` as a template:

```env
DB_HOST=localhost
DB_NAME=expenses
DB_USER=postgres
DB_PASSWORD=your_password
```

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd expense-tracker
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

If you don't have a `requirements.txt` file yet, create one with:

```txt
fastapi
uvicorn
psycopg2-binary
python-dotenv
passlib[bcrypt]
python-jose[cryptography]
```

## Running the Project

1. Create the database tables (only needs to be done once):

```bash
python database.py
```

2. Start the development server:

```bash
python -m uvicorn main:app --reload
```

3. Open the interactive API documentation:

[http://localhost:8000/docs](http://localhost:8000/docs)

You can also access the alternative documentation at:

[http://localhost:8000/redoc](http://localhost:8000/redoc)

## Authentication

Most protected routes require a valid JWT token.

1. Create an account using `POST /register`.
2. Log in using `POST /login` to receive an access token.
3. Open `/docs` and click **Authorize**.
4. Paste your access token.
5. Test the protected routes.

For external requests, include the token in the `Authorization` header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Each user can only view, update, or delete their own expenses.

Accessing another user's expense returns `403 Forbidden`, even with a valid token.

## Available Routes

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/register` | No | Create a new user account |
| POST | `/login` | No | Log in and receive a JWT token |
| GET | `/expenses` | Yes | List the authenticated user's expenses |
| GET | `/expenses/{id}` | Yes | Get a specific expense (owner only) |
| GET | `/expenses/user/{user_id}` | Yes | List expenses for a user (self only) |
| GET | `/expenses/user/{user_id}/total` | Yes | Calculate total expenses for a user (self only) |
| POST | `/expenses` | Yes | Create a new expense |
| PUT | `/expenses/{id}` | Yes | Update an expense (owner only) |
| DELETE | `/expenses/{id}` | Yes | Delete an expense (owner only) |
| GET | `/stats/category` | Depends | Get expense totals by category |
| GET | `/stats/month` | Depends | Get expense totals by month |

**Note:** Update the authentication requirements for the statistics routes to match your implementation. If statistics are user-specific, they should require authentication.

## Example API Request

Create a new expense:

```bash
curl -X POST http://localhost:8000/expenses \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Groceries",
    "amount": 45.50,
    "category": "Food"
  }'
```

Replace the example fields with the fields defined in your actual expense model.

## HTTP Status Codes

The API uses standard HTTP status codes:

| Status Code | Description |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 401 | Missing or invalid authentication token |
| 403 | Access forbidden |
| 404 | Resource not found |
| 422 | Invalid request data |
| 500 | Internal server error |

## Project Structure

```text
expense-tracker/
│
├── main.py           # API routes
├── database.py       # Database connection and SQL queries
├── models.py         # Pydantic models
├── auth.py           # Password hashing and JWT logic
│
├── .env              # Environment variables (not versioned)
├── .env.example      # Environment variable template
├── .gitignore
├── requirements.txt
└── README.md
```

## Future Improvements

- Add automated tests with Pytest.
- Add pagination to expense listing.
- Add filtering by category and date.
- Add Docker support.
- Add database migrations with Alembic.
