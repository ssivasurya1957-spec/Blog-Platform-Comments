# Blog Platform with Comments

A full-stack blogging application built with React, Vite, Node.js, Express and SQLite.

## Features
- Register and sign in with hashed passwords and JWT authentication.
- Browse published blog posts.
- Create, edit and delete your own posts.
- Add comments and delete your own comments.
- Responsive desktop and mobile interface.
- REST API with persistent SQLite storage.

## Requirements
- Node.js 18 or newer
- npm

## Run locally
1. Clone: `git clone https://github.com/ssivasurya1957-spec/Blog-Platform-Comments.git`
2. Install root dependencies: `npm install`
3. Install app dependencies: `npm run install:all`
4. Copy `backend/.env.example` to `backend/.env` and set a long random `JWT_SECRET`.
5. Start both servers: `npm run dev`
6. Open http://localhost:5173

The API runs at http://localhost:4000. SQLite creates `backend/data/blog.db` automatically.

## API
- `POST /api/auth/register` — create an account
- `POST /api/auth/login` — sign in
- `GET /api/posts` — list posts
- `GET /api/posts/:id` — post with comments
- `POST /api/posts` — create post (auth required)
- `PUT /api/posts/:id` — edit your post (auth required)
- `DELETE /api/posts/:id` — delete your post (auth required)
- `POST /api/posts/:id/comments` — add comment (auth required)
- `DELETE /api/comments/:id` — delete your comment (auth required)
- `GET /api/health` — health check

## Security notes
Passwords are hashed with bcrypt and API sessions use signed JWTs. Never commit a real `.env` file. Before public production deployment, use HTTPS, a strong secret, rate limiting, stricter origin configuration and database backups.
