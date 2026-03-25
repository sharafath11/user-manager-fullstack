# Full Stack Functionality Test

This submission is organized as two independent services:

- `client/` - Next.js frontend
- `server/` - Node.js + Express backend

## Tech Stack

- Frontend: Next.js with TypeScript
- Backend: Node.js, Express, MongoDB, Mongoose, TypeScript

## Run The Backend

1. Open a terminal in `server/`
2. Add a `.env` file with:

```env
MONGO_URI=your_mongodb_connection_string
```

3. Install dependencies:

```bash
npm install
```

4. Start the backend:

```bash
npm run dev
```

Backend runs on `http://localhost:5000`

## Run The Frontend

1. Open a terminal in `client/`
2. Install dependencies:

```bash
npm install
```

3. Start the frontend:

```bash
npm run dev
```

Frontend runs on `http://localhost:3000`

## Implemented Features

- Fetch all users
- Add a new user
- Edit user details
- Toggle user active/inactive status
- Frontend form validation
- REST API integration using Axios

## API Endpoints

- `GET /api/users`
- `POST /api/users`
- `PATCH /api/users/:id`
