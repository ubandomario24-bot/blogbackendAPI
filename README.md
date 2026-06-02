# Blog Post Management API

A RESTful backend API built with Node.js, Express, and MongoDB. Supports user authentication with JWT and full CRUD operations for blog posts.

---

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB (via Mongoose)
- **Authentication:** JSON Web Tokens (JWT)
- **Password Hashing:** bcryptjs

---

## Getting Started

### Prerequisites

- Node.js v18+
- MongoDB (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd backend

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
```

### Environment Variables

Edit `.env` and fill in your values:

```env
PORT=4000
MONGODB_URI=mongodb://localhost:27017/blogdb
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

### Running the Server

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Server will run at: `http://localhost:4000`

---

## API Endpoints

### User Authentication

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/users/register` | Public | Register a new user |
| POST | `/users/login` | Public | Login and receive a JWT token |
| GET | `/users/details` | Protected | Get logged-in user's details |

---

### Blog Posts

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/posts` | Public | Get all blog posts |
| GET | `/posts/:id` | Public | Get a single blog post |
| POST | `/posts` | Protected | Create a new blog post |
| PATCH | `/posts/:id` | Owner only | Update a blog post |
| DELETE | `/posts/:id` | Owner or Admin | Delete a blog post |

> Protected routes require a `Bearer <token>` header.

---

## Request & Response Examples

### POST `/users/register`

**Request body:**
```json
{
  "firstName": "Juan",
  "lastName": "Dela Cruz",
  "username": "juandc",
  "email": "user1@email.com",
  "mobileNo": "09123456789",
  "password": "password123"
}
```

**Response `201`:**
```json
{
  "message": "Registration successful! You can now log in.",
  "user": {
    "_id": "664abc123...",
    "firstName": "Juan",
    "lastName": "Dela Cruz",
    "username": "juandc",
    "email": "user1@email.com"
  }
}
```

---

### POST `/users/login`

**Request body:**
```json
{
  "email": "juan@email.com",
  "password": "password123"
}
```

**Response `200`:**
```json
{
  "message": "Login successful.",
  "access": "<jwt_token>",
  "user": {
    "_id": "664abc123...",
    "firstName": "Juan",
    "lastName": "Dela Cruz",
    "username": "juandc",
    "email": "juan@email.com",
    "isAdmin": false
  }
}
```

---

### POST `/posts`

**Headers:**
```
Authorization: Bearer <jwt_token>
```

**Request body:**
```json
{
  "title": "My First Blog Post",
  "content": "This is the content of my first blog post."
}
```

**Response `201`:**
```json
{
  "_id": "664xyz789...",
  "title": "My First Blog Post",
  "content": "This is the content of my first blog post.",
  "author": {
    "_id": "664abc123...",
    "username": "juandc",
    "email": "juan@email.com"
  },
  "createdAt": "2026-06-01T08:00:00.000Z",
  "updatedAt": "2026-06-01T08:00:00.000Z"
}
```

---

## Error Responses

All errors follow this format:

```json
{
  "message": "Human-readable error description."
}
```

| Status | Meaning |
|--------|---------|
| 400 | Bad request / validation error |
| 401 | Unauthorized — missing or invalid token |
| 403 | Forbidden — insufficient permissions |
| 404 | Resource not found |
| 409 | Conflict — email or username already exists |
| 500 | Internal server error |

---

## Authentication Details

- Passwords are hashed using **bcryptjs** with a salt round of 10 before being stored in the database. Plain-text passwords are never saved.
- On login, a signed **JWT** is returned. Include it in the `Authorization` header as `Bearer <token>` for all protected routes.
- Tokens expire after **7 days** by default (configurable via `JWT_EXPIRES_IN`).
- Admin users (`isAdmin: true`) can delete any post. Regular users can only edit or delete their own posts.

---

## Project Structure

```
backend/
├── index.js                  ← App entry point
├── package.json
├── .env.example
├── models/
│   ├── User.js               ← User schema (bcrypt pre-save hook)
│   └── Post.js               ← Post schema
├── middleware/
│   └── auth.js               ← verifyToken, isAdmin middleware
├── controllers/
│   ├── userController.js     ← register, login, getDetails
│   └── postController.js     ← getAllPosts, getPostById, createPost, updatePost, deletePost
└── routes/
    ├── userRoutes.js
    └── postRoutes.js
```

---

## Test Credentials

You can create an admin account by manually setting `isAdmin: true` in MongoDB Compass or via the shell:

```js
db.users.updateOne({ email: "admin@email.com" }, { $set: { isAdmin: true } })
```

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@email.com | admin123 |
| User | user1@email.com | password123 |

> **Note:** Register these accounts first via `POST /users/register`, then promote the admin via the shell command above.


