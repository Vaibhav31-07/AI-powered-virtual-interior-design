# AI-Powered Virtual Interior Design System

## Prerequisites
- Node.js (v16+)
- MongoDB (Local or Atlas URI)

## Setup

### 1. Backend (Server)
Navigate to the `server` directory and install dependencies:
```bash
cd server
npm install
```

Create a `.env` file in the `server` directory:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/interior-design
```

Start the server:
```bash
npm run dev
```

### 2. Frontend (Client)
Navigate to the `client` directory and install dependencies:
```bash
cd client
npm install
```

Start the development server:
```bash
npm run dev
```

## Features
- **Image Upload**: Upload room photos for analysis.
- **3D Visualization**: Interactive 3D room viewer using Three.js.
- **AI Integration**: (Mocked) Placeholder for AI design generation.

## Tech Stack
- **Frontend**: React, Vite, TailwindCSS, React Three Fiber
- **Backend**: Node.js, Express, MongoDB
