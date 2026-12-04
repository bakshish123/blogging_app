# Blogging App

A server-rendered blogging platform built with Node.js, Express, EJS and MongoDB. Users can sign up, sign in, write blog posts with cover images, and comment on posts.

## Features

- Sign up, sign in and log out with JWT stored in cookies
- Create blog posts with image uploads (Multer)
- View individual posts and add comments
- Server-side rendered pages with EJS templates

## Run locally

```bash
npm install
npm run dev    # or: npm start
```

Create a `.env` file in the project root:

```
MONGO_URL=mongodb://127.0.0.1:27017/blogify
PORT=8000
```

## Project structure

```
app.js          Express app entry point
routes/         User and blog routes
models/         Mongoose models (User, Blog, Comment)
middleware/     Authentication middleware
service/        JWT helpers
views/          EJS templates
```

## Tech

Node.js, Express, MongoDB (Mongoose), EJS, JWT, Multer
