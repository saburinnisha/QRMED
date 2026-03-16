# MediRecord - Complete Deployment Guide

This guide will help you deploy the MediRecord app from scratch on any system.

---

## Prerequisites

- Node.js (v18 or higher)
- Git
- GitHub account
- Text editor (VS Code recommended)

---

## Part 1: Setup on New System (5 minutes)

### 1. Clone or Copy the Project

**Option A: If you have it on GitHub:**
```bash
git clone https://github.com/YOUR_USERNAME/medirecord.git
cd medirecord
```

**Option B: If you have the folder:**
- Copy the entire `medirecord` folder to your new system
- Open terminal in that folder

### 2. Install Dependencies

**Backend:**
```bash
cd src/backend
npm install
```

**Frontend:**
```bash
cd ../frontend
npm install
```

---

## Part 2: Database Setup (3 minutes)

### 1. Create Supabase Account
- Go to https://supabase.com
- Sign up (free, no credit card)
- Click "New Project"
- Choose a name, password, and region
- Wait for project creation (~2 minutes)

### 2. Create Database Tables
1. In Supabase dashboard, click "SQL Editor" (left sidebar)
2. Click "New Query"
3. Copy the entire content from `src/backend/schema.sql`
4. Paste into the SQL editor
5. Click "Run" (or press Ctrl+Enter)
6. You should see "Success. No rows returned"

### 3. Get API Credentials
1. Click "Settings" (gear icon) in left sidebar
2. Click "API" under Project Settings
3. Copy these two values:
   - **Project URL** (e.g., `https://xxxxx.supabase.co`)
   - **anon public key** (long string starting with `eyJ...`)

### 4. Configure Backend Environment
1. Open `src/backend/.env` in your text editor
2. Replace the values:
```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_ANON_KEY=your-anon-key-here
PORT=3001
```
3. Save the file

---

## Part 3: Test Locally (2 minutes)

### 1. Start Backend
Open terminal 1:
```bash
cd src/backend
npm start
```

You should see:
```
Server running on port 3001
Admin already exists
```

### 2. Start Frontend
Open terminal 2:
```bash
cd src/frontend
npm run dev
```

You should see:
```
Local: http://localhost:5173
```

### 3. Test the App
1. Open http://localhost:5173 in your browser
2. Login with:
   - Username: `admin`
   - Password: `admin123`
3. Try creating a test patient record

If everything works, you're ready to deploy!

---

## Part 4: Deploy Backend to Render (5 minutes)

### 1. Push Code to GitHub (if not already)
```bash
git init
git add .
git commit -m "MediRecord app"
git remote add origin https://github.com/YOUR_USERNAME/medirecord.git
git push -u origin main
```

### 2. Deploy to Render
1. Go to https://render.com
2. Sign up with GitHub
3. Click "New +" → "Web Service"
4. Click "Connect" next to your `medirecord` repository
5. Configure:
   - **Name:** `medirecord-backend`
   - **Region:** Oregon (US West)
   - **Branch:** `main`
   - **Root Directory:** `src/backend`
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free

6. Click "Advanced" → "Add Environment Variable"
   Add these 3 variables:
   
   **Variable 1:**
   - Key: `SUPABASE_URL`
   - Value: `https://your-project-id.supabase.co` (from Part 2)
   
   **Variable 2:**
   - Key: `SUPABASE_ANON_KEY`
   - Value: `your-anon-key` (from Part 2)
   
   **Variable 3:**
   - Key: `NODE_ENV`
   - Value: `production`

7. Click "Create Web Service"

8. Wait 3-5 minutes for deployment

9. Once it shows "Live", copy your backend URL:
   - It will look like: `https://medirecord-backend.onrender.com`

### 3. Test Backend
Open these URLs in your browser:
- `https://your-backend-url.onrender.com/health`
  - Should show: `{"status":"healthy",...}`
- `https://your-backend-url.onrender.com/api/patient-records`
  - Should show: `[]`

If both work, backend is deployed! ✅

---

## Part 5: Deploy Frontend to Vercel (3 minutes)

