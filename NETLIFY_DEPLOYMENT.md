# Netlify Deployment Guide

## Project Structure
This is a **full-stack application** with:
- **Frontend:** React + Vite (SPA with Wouter routing)
- **Backend:** Express.js Server
- **Build Output:** `dist/public` (frontend) and `dist/index.cjs` (backend)

## Frontend Deployment (Netlify)
The frontend can be deployed directly to Netlify:

1. Connect your GitHub repository to Netlify
2. Netlify will automatically detect `netlify.toml` with:
   - **Build Command:** `npm run build`
   - **Publish Directory:** `dist/public`

3. The `_redirects` file and `netlify.toml` are configured to handle SPA routing correctly
4. All routes will serve `index.html`, allowing Wouter to handle client-side routing

## Backend Deployment (Separate Service Required)
⚠️ **Important:** Netlify cannot host long-running servers like Express.

### Option 1: Deploy Backend Separately
Deploy the backend to a service that supports Node.js servers:
- **Railway** (recommended for Replit users)
- **Render**
- **Heroku** (free tier ended)
- **DigitalOcean**
- **AWS EC2**

Then update your frontend API calls to point to your backend URL:
```javascript
// client/src/lib/queryClient.ts
const API_BASE = import.meta.env.VITE_API_URL || 'http://localhost:3000';
```

Set the `VITE_API_URL` environment variable in Netlify:
- Go to Netlify Dashboard → Site Settings → Build & Deploy → Environment
- Add: `VITE_API_URL = https://your-backend-url.com`

### Option 2: Use Netlify Functions
Refactor the Express routes to Netlify Functions (serverless):
- Each API endpoint becomes a separate function in `netlify/functions/`
- More limited but eliminates need for separate backend hosting

## Build & Test Locally
```bash
npm install
npm run build
# Output will be in dist/public
```

## Deployment Steps
1. Push code to GitHub
2. Connect repository to Netlify via dashboard
3. Netlify will automatically build and deploy on push
4. Configure backend URL environment variable (if using separate backend)

## Notes
- Static assets (JS, CSS) are cached with long expiration times
- HTML files are never cached to ensure fresh routing
- CORS must be configured on your backend if frontend and backend are on different domains
