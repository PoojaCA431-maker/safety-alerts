# Deployment Guide: Safety Alert Management System

This guide outlines exactly how to deploy your app.

## 1. Environment Setup

Make sure your MongoDB database is set up on [MongoDB Atlas](https://www.mongodb.com/cloud/atlas). Get the connection string.
Get an [OpenAI Developer Key](https://platform.openai.com/api-keys).

## 2. Backend Deployment (Render or AWS)

We will use Render as it is straightforward for Node.js apps.

1. Create a GitHub repository and push your complete project folder.
2. Go to [Render](https://render.com), click **New** -> **Web Service**.
3. Connect your GitHub repository.
4. Set the following properties:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
5. Add Environment Variables:
   - `MONGODB_URI`: (Your MongoDB Atlas connection string)
   - `OPENAI_API_KEY`: (Your OpenAI key)
   - `PORT`: `5000`
6. Deploy! Render will give you a backend URL (e.g., `https://your-backend.onrender.com`).

## 3. Frontend Deployment (Vercel)

Before deploying the frontend, update `frontend/src/App.jsx` to replace `http://localhost:5000` with the actual backend URL from Render.

1. Go to [Vercel](https://vercel.com).
2. Click **Add New** -> **Project**.
3. Import your GitHub repository.
4. Set the **Framework Preset** to Vite.
5. Set the **Root Directory** to `frontend`.
6. Click Deploy. Vercel will automatically build (`npm run build`) and deploy your frontend.

## 4. Run Locally (Testing)

In one terminal, start the backend:
```bash
cd backend
npm install
# Ensure .env is populated with MONGODB_URI and OPENAI_API_KEY
node server.js
```

In another terminal, start the frontend:
```bash
cd frontend
npm install
npm run dev
```

You're done!
