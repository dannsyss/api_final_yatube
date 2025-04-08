# Yatube API - final assignment

REST API for a social blog: posts, comments, groups and subscriptions, built
with Django REST Framework for the Yandex Practicum final assignment.

## Endpoints

| Path | What it does |
|---|---|
| `/api/v1/posts/` | List, create, update and delete posts |
| `/api/v1/posts/{id}/comments/` | Comments of a post |
| `/api/v1/groups/` | Read-only group list |
| `/api/v1/follow/` | Subscribe to an author |
| `/api/v1/jwt/create/` | Obtain a JWT pair |

Post lists support `search` and `ordering` query parameters.

## Authentication

JWT: send `Authorization: Bearer <access>` after obtaining a token from
`/api/v1/jwt/create/`.

## Run

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py runserver
```

## Tests

```bash
pytest
```

The suite covers posts, comments, groups, follows and the JWT flow. The
`postman_collection/` directory contains a matching request collection.
