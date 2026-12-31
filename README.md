# Blogging Platform API

A REST API for a personal blog: create, read, update, delete and search posts. Built for the [roadmap.sh Blogging Platform API](https://roadmap.sh/projects/blogging-platform-api) project.

## Stack

Node.js (current LTS), Express, PostgreSQL (`pg`) and Docker Compose.

## Getting started

You need Node.js and Docker.

```bash
git clone <repo-url>
cd <repo-folder>
npm install
cp .env.example .env
docker compose up -d
npm start
```

The API runs at `http://localhost:3000`.

| Variable | Purpose | Example |
| --- | --- | --- |
| `PORT` | Port the API listens on | `3000` |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://postgres:postgres@localhost:5432/blog` |

## Endpoints

| Method and path | Purpose | Success | Errors |
| --- | --- | --- | --- |
| `POST /posts` | Create a post | 201 | 400 |
| `GET /posts` | List all posts | 200 | |
| `GET /posts?term=tech` | Search title, content and category | 200 | |
| `GET /posts/{id}` | Get one post | 200 | 400, 404 |
| `PUT /posts/{id}` | Replace a post | 200 | 400, 404 |
| `DELETE /posts/{id}` | Delete a post | 204 | 400, 404 |

## Examples

```bash
# Create
curl -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"My first post","content":"Hello","category":"Technology","tags":["tech"]}'

# List and search
curl http://localhost:3000/posts
curl "http://localhost:3000/posts?term=tech"

# Get one
curl http://localhost:3000/posts/1

# Update
curl -X PUT http://localhost:3000/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Updated","content":"Hello again","category":"Technology","tags":[]}'

# Delete
curl -i -X DELETE http://localhost:3000/posts/1
```

## Errors

```json
{ "error": "validation failed", "details": { "title": "is required" } }
```

`details` appears only for field errors.

## Tests

```bash
npm test
```

## Contributing

Work on a branch, open a pull request that says `Closes #<issue>`, and get the other person's review before merging.
