# AI Virtual Assistant

A voice-controlled assistant built with the MERN stack and the Gemini API. You give your assistant a name and an image, call it by name, and it replies by voice.

**Live demo:** https://ai-virtual-assistant-frontend-03gq.onrender.com

> Use Google Chrome and allow microphone access. The first request may be slow while the server wakes up.

## Features

- Sign up and log in using JWT stored in an HTTP-only cookie, with bcrypt password hashing
- Custom assistant name and image (preset, or upload from your device via Cloudinary)
- Voice input and spoken replies using the browser's Web Speech API
- Answers general questions using Gemini
- Opens Google search, YouTube search, Instagram, Facebook, calculator and weather
- Tells the date, time, day and month
- Saves command history (shown in the menu on small screens)

## How it works

1. The browser converts speech to text.
2. If the text contains the assistant's name, it is sent to the Express API.
3. The backend asks Gemini to classify the intent and return JSON.
4. The frontend speaks the reply and performs the action.

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React, Vite, Tailwind CSS, React Router, Axios |
| Backend | Node.js, Express, Mongoose, Multer |
| Services | MongoDB Atlas, Gemini API, Cloudinary, Render |

## Run locally

### 1. Clone

```bash
git clone https://github.com/Aman-kalmodiya/AI-virtual-assistant.git
cd AI-virtual-assistant
```

### 2. Backend

Create `backend/.env`:

```dotenv
PORT=8000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/YOUR_MODEL:generateContent?key=YOUR_KEY
```

```bash
cd backend
npm install
npm run dev
```

### 3. Frontend

In `frontend/src/context/UserContext.jsx`, set `serverUrl` to `http://localhost:8000`.

Open a second terminal in the project folder:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 in Chrome.

## Author

**Aman Kalmodiya**
[GitHub](https://github.com/Aman-kalmodiya) · [LinkedIn](https://www.linkedin.com/in/aman-kalmodiya-306582328/)
