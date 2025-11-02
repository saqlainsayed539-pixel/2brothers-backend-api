# 2 Brother Online Service — E-commerce Starter (Razorpay)

This starter repo contains a minimal frontend (React/Vite) and backend (Node/Express) integrated with Razorpay test flow.

## What you need
- MongoDB Atlas connection string (set MONGO_URI)
- Razorpay test keys (RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET)
- For deployments: Frontend -> Netlify, Backend -> Render (or Render/Heroku/Vercel server)
- set FRONTEND URL in frontend .env (see below)

## Quick local run (backend)
cd backend
npm install
# create a .env file with:
# MONGO_URI=<your mongo uri>
# RAZORPAY_KEY_ID=your_test_key
# RAZORPAY_KEY_SECRET=your_test_secret
node src/server.js

# Quick local run (frontend)
cd frontend
npm install
# create .env file with:
# VITE_API_URL=http://localhost:5000
npm run dev

## Deployment notes
- Deploy backend to Render (free tier) or any node hosting. Set environment variables in Render.
- Deploy frontend to Netlify. In Netlify, set environment variable VITE_API_URL to your backend URL.
- Do not commit secrets to repo.

## Categories seeded:
- Electronics
- Fashion
- Service
- Hand made crafts

Fronted uses /logo.png included in public/ (your uploaded logo).