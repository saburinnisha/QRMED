# MediRecord - Quick Start Guide

## 🚀 Deploy in 20 Minutes

### Step 1: Database (3 min)
1. Create account: https://supabase.com
2. New Project → Wait for creation
3. SQL Editor → Run `src/backend/schema.sql`
4. Settings → API → Copy URL & anon key

### Step 2: Configure (1 min)
Edit `src/backend/.env`:
```env
SUPABASE_URL=your-url-here
SUPABASE_ANON_KEY=your-key-here
PORT=3001
```

### Step 3: Test Locally (2 min)
```bash
# Terminal 1
cd src/backend && npm install && npm start

# Terminal 2
cd src/frontend && npm install && npm run dev

# Open: http://localhost:5173
# Login: admin / admin123
```

### Step 4: Push to GitHub (2 min)
```bash
git init
git add .
git commit -m "MediRecord app"
git remote add origin https://github.com/YOUR_USERNAME/medirecord.git
git push -u origin main
```

### Step 5: Deploy Backend - Render (5 min)
1. https://render.com → Sign up with GitHub
2. New + → Web Service → Connect repo
3. Settings:
   - Root Directory: `src/backend`
   - Build: `npm install`
   - Start: `npm start`
4. Environment Variables:
   - `SUPABASE_URL` = your-url
   - `SUPABASE_ANON_KEY` = your-key
   - `NODE_ENV` = production
5. Create → Wait for "Live"
6. Copy URL: `https://your-app.onrender.com`

### Step 6: Deploy Frontend - Vercel (3 min)
1. https://vercel.com → Sign up with GitHub
2. New Project → Import repo
3. Settings:
   - Root Directory: `src/frontend`
   - Framework: Vite
4. Environment Variable:
   - `VITE_API_URL` = `https://your-backend.onrender.com/api`
5. Deploy → Wait for completion
6. Open your live URL!

---

## ✅ Done!

Your app is live at:
- **Frontend**: https://your-app.vercel.app
- **Backend**: https://your-backend.onrender.com

Login: `admin` / `admin123`

---

## 📝 Quick Commands

**Local Development:**
```bash
cd src/backend && npm start        # Terminal 1
cd src/frontend && npm run dev     # Terminal 2
```

**Deploy Updates:**
```bash
git add .
git commit -m "Update"
git push
```

**Check Backend:**
```bash
curl https://your-backend.onrender.com/health
```

---

## 🆘 Troubleshooting

**Can't login?**
- Check backend is "Live" on Render
- Test: `https://your-backend.onrender.com/health`
- Verify Vercel has correct `VITE_API_URL`

**Backend not responding?**
- Check Render logs
- Verify environment variables
- Wait 30 seconds (free tier spins down)

**Build fails?**
- Check logs in Render/Vercel
- Verify Root Directory is correct
- Test `npm install` locally

---

## 📚 Full Guide

See `DEPLOYMENT_GUIDE.md` for detailed instructions.

---

**Total Time: ~20 minutes**
**Cost: $0/month (100% free)**
