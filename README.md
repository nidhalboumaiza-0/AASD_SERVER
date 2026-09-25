# AASD Server

> **Archived:** The maintained client and server now live together in [aasd-medical-platform](https://github.com/nidhalboumaiza-0/aasd-medical-platform), including Docker Compose, seeded patient and doctor accounts, and complete run instructions.

Express API for the AASD medical application. It provides authentication, user management, appointments, conversations, file uploads, email flows, and real-time communication for the React client.

## Main Capabilities

- JWT-based registration and authentication
- User and profile management
- Appointment creation and management
- Conversation APIs and Socket.IO events
- Image uploads and transactional email helpers
- Rate limiting, security headers, and request sanitization

## Tech Stack

- Node.js and Express
- MongoDB and Mongoose
- Socket.IO
- JSON Web Tokens, bcrypt, Multer, and Nodemailer

## Run Locally

1. Install Node.js 18 or newer and start a local MongoDB instance, or create a MongoDB Atlas database.
2. Open a terminal in the repository root and install the dependencies:

   ```bash
   npm install
   ```

3. Create `.env` in the repository root and provide the values used by the server:

   ```dotenv
   NODE_ENV=development
   PORT=3000
   DATABASE=mongodb://127.0.0.1:27017/aasd
   JWT_SECRET=replace-with-a-long-random-value
   JWT_EXPIRE_IN=1d
   REFRESH_TOKEN_SECRET=replace-with-another-long-random-value
   REFRESH_TOKEN_EXPIRE_IN=30d
   EMAIL_USER=your-development-email
   EMAIL_PASSWORD=your-email-app-password
   ```

4. Start the API and Socket.IO server:

   ```bash
   npm start
   ```

5. Keep this terminal open. The API uses `http://localhost:3000` by default and the React client should be started separately from the `AASD-Client` repository.

Never commit real database, JWT, or email credentials.

## Structure

```text
controllers/  Request handlers and business logic
models/       Mongoose schemas
routes/       Express route definitions
utils/        Email, uploads, errors, and API helpers
app.js        Express application setup
server.js     HTTP and Socket.IO entry point
```

The matching React interface is available in the `AASD-Client` repository.
