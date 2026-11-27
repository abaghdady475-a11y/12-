# Finora AI-Powered Finance Platform

## Structure for Vercel
- `public/`: Static frontend files served directly by Vercel CDN (`/`, `/accounts.html`, `/transactions.html`, etc.).
- `api/index.js`: Serverless entrypoint for all `/api/*` Express routes.
- `server.js`: Express app for both local development (`npm start`) and Vercel.

## Environment Variables on Vercel
Add these in **Vercel Project → Settings → Environment Variables**:
- `DATABASE_URL`
- `JWT_SECRET`
