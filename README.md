# Lab: Flask Pagination

## Overview

This lab implements server-side pagination in a Flask REST API. The existing `/books` endpoint is refactored to return a subset of database records instead of retrieving every book at once.

## Learning Objectives

- Implement server-side pagination using Flask-SQLAlchemy.
- Retrieve URL query parameters using `request.args`.
- Use the `.paginate()` method to limit database results.
- Serialize collections using Marshmallow.
- Return structured JSON responses with pagination metadata.
- Verify API functionality using pytest.

## Technologies Used

- Python
- Flask
- Flask-RESTful
- Flask-SQLAlchemy
- Flask-Migrate
- Marshmallow
- SQLite
- Pytest
- Pipenv

## Installation and Setup

Clone repository:

```bash
git clone git@github.com:a-gbatie/flask-pagination-lab.git
cd flask-pagination-lab
```

Install dependencies and activate the virtual environment:

```bash
pipenv install --python 3.10
pipenv shell
```

Navigate to the server directory:

```bash
cd server
```

Initialize and migrate the database:

```bash
flask db init
flask db migrate -m "initial migration"
flask db upgrade head
```

If the migrations directory already exists, skip initialization.

Seed the database:

```bash
python seed.py
```

Start the Flask server:

```bash
python app.py
```

The API is available at `http://localhost:5555`.

## Database Model

### Book

| Attribute | Type | Description |
|-----------|------|-------------|
| id | Integer | Primary key |
| title | String | Required book title |
| author | String | Book author |
| description | String | Book description |

The `BookSchema` class handles serialization using Marshmallow.

## API Endpoint

### GET /books

Returns a paginated collection of books.

#### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | Integer | 1 | Requested page number |
| per_page | Integer | 5 | Number of books per page |

#### Example Request

```http
GET /books?page=1&per_page=2
```

#### Example Response

The following response contains illustrative book data:

```json
{
  "page": 1,
  "per_page": 2,
  "total": 10,
  "total_pages": 5,
  "items": [
    {
      "id": 1,
      "title": "Example Book One",
      "author": "Example Author",
      "description": "A sample book description."
    },
    {
      "id": 2,
      "title": "Example Book Two",
      "author": "Example Author",
      "description": "Another sample book description."
    }
  ]
}
```

## Implementation

The `Books` resource uses SQLAlchemy's `.paginate()` method
to retrieve the requested subset of records.

Books are ordered by their primary key to ensure consistent
pagination across requests.

The response includes:

- `page`: Current page number.
- `per_page`: Number of records per page.
- `total`: Total number of records.
- `total_pages`: Total number of available pages.
- `items`: Serialized books on the current page.

Out-of-range page requests return an empty items array
rather than raising a 404 error.

## Testing

Run the automated test suite from the `server/` directory:

```bash
python -m pytest
```

## Screenshot of Completed Tests

![All 5 Automated Tests Passing](image.png)