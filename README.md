# Movie API

A Spring Boot REST API for movies, genres, users and personal watchlists. It reads popular, top-rated and upcoming movies from [TMDB](https://www.themoviedb.org/) and has a small React frontend. The project is still in progress.

## Features

- Registration and login with JWT and BCrypt password hashing
- Movies and genres: list, add, edit and delete, with paging and filters for title, genre, year and rating
- Popular, top-rated and upcoming movies, reviews and cast from TMDB, cached in Redis for one hour
- A personal watchlist for each user
- Email subscriptions with a weekly digest of upcoming movies
- Request validation and central error handling

## Tech stack

- **Backend:** Java 21, Spring Boot 3.3, Spring Security, Spring Data JPA, OpenFeign, MapStruct
- **Data:** PostgreSQL, Liquibase, Redis
- **Frontend:** React, TypeScript, Vite
- **Build:** Gradle

## Run it locally

You need Java 21, PostgreSQL and Redis. Set these environment variables:

| Variable | Needed | Purpose |
|---|---|---|
| `JWT_SECRET_KEY` | Yes | Signs login tokens. Base64, at least 32 bytes. |
| `TMDB_API_KEY` | For TMDB data | Your TMDB **API Read Access Token**, not the shorter API key |
| `DB_HOST`, `DB_PORT`, `DB_NAME` | No | Default to `localhost`, `5432` and `postgres` |
| `DB_USERNAME`, `DB_PASSWORD` | Usually | Your PostgreSQL login |
| `REDIS_HOST`, `REDIS_PORT` | No | Default to `localhost` and `6379` |
| `OUTLOOK_USERNAME`, `OUTLOOK_PASSWORD` | For email | The Outlook account that sends the digest |

Create a value for `JWT_SECRET_KEY` with:

```bash
openssl rand -base64 32
```

Then start the API on port 8080:

```bash
./gradlew bootRun
```

And the frontend, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Never commit real keys. Keep them in environment variables.

## Endpoints

"Login" means the request needs an `Authorization: Bearer <token>` header. Swagger UI is at `/swagger-ui.html`.

| Method and path | Access | Purpose |
|---|---|---|
| `POST /api/auth/register` | Open | Register and get a token |
| `POST /api/auth/login` | Open | Log in and get a token |
| `GET /movie/get-all` | Open | List movies, with paging and filters |
| `GET /movie/{id}` | Open | Get one movie |
| `GET /movie/{id}/reviews?page=1` | Open | Reviews from TMDB |
| `GET /movie/{id}/cast` | Open | Cast from TMDB |
| `GET /movie/popular?page=1` | Open | Popular movies from TMDB |
| `GET /movie/top_rated?page=1` | Open | Top-rated movies from TMDB |
| `GET /movie/upcoming?page=1` | Open | Upcoming movies from TMDB |
| `POST /movie/add` | Login | Add a movie |
| `PUT /movie/edit/{id}` | Login | Edit a movie |
| `DELETE /movie/delete/{id}` | Login | Delete a movie |
| `GET /genre/get-all` | Login | List genres |
| `POST /genre/add` | Login | Add a genre |
| `PUT /genre/edit/{id}` | Login | Edit a genre |
| `DELETE /genre/delete/{id}` | Login | Delete a genre |
| `GET /watchlist/get-all` | Login | Get your watchlist |
| `POST /watchlist/{movieId}` | Login | Add a movie to your watchlist |
| `DELETE /watchlist/{movieId}` | Login | Remove a movie from your watchlist |
| `GET /users/{id}` | Login | Get a user |
| `PATCH /users/change-password` | Login | Change your password |
| `DELETE /users/delete` | Login | Delete your own account |
| `GET /users/admin/get-all` | Login | List all users |
| `DELETE /users/admin/delete/{userId}` | Login | Delete a user |
| `/subscriptions` | Open | Subscribe, unsubscribe and list email subscriptions |

## Known limits

- New users get the `USER` role, but endpoints do not check roles yet. Any logged-in user can add, edit and delete movies and genres, and can call the `/users/admin` endpoints.
- The only automated test checks that the application starts.
