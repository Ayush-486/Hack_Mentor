# HackMentor - Local Backend

This repository contains a simple Node/Express backend for the HackMentor static frontend.

What was added
- `server.js` - Express server that serves static files, provides Socket.IO chat, and proxies two endpoints: `/api/analyze` and `/api/summarize` to the Google Generative Language API.
- `package.json` - dependencies and scripts.
- `.env.example` - shows required environment variables.

Setup (Windows, cmd.exe)

1. Copy `.env.example` to `.env` and add your Google Generative API key:

   set GEMINI_API_KEY=your_key_here

   (Or create a `.env` file with the same key/value.)

2. Install dependencies:

   npm install

3. Start the server:

   npm start

4. Open the site in your browser:

   http://localhost:3000/index.html

Notes
- The in-memory chat history is non-persistent and intended for demo/local use only.
- Chat messages are now persisted to a local SQLite database file (`chat.db`) so history survives server restarts.
- Keep your API key secret. Do not commit it to source control.
- The `/api/analyze` and `/api/summarize` endpoints proxy requests to the Generative API using the key from the environment.

Security note: I created a `.env` file locally with the API key you provided so you can test the integration. Remove `.env` before committing or rotate the key if it was shared publicly.

If you'd like I can add Dockerfile, persistent storage, authentication, or rate-limiting next.
