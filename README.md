# JWT Auth Demo

A minimal FastAPI + SQLAlchemy project demonstrating user signup, login, and JWT-protected routes — with a simple HTML/JS frontend to test the whole flow in a browser.

## Features

- User signup with hashed passwords (bcrypt)
- Login that returns a JWT access token
- A protected route (`/auth/me`) that requires a valid token
- A minimal static frontend (`/`) to signup, log in, and call the protected route without needing Postman or curl
- Interactive API docs via Swagger UI (`/docs`)

## Project structure

```
prerna/
├── requirements.txt
├── README.md
└── app/
    ├── __init__.py
    ├── database.py     # DB engine, session, get_db dependency
    ├── models.py        # User table (username, hashed_password)
    ├── schemas.py        # Pydantic request/response models
    ├── auth.py            # password hashing, JWT create/decode, get_current_user
    ├── crud.py             # user database operations
    ├── main.py              # FastAPI app + routes
    └── static/
        └── index.html         # minimal frontend UI
```

## Requirements

- Python 3.10+
- pip

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
```

## Run

```bash
uvicorn app.main:app --reload
```

Server starts at **http://127.0.0.1:8000**

- **http://127.0.0.1:8000/** → minimal browser UI (signup / login / protected route)
- **http://127.0.0.1:8000/docs** → Swagger interactive API docs

A local SQLite file `app.db` is created automatically on first run.

## Endpoints

| Method | Path            | Body                                           | Auth required |
|--------|-----------------|-------------------------------------------------|----------------|
| POST   | `/auth/signup`  | JSON `{"username": "...", "password": "..."}`   | No             |
| POST   | `/auth/login`   | form data `username=...&password=...`           | No             |
| GET    | `/auth/me`      | —                                                | Yes (Bearer token) |

## Using Swagger UI

1. Open `/docs`
2. `POST /auth/signup` → Try it out → enter a username/password → Execute
3. Click the green **Authorize** button (top right) → log in with the same credentials
4. `GET /auth/me` → Try it out → Execute — returns your user info
5. To confirm protection is working: click **Authorize → Logout**, then call `/auth/me` again — expect a `401 Unauthorized`

## Using the browser UI

1. Open `http://127.0.0.1:8000/`
2. Sign up with a username/password
3. Log in with the same credentials — the token is saved automatically (in `localStorage`)
4. Click **"Call /auth/me"** — your user info is displayed
5. Click **"Log out"** then try again — you'll see a 401 error

## Using curl

```bash
curl -X POST http://127.0.0.1:8000/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"username": "asha", "password": "secret123"}'

TOKEN=$(curl -s -X POST http://127.0.0.1:8000/auth/login \
  -d "username=asha&password=secret123" | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

curl http://127.0.0.1:8000/auth/me -H "Authorization: Bearer $TOKEN"
```

## How JWT auth works here

1. **Signup** — password is hashed with bcrypt and stored (plain password is never saved)
2. **Login** — password is checked against the stored hash; if correct, a JWT is created containing the username and an expiry time, signed with a secret key
3. **Protected routes** — the client sends the JWT in the `Authorization: Bearer <token>` header; FastAPI decodes and verifies it via the `get_current_user` dependency, then passes the logged-in user into the route

## Protecting your own routes

Add `Depends(auth.get_current_user)` to any route function:

```python
from . import auth, models

@app.get("/some-protected-route")
def my_route(current_user: models.User = Depends(auth.get_current_user)):
    return {"hello": current_user.username}
```

## Known gotchas

- **bcrypt version conflict**: `passlib==1.7.4` breaks on `bcrypt>=4.1` (raises `AttributeError: module 'bcrypt' has no attribute '__about__'`). `requirements.txt` pins `bcrypt==4.0.1` to avoid this.
- **`ModuleNotFoundError: No module named 'app'`**: make sure you run `uvicorn app.main:app --reload` from the project root (`prerna/`), not from inside the `app/` folder, and that `app/__init__.py` exists.
- Tokens expire after 30 minutes (`ACCESS_TOKEN_EXPIRE_MINUTES` in `app/auth.py`).

## Security notes (before using this for anything real)

- `SECRET_KEY` in `app/auth.py` is hardcoded for learning purposes — move it to an environment variable in production (generate one with `openssl rand -hex 32`)
- The frontend stores the token in `localStorage`, which is simple but vulnerable to XSS; production apps often prefer httpOnly cookies
- No password strength validation, rate limiting, or refresh tokens are implemented — this is a learning project, not a production auth system

## License

For personal learning/practice use.
