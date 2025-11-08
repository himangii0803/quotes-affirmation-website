# Full Stack Daily Quotes / Affirmations App

A full-stack web application where users can sign up, log in, and view a random daily quote or affirmation.

## Features
- User authentication (signup/login) with JWT.
- Protected home page displaying a random daily quote.
- Quotes stored in MongoDB and served via API.

## Setup Instructions

1. **Prerequisites**:
   - Node.js and npm installed.
   - MongoDB running locally (or update `MONGO_URI` in `.env`).

2. **Backend Setup**:
   - Navigate to `backend/`.
   - Run `npm install`.
   - Create/update `.env` with your MongoDB URI and JWT secret.
   - Run `npm run dev` to start the server on port 5000.

3. **Frontend Setup**:
   - Navigate to `frontend/`.
   - Run `npm install`.
   - Run `npm run dev` to start the dev server (usually on port 5173).

4. **Seed Quotes**:
   - Connect to MongoDB and insert sample quotes into the `quotes` collection:
     ```javascript
     db.quotes.insertMany([
       { text: "Believe you can and you're halfway there.", author: "Theodore Roosevelt" },
       { text: "The only way to do great work