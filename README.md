# AASD Server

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

## Getting Started

```bash
npm install
npm start
```

Create a local `.env` file with the database connection, JWT settings, mail configuration, client URL, and server port expected by the application. Never commit production credentials.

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
