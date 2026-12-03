# ChatConnect

ChatConnect is a web application for real-time, one-to-one messaging. Users can create an account, add contacts, and exchange messages and attachments. Conversations are saved in MongoDB, so users can return to their chat history after signing in again.

The project was developed by a four-member team for the MCA Semester 3 major project.

## Live Demo

[ChatConnect on Render](https://chatconnect-af2j.onrender.com/)

## Features

- **Account access** — Register with email and password or sign in with Google. Choose a username when setting up a new profile.
- **Real-time chat** — Send direct messages and attachments, see typing indicators, and track message read status.
- **Contacts and profiles** — Add contacts, view profiles, and edit your own profile.
- **Settings** — Switch themes, manage notification sounds, and block or unblock contacts.
- **Account management** — Request password reset and account deletion links by email.

## How it works

The React frontend calls the Express API for account, contact, and chat operations. Socket.IO carries real-time updates such as new messages and typing indicators. MongoDB stores user accounts, sessions, and message history. Cloudinary handles media uploads, and a Google Apps Script endpoint sends account emails when configured.

| Part | Technology |
| --- | --- |
| Frontend | React, Vite, Socket.IO Client |
| Backend | Node.js, Express, Socket.IO |
| Database | MongoDB Atlas, Mongoose |
| Media storage | Cloudinary |
| Account integrations | Google Sign-In, Google Apps Script |

## Repository structure

| Path | Contents |
| --- | --- |
| `frontend/` | Sign-in pages, chat interface, profiles, and settings |
| `backend/` | API routes, authentication, database models, and Socket.IO events |

## Run locally

You’ll need Node.js, npm, and access to a MongoDB database.

1. Clone the repository. In `backend/`, copy `.env.example` to `.env`. Set `MONGO_URI` and generate a private value for `SESSION_SECRET`.
2. For optional integrations, use the variable names below. Keep backend credentials in `backend/.env` or your hosting provider’s environment settings.

   | Feature | Environment variables |
   | --- | --- |
   | Google sign-in | `GOOGLE_CLIENT_ID` in `backend/.env` and the same public ID as `VITE_GOOGLE_CLIENT_ID` in `frontend/.env` |
   | Media uploads | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` in `backend/.env` |
   | Account emails | `APPS_SCRIPT_EMAIL_URL`, `APPS_SCRIPT_EMAIL_SECRET` in `backend/.env` |

3. Start the backend in one terminal from the repository root.

   ```sh
   cd backend
   npm ci
   npm run dev
   ```

4. Start the frontend in a second terminal from the repository root.

   ```sh
   cd frontend
   npm ci
   npm run dev
   ```

5. Open the local URL printed by Vite. If you use a different frontend origin, update `FRONTEND_URL` in the backend environment to match it.

Keep real connection strings, passwords, and API secrets out of Git. Use `.env.example` files to document configuration without including private values.
