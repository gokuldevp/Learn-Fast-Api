# FastAPI Learning Project

This repository is a hands-on guide to FastAPI. It starts with a running application and expands from basic HTTP methods to path parameters, query parameters, Pydantic request models, and field validation.

The example application is in [`main.py`](main.py). It is intended for learning rather than as a production-ready API.

## Table of Contents

- [What you will learn](#what-you-will-learn)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Run the application](#run-the-application)
- [Application overview](#application-overview)
- [Part 1: Your first endpoints](#part-1-your-first-endpoints)
- [Part 2: Path parameters](#part-2-path-parameters)
- [Part 3: Query parameters](#part-3-query-parameters)
- [Part 4: Request bodies with Pydantic](#part-4-request-bodies-with-pydantic)
- [Part 5: Query parameter validation](#part-5-query-parameter-validation)
- [Part 6: Path parameter validation](#part-6-path-parameter-validation)
- [Part 7: Multiple body parameters](#part-7-multiple-body-parameters)
- [Part 8: Pydantic field validation](#part-8-pydantic-field-validation)
- [Testing the API](#testing-the-api)
- [Project structure](#project-structure)
- [Common mistakes and troubleshooting](#common-mistakes-and-troubleshooting)
- [Next steps](#next-steps)

## What you will learn

- Create FastAPI applications and HTTP endpoints.
- Accept path and query parameters.
- Use Python type hints for automatic parsing and validation.
- Validate request data with Pydantic models and `Field`.
- Validate individual parameters with `Query`, `Path`, and `Body`.
- Explore and test endpoints using FastAPI's automatic documentation.

## Prerequisites

- Python 3.10 or newer.
- `pip`.
- A terminal.
- VS Code or another code editor.

Python 3.10+ is recommended because the examples use modern union syntax such as `str | None`.

Windows users can develop in WSL or in PowerShell. WSL setup can be verified with:

```bash
wsl --list --verbose
```

## Installation

Clone the repository and enter the project directory:

```bash
git clone <repository-url>
cd Learn-Fast-Api
```

Create and activate a virtual environment.

### macOS or Linux / WSL

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Windows PowerShell

```powershell
py -m venv venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The activation command for the virtual environment is:

- macOS/Linux/WSL: `source venv/bin/activate`
- Windows PowerShell: `venv\Scripts\Activate.ps1`
- Windows Command Prompt: `venv\Scripts\activate.bat`

You will know the environment is active when the terminal prompt begins with `(venv)`.

## Run the application

From the project root, run:

```bash
uvicorn main:app --reload
```

- `main` is the Python module name: `main.py`.
- `app` is the FastAPI instance created in `main.py`.
- `--reload` restarts the server when source files change.

Useful development options:

```bash
# Run on a different port
uvicorn main:app --reload --port 8080

# Make the app accessible from other devices on the network
uvicorn main:app --reload --host 0.0.0.0

# Run without reload mode
uvicorn main:app

# Run with multiple worker processes
uvicorn main:app --workers 4
```

Open:

- Application: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Swagger UI: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- ReDoc: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)
- OpenAPI JSON: [http://127.0.0.1:8000/openapi.json](http://127.0.0.1:8000/openapi.json)

Stop the server with `Ctrl+C`.

## Application overview

The repository includes the following example endpoints:

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Return a GET success message |
| `POST` | `/` | Return a POST success message |
| `PUT` | `/` | Return a PUT success message |
| `GET` | `/user` | Return a user message |
| `GET` | `/user/me` | Static route for the current user |
| `GET` | `/user/item` | Demonstrate required and optional query parameters |
| `GET` | `/user/{user_id}` | Demonstrate a dynamic string path parameter |
| `POST` | `/user/{user_id}` | Demonstrate a dynamic integer path parameter |
| `GET` | `/user/adult/{age}` | Demonstrate custom endpoint logic |
| `POST` | `/create_item` | Create an item from a Pydantic model |
| `PUT` | `/update_item/{item_id}` | Combine a path, body, and query parameter |
| `GET` | `/friend` | Demonstrate query parameter metadata and string validation |
| `GET` | `/friends` | Demonstrate repeated integer query parameters |
| `GET` | `/friends/hidden` | Demonstrate an endpoint hidden from the OpenAPI schema |
| `GET` | `/friends/{friend_id}` | Demonstrate numeric path validation |
| `POST` | `/create_item_with_body/{item_id}` | Demonstrate multiple body parameters |
| `POST` | `/create_user_with_field` | Demonstrate Pydantic `Field` validation |

# Part 1: Your first endpoints

FastAPI uses Python type hints to identify, parse, and validate request data. It also creates interactive API documentation automatically.

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/", description="This is a GET request")
async def get_request():
    return {"message": "This is a GET request"}
```

Endpoints can be synchronous or asynchronous. Use `async def` for endpoint code that awaits asynchronous I/O, such as async database or HTTP calls. A normal `def` is also valid and may be preferable for synchronous work.

FastAPI maps decorators to HTTP operations:

| Decorator | Typical use |
|---|---|
| `@app.get()` | Read data |
| `@app.post()` | Create data |
| `@app.put()` | Replace or update data |
| `@app.patch()` | Partially update data |
| `@app.delete()` | Delete data |

The examples in this repository include:

```python
@app.post("/", description="This is a POST request")
async def post_request():
    return {"message": "This is a POST request"}


@app.put("/", description="This is a PUT request")
async def put_request():
    return {"message": "This is a PUT request"}
```

# Part 2: Path parameters

Values placed in the URL path are path parameters. FastAPI uses the parameter name and type annotation to match and validate the value.

```python
@app.get("/user/{user_id}")
async def get_item(user_id: int):
    return {"message": user_id}
```

The request `/user/25` returns `25` as an integer. `/user/not-a-number` is rejected with an HTTP 422 validation error.

Declare static paths before dynamic paths when they share a prefix:

```python
@app.get("/user/me")
async def get_current_user():
    return {"message": "This is a GET request for current user"}


@app.get("/user/{user_id}")
async def get_item(user_id: int):
    return {"message": user_id}
```

An endpoint can contain ordinary Python logic:

```python
class User:
    def __init__(self, age: int):
        self.age = age

    def is_adult(self) -> str:
        if self.age < 0:
            return "Invalid age"
        if self.age >= 18:
            return "User is adult"
        return "User is not adult"


@app.get("/user/adult/{age}")
async def get_is_user_adult(age: int):
    user = User(age)
    return {"message": user.is_adult()}
```

# Part 3: Query parameters

A function parameter that is not in the path is treated as a query parameter.

```python
@app.get("/user/item")
async def get_user_item(user_id: int, item_id: int | None = None):
    if item_id is not None:
        return {"message": f"User ID: {user_id}, Item ID: {item_id}"}
    return {"message": f"User ID: {user_id}"}
```

Examples:

```text
/user/item?user_id=123
/user/item?user_id=123&item_id=456
```

- `user_id: int` is required.
- `item_id: int | None = None` is optional and defaults to `None`.
- FastAPI validates the supplied values and converts integers from strings.
- Missing required parameters result in HTTP 422.

For a default value:

```python
async def get_item(item_type: str = "Cloths"):
    return {"item_type": item_type}
```

# Part 4: Request bodies with Pydantic

Pydantic models describe JSON request and response data. FastAPI validates incoming JSON before the endpoint runs.

```python
from pydantic import BaseModel


class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
```

Use the model as a parameter to accept JSON in the request body:

```python
@app.post("/create_item")
async def create_item(item: Item):
    item_dict = item.model_dump()
    tax = item_dict["tax"] or item_dict["price"]
    item_dict["total_price"] = item_dict["price"] + tax
    return {"item": item_dict, "message": "Item created successfully"}
```

Example JSON body:

```json
{
  "name": "Notebook",
  "description": "A lined notebook",
  "price": 12.50,
  "tax": 1.25
}
```

Path, query, and body parameters can be used together:

```python
@app.put("/update_item/{item_id}")
async def update_item(
    item_id: int,
    item: Item,
    item_type: str = "Cloths",
):
    item_dict = item.model_dump()
    item_dict["type"] = item_type
    item_dict["item_id"] = item_id
    tax = item_dict["tax"] or item_dict["price"]
    item_dict["total_price"] = item_dict["price"] + tax
    return {"item": item_dict, "message": "Item updated successfully"}
```

The `model_dump()` method is Pydantic v2's way to convert a model to a Python dictionary.

# Part 5: Query parameter validation

`Query` adds validation constraints and OpenAPI metadata.

```python
from fastapi import Query


@app.get("/friend")
async def get_friend(
    friend_id: str | None = Query(
        None,
        min_length=1,
        max_length=100,
        description="Friend identifier",
        title="Friend ID",
        alias="friend_id",
        examples=["12345"],
    )
):
    return {"message": f"Friend ID: {friend_id}"}
```

Common `Query` arguments include:

- `min_length` and `max_length` for strings.
- `ge`, `gt`, `le`, and `lt` for numeric values.
- `description`, `title`, `alias`, and `example` for documentation.
- `deprecated=True` to mark a parameter as deprecated.
- `include_in_schema=False` to hide a parameter or route from OpenAPI.

Repeated query values create a list:

```python
@app.get("/friends")
async def get_friends(
    friend_id: list[int] | None = Query(
        None,
        min_length=1,
        max_length=100,
    )
):
    return {"message": f"Friend ID: {friend_id}"}
```

Request:

```text
/friends?friend_id=1&friend_id=2&friend_id=3
```

To hide an endpoint from Swagger UI and ReDoc:

```python
@app.get("/friends/hidden", include_in_schema=False)
async def get_hidden_friends(
    friend_id: list[int] | None = Query(None),
):
    return {"message": f"Friend ID: {friend_id}"}
```

Although the `include_in_schema` option can be placed on `Query`, hiding an entire endpoint is clearer on the route decorator.

# Part 6: Path parameter validation

`Path` adds numeric constraints and metadata to path parameters.

```python
from fastapi import Path


@app.get("/friends/{friend_id}")
async def get_friend(
    friend_id: int = Path(
        ...,
        title="Friend ID",
        description="The ID of the friend",
        gt=1,
        le=1000,
    ),
    q: str | None = None,
):
    return {"message": f"Friend ID: {friend_id}, Query: {q}"}
```

Numeric constraints:

- `gt`: greater than
- `ge`: greater than or equal to
- `lt`: less than
- `le`: less than or equal to

`...` marks a parameter as required.

# Part 7: Multiple body parameters

Multiple Pydantic models can appear in a request body:

```python
from fastapi import Body
from pydantic import BaseModel


class ItemWithBody(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None


class User(BaseModel):
    username: str
    email: str


@app.post("/create_item_with_body/{item_id}")
async def create_item_with_body(
    item_id: int = Path(..., gt=0, le=1000),
    item_type: str = Query(..., min_length=1, max_length=50),
    item: ItemWithBody = Body(..., embed=True),
    user: User | None = Body(None),
    importance: int = Body(...),
):
    result = {
        "item_id": item_id,
        "item_type": item_type,
        "item": item.model_dump(),
        "importance": importance,
    }
    if user is not None:
        result["user"] = user.model_dump()

    return {"result": result, "message": "Item created successfully"}
```

`embed=True` requires the `ItemWithBody` value to be nested under an `"item"` key:

```json
{
  "item": {
    "name": "Keyboard",
    "description": "Mechanical keyboard",
    "price": 80,
    "tax": 8
  },
  "user": {
    "username": "gokul",
    "email": "gokul@example.com"
  },
  "importance": 5
}
```

The full URL also needs a path ID and item type query parameter:

```text
/create_item_with_body/10?item_type=Electronics
```

# Part 8: Pydantic field validation

Use Pydantic's `Field` to validate fields inside a model.

```python
from pydantic import BaseModel, Field


class UserWithField(BaseModel):
    username: str = Field(
        ...,
        title="Username",
        description="This is a username",
        min_length=1,
        max_length=50,
    )
    email: str = Field(
        ...,
        title="Email",
        description="This is an email",
        pattern=r"^[\w.-]+@[\w.-]+\.\w+$",
    )


@app.post("/create_user_with_field")
async def create_user_with_field(user: UserWithField):
    return {
        "user": user.model_dump(),
        "message": "User created successfully with field parameters",
    }
```

Example JSON body:

```json
{
  "username": "gokul",
  "email": "gokul@example.com"
}
```

Field validation keeps invalid data out of endpoint logic and exposes validation errors automatically.

## Testing the API

Swagger UI is the easiest way to test endpoints:

1. Start the server with `uvicorn main:app --reload`.
2. Open [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).
3. Select an endpoint.
4. Choose **Try it out**.
5. Enter parameters or JSON.
6. Select **Execute**.

The root endpoint can also be tested from a terminal:

```bash
curl http://127.0.0.1:8000/
```

Test a query parameter:

```bash
curl "http://127.0.0.1:8000/user/item?user_id=123&item_id=456"
```

Test a JSON request body:

```bash
curl -X POST "http://127.0.0.1:8000/create_item" \
  -H "Content-Type: application/json" \
  -d '{"name":"Notebook","description":"A lined notebook","price":12.5,"tax":1.25}'
```

Test Pydantic field validation:

```bash
curl -X POST "http://127.0.0.1:8000/create_user_with_field" \
  -H "Content-Type: application/json" \
  -d '{"username":"gokul","email":"gokul@example.com"}'
```

## Project structure

```text
.
├── main.py          # FastAPI application and example endpoints
├── readme.md        # Learning guide
├── requirements.txt # Python dependencies
└── venv/            # Local virtual environment (not committed)
```

## Common mistakes and troubleshooting

### `uvicorn: command not found`

Activate the virtual environment, then install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### `No module named fastapi`

The environment used to install packages is not the same environment running Uvicorn. Activate `venv` and run:

```bash
python -m pip install fastapi "uvicorn[standard]"
```

### Port 8000 is already in use

Choose another port:

```bash
uvicorn main:app --reload --port 8080
```

### HTTP 422 validation error

Check:

- Required path, query, and body values are included.
- Integers contain valid numeric values.
- JSON field names match the Pydantic model.
- String and numeric constraints are satisfied.
- The JSON `Content-Type` header is `application/json`.

### A static route is returning a dynamic route response

FastAPI route order matters. Put static routes such as `/user/me` before dynamic routes such as `/user/{user_id}`.

### Changes are not appearing

Confirm the server is running with `--reload`. If it is still stale, stop Uvicorn with `Ctrl+C` and start it again.

## Next steps

After understanding this repository, continue with:

- Response models and custom status codes.
- Dependency injection.
- Authentication and authorization.
- SQL databases and SQLAlchemy.
- Application configuration and environment variables.
- Unit and integration tests.
- Routers and application structure for larger projects.
- CORS and middleware.
- Deployment with multiple workers or an ASGI platform.