### 1. Update Frontend Environment
1. Open `src/frontend/.env`
2. Change to your Render backend URL:
```env
VITE_API_URL=https://your-backend-url.onrender.com/api
```
3. Save and push to GitHub:
```bash
git add src/frontend/.env
git commit -m "Update API URL for production"
git push
```

### 2. Deploy to Vercel
1. Go to https://vercel.com
2. Sign up with GitHub
3. Click "Add New..." → "Project"
4. Import your `medirecord` repository
5. Configure:
   - **Framework Preset:** Vite
   - **Root Directory:** `src/frontend`
   - **Build Command:** `npm run build` (auto-filled)
   - **Output Directory:** `dist` (auto-filled)

6. Add Environment Variable:
   - Click "Environment Variables"
   - **Name:** `VITE_API_URL`
   - **Value:** `https://your-backend-url.onrender.com/api`
   - Click "Add"

7. Click "Deploy"

8. Wait 2-3 minutes

9. Vercel will show your live URL:
   - `https://medirecord.vercel.app` (or similar)

### 3. Test Your Live App
1. Open your Vercel URL
2. Login with `admin` / `admin123`
3. Create a test patient record
4. Everything should work!

---

## Part 6: Important Notes

### Free Tier Limits

**Supabase (Database):**
- 500 MB database
- 1 GB file storage
- 2 GB bandwidth/month
- Unlimited API requests

**Render (Backend):**
- 750 hours/month (enough for 1 app)
- 512 MB RAM
- Spins down after 15 min of inactivity (first request takes ~30 seconds)
- Automatic SSL

**Vercel (Frontend):**
- Unlimited bandwidth
- 100 GB bandwidth/month
- Automatic SSL
- Global CDN

### Auto-Deploy on Git Push

Both Render and Vercel automatically redeploy when you push to GitHub:
```bash
git add .
git commit -m "Update feature"
git push
```

Changes will be live in 2-3 minutes!

### Change Admin Password

After deployment:
1. Login as admin
2. Go to Settings (if available) or use the database
3. Create a new admin user with a secure password
4. Delete or change the default admin credentials

### Custom Domain (Optional)

Both Vercel and Render support free custom domains:
- **Vercel:** Project Settings → Domains → Add Domain
- **Render:** Service Settings → Custom Domain → Add Domain

---

## Troubleshooting

### Backend Issues

**"Application failed to respond"**
- Check Render logs: Dashboard → Your Service → Logs
- Verify environment variables are set correctly
- Make sure Root Directory is `src/backend`

**Database connection errors**
- Verify Supabase URL and key are correct
- Check if RLS (Row Level Security) is disabled in Supabase

### Frontend Issues

**"Connection error"**
- Verify `VITE_API_URL` in Vercel environment variables
- Make sure it ends with `/api`
- Check if backend is running (test the `/health` endpoint)

**Build fails**
- Check Vercel build logs
- Verify Root Directory is `src/frontend`
- Make sure `npm run build` works locally

### General Issues

**Can't login**
- Check backend logs for errors
- Verify database tables were created (check Supabase Table Editor)
- Test backend API directly: `https://your-backend/api/patient-records`

---

## Summary

Your app is now deployed with:
- ✅ Frontend: Vercel (https://your-app.vercel.app)
- ✅ Backend: Render (https://your-backend.onrender.com)
- ✅ Database: Supabase PostgreSQL
- ✅ 100% Free hosting
- ✅ Auto-deploy on git push
- ✅ SSL/HTTPS enabled
- ✅ Accessible worldwide

**Total deployment time: ~20 minutes**

---

## Quick Reference

### Local Development
```bash
# Terminal 1 - Backend
cd src/backend
npm start

# Terminal 2 - Frontend
cd src/frontend
npm run dev

# Open: http://localhost:5173
```

### Deploy Updates
```bash
git add .
git commit -m "Your changes"
git push
# Wait 2-3 minutes for auto-deploy
```

### Your URLs
- Frontend: `https://your-app.vercel.app`
- Backend: `https://your-backend.onrender.com`
- Database: Supabase Dashboard

### Default Credentials
- Username: `admin`
- Password: `admin123`

---

**Need help?** Check the logs in Render/Vercel dashboards or refer to the troubleshooting section above.

Enjoy your deployed MediRecord app! 🚀
