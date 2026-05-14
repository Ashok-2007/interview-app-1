# InterviewIQ AI

InterviewIQ AI is a modern AI-powered interview readiness platform built for the AI CareerForge Hackathon. It includes premium UI/UX, AI-powered readiness analysis, resume reviewing, mock interviews, portfolio analysis, skill diagnostics, career recommendations, and an admin analytics dashboard.

## Features

- Modern React + Vite frontend with Tailwind CSS and Framer Motion
- Node.js/Express backend with JWT authentication
- MongoDB data persistence and dummy AI integration hooks
- Responsive dark/light mode UI with glassmorphism, neon gradients, and animated dashboards
- Resume analyzer, mock interview simulator, portfolio analyzer, skill test, career recommendations, roadmap generator, admin panel

## Project Structure

- `frontend/` — React application
- `backend/` — Express API server

## Setup

### Requirements

- Node.js 18 or newer
- npm 10 or newer
- MongoDB running locally or using a connection string

### 1. Install dependencies

```bash
cd "c:\Users\ashok\OneDrive\Desktop\new app for the new hackathon\frontend"
npm install

cd "c:\Users\ashok\OneDrive\Desktop\new app for the new hackathon\backend"
npm install
```

### 2. Configure environment variables

Create `.env` files from the provided examples:

- `frontend/.env.example`
- `backend/.env.example`

The backend includes a sample AI integration route using OpenAI. Set `OPENAI_API_KEY` in `backend/.env` to enable live AI suggestions.

### 3. Run the app

```bash
cd "c:\Users\ashok\OneDrive\Desktop\new app for the new hackathon"
npm run dev
```

This command starts the backend on `http://localhost:5000` and the frontend on `http://localhost:5173`.

## Available Scripts

### Root scripts

- `npm run dev` — start both backend and frontend concurrently
- `npm run start:frontend` — start the React app
- `npm run start:backend` — start the Express server

### Backend scripts

- `npm run dev` — start backend with nodemon

### Frontend scripts

- `npm run dev` — start Vite frontend
- `npm run build` — build frontend for production
- `npm run preview` — preview production build

## Notes

This scaffold includes dummy AI API integration endpoints and sample analytics data. Replace API keys and connect a real MongoDB instance to enable full production workflows.
