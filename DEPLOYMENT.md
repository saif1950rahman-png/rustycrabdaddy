# 🦀 RUSTY CRAB DADDY — Complete Deployment Guide
## Local Setup · Live Deployment · Client Handover

---

## PART 1 — LOCAL DEVELOPMENT SETUP

### Prerequisites (install these first)
- Node.js 18+ → https://nodejs.org  (check: `node -v`)
- Git → https://git-scm.com
- A Firebase account → https://console.firebase.google.com (free)

---

### Step 1 — Firebase Project Setup

1. Go to https://console.firebase.google.com
2. Click **"Add project"** → name it `rusty-crab-daddy` → click through
3. **Enable Firestore:**
   - Left sidebar → Build → Firestore Database
   - Click "Create database" → choose **Production mode** → pick a region (e.g. `us-central1`)
4. **Enable Authentication:**
   - Left sidebar → Build → Authentication → "Get started"
   - Sign-in providers → **Email/Password** → Enable → Save
5. **Get your web config:**
   - Click the gear ⚙️ → Project settings → scroll to "Your apps"
   - Click `</>` (Web) → register app → copy the `firebaseConfig` object
6. **Get your service account key (for backend):**
   - Gear ⚙️ → Project settings → **Service accounts** tab
   - Click **"Generate new private key"** → confirm → save as `serviceAccountKey.json`
   - ⚠️ Never commit this file to Git!

---

### Step 2 — Configure Firebase in the Code

**In `public/index.html`** (around line 20), replace:
```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  ...
}
```
with your actual config from Firebase Console.

**Do the same in `admin/index.html`** (same section, same values).

---

### Step 3 — Backend Environment Setup

```bash
cd backend
cp .env.example .env
```

Open `.env` and fill in:

```env
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000

# Paste the ENTIRE contents of serviceAccountKey.json as one line:
FIREBASE_SERVICE_ACCOUNT={"type":"service_account","project_id":"your-project",...}

FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com

# Leave these empty for now (add later when you set up Stripe)
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

**How to convert serviceAccountKey.json to one line:**
```bash
# Mac/Linux:
cat firebase/serviceAccountKey.json | tr -d '\n'

# Windows PowerShell:
(Get-Content firebase/serviceAccountKey.json -Raw) -replace "`n",""
```
Copy the output and paste it as the value of `FIREBASE_SERVICE_ACCOUNT=`

---

### Step 4 — Deploy Firestore Rules & Indexes

```bash
# Install Firebase CLI (one time)
npm install -g firebase-tools

# Log in
firebase login

# In the project root folder:
firebase init

# When prompted:
# - Select: Firestore (rules + indexes)
# - Select your project
# - Rules file: firebase/firestore.rules
# - Indexes file: firebase/firestore.indexes.json

# Deploy
firebase deploy --only firestore
```

---

### Step 5 — Install Dependencies & Seed Data

```bash
# Install backend dependencies
cd backend
npm install

# Copy serviceAccountKey.json for the seed script
cp /path/to/your/serviceAccountKey.json ../firebase/serviceAccountKey.json

# Run seed script (populates menu, settings, restaurant profile)
node ../firebase/seed.js
```

---

### Step 6 — Create Your Admin User

1. Firebase Console → Authentication → Users → **Add user**
2. Enter: `admin@rustycrabdaddy.com` / choose a strong password
3. Copy the **UID** shown (e.g. `abc123xyz`)
4. Firebase Console → Firestore → Data
5. Click **"Start collection"** → collection ID: `users`
6. Document ID: paste the UID
7. Add these fields:
   ```
   uid         (string)  → abc123xyz
   email       (string)  → admin@rustycrabdaddy.com
   role        (string)  → restaurantOwner
   restaurantId (string) → rusty_crab_daddy
   displayName (string)  → Restaurant Owner
   ```

---

### Step 7 — Copy Frontend Files to Backend

The backend serves the public site and admin panel as static files:

```bash
# From the project root:
cp -r public backend/public
cp -r admin  backend/admin
```

---

### Step 8 — Run Locally

```bash
cd backend
npm run dev    # uses nodemon for auto-reload
```

Open in browser:
- 🏠 Public site: http://localhost:3000
- 👨‍💼 Admin panel: http://localhost:3000/admin/
- ❤️ Health check: http://localhost:3000/health

**Expected result:** Public site loads with menu and hero. Admin login at `/admin/` accepts your Firebase credentials.

---

## PART 2 — LIVE DEPLOYMENT

### Architecture

```
Internet → Render.com (Node.js backend)
              ├── Serves /        → public/index.html
              ├── Serves /admin/  → admin/index.html
              └── /api/*          → Express routes → Firebase Firestore
```

---

### Option A: Deploy to Render (Recommended — Free Tier Available)

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/rusty-crab-daddy.git
   git push -u origin main
   ```
   ⚠️ Make sure `.gitignore` is committed first so secrets are excluded.

2. **Create Render Web Service:**
   - Go to https://render.com → New → Web Service
   - Connect your GitHub repo
   - Settings:
     - **Root Directory:** `backend`
     - **Build Command:** `npm install`
     - **Start Command:** `npm start`
     - **Instance Type:** Free (or Starter $7/mo for no sleep)

3. **Add Environment Variables on Render:**
   Go to your service → Environment tab → Add:
   ```
   NODE_ENV             = production
   FRONTEND_URL         = https://your-app.onrender.com
   ALLOWED_ORIGINS      = https://your-app.onrender.com
   FIREBASE_SERVICE_ACCOUNT = { ...paste single-line JSON... }
   FIREBASE_STORAGE_BUCKET  = your-project-id.appspot.com
   STRIPE_SECRET_KEY        = sk_live_... (when ready)
   STRIPE_WEBHOOK_SECRET    = whsec_...  (when ready)
   ```

4. **Copy frontend into backend before pushing:**
   ```bash
   cp -r public backend/public
   cp -r admin  backend/admin
   git add . && git commit -m "Add frontend files" && git push
   ```

5. Render will auto-deploy. Your site is live at `https://your-app.onrender.com`

---

### Option B: Deploy to Railway ($5/mo, no sleep)

1. Go to https://railway.app → New Project → Deploy from GitHub
2. Select repo → set Root Directory to `backend`
3. Add environment variables (same as Render above)
4. Railway auto-detects Node.js and deploys

---

### Option C: Deploy Frontend to Vercel + Backend to Render (Best Performance)

This separates the public website (Vercel CDN — blazing fast) from the API.

**Backend on Render** (as above, but set):
```
FRONTEND_URL    = https://your-site.vercel.app
ALLOWED_ORIGINS = https://your-site.vercel.app,https://your-admin.vercel.app
```

**Public site on Vercel:**
```bash
cd public
# Update API_BASE in js/main.js to your Render URL:
# const API_BASE = 'https://your-backend.onrender.com/api';
npx vercel --prod
```

**Admin panel on Vercel:**
```bash
cd admin
# Update API_BASE in js/admin.js to your Render URL:
# const API_BASE = 'https://your-backend.onrender.com/api';
npx vercel --prod
```

---

### Custom Domain Setup

1. Buy domain (e.g. from Namecheap or Google Domains)
2. In Render: Settings → Custom Domain → add `www.rustycrabdaddy.com`
3. In your domain registrar: add a CNAME pointing to Render's URL
4. SSL is automatically provisioned (free)
5. Update `FRONTEND_URL` and `ALLOWED_ORIGINS` in Render env vars

---

## PART 3 — CLIENT HANDOVER (Will You Have Problems?)

### Short Answer: No, IF you follow this checklist.

---

### ✅ What Works Out of the Box for Client

| Feature | Status | Notes |
|---------|--------|-------|
| View orders | ✅ Ready | Admin panel, real-time |
| Update order status | ✅ Ready | Dropdown on each order |
| Edit menu items | ✅ Ready | Add/edit/delete/disable |
| Edit home page | ✅ Ready | Hero text, image, colors |
| View reservations | ✅ Ready | Confirm/cancel buttons |
| Read contact messages | ✅ Ready | Admin → Messages |
| Cash payments | ✅ Ready | Default enabled |
| View basic analytics | ✅ Ready | Revenue, top items, chart |
| Open/Closed toggle | ✅ Ready | One click in admin |

---

### ⚠️ What Needs Setup Before Handover

**1. Firebase config in HTML files**
You must replace `YOUR_API_KEY` etc. in both `public/index.html` and `admin/index.html` before deploying. This is a one-time step — once done, client never touches it.

**2. Card payments (optional)**
If client wants online card payments:
- Create Stripe account at stripe.com
- Add `STRIPE_SECRET_KEY` + `STRIPE_WEBHOOK_SECRET` to Render env vars
- In Admin → Payments → enable Card, click Connect Stripe
- Cost: 2.9% + 30¢ per transaction to Stripe (no monthly fee)

**3. Image uploads**
Currently menu images are URL-based. If client wants to upload photos directly:
- Enable Firebase Storage in Firebase Console
- This requires adding an image upload feature (not included yet — see below)

---

### 📦 Client Handover Package — What to Give Them

Prepare a simple document with:

```
RESTAURANT ADMIN PANEL
URL: https://your-site.com/admin/

Login credentials:
  Email:    admin@rustycrabdaddy.com
  Password: [the password you set]

What you can do:
  📊 Analytics  — See daily revenue and popular items
  🛒 Orders     — View and update order status
  🍽 Menu       — Add, edit, or disable menu items
  📅 Reservations — Confirm or cancel bookings
  📩 Messages   — Read customer contact forms
  🏠 Home Editor — Change hero image, title, colors
  💳 Payments   — Toggle cash/card, connect Stripe
  🔴/🟢 Open toggle — Force open or closed from the topbar
```

---

### 🔐 Security Checklist Before Going Live

- [ ] `serviceAccountKey.json` is NOT in your Git repo (check `.gitignore`)
- [ ] `.env` file is NOT in your Git repo
- [ ] Firebase rules are deployed (`firebase deploy --only firestore`)
- [ ] Admin password is strong (12+ chars, mix of symbols)
- [ ] `NODE_ENV=production` is set on your hosting provider
- [ ] `ALLOWED_ORIGINS` matches your actual domain (not `*`)
- [ ] Stripe webhooks are configured if using card payments

---

### 🔄 How to Update the Site After Handover

**Change something in code:**
```bash
# Make your edits, then:
git add .
git commit -m "Update X"
git push
# Render auto-deploys in ~2 minutes
```

**Client wants to change menu/settings:**
- They just do it through the admin panel — no code needed

**Client wants a new feature:**
- You update the code and push to GitHub — done

---

### 💰 Monthly Running Costs

| Service | Free Tier | Paid |
|---------|-----------|------|
| Firebase Firestore | 1GB storage, 50K reads/day | $0.06/100K reads |
| Firebase Auth | 10K/month | Free forever |
| Render (backend) | Free (sleeps after 15 min idle) | $7/mo (always-on) |
| Vercel (frontend) | Free | Free for most sites |
| Domain | — | ~$12/year |
| Stripe | No monthly fee | 2.9% + 30¢/transaction |

**Estimated real cost for a busy restaurant:** ~$7–20/month

---

### 🐛 Bugs Fixed in This Version

| Bug | File | Fix Applied |
|-----|------|-------------|
| Circular `require('../server')` in all routes | All routes | Created `db.js` shared module |
| `snap.exists()` should be `snap.exists` (Firebase v9) | `main.js`, `admin.js` | Removed parentheses |
| `where()` after `orderBy()` breaks without index | `orders.js`, `reservations.js` | Reordered: `where()` first |
| Analytics used `where('date','in',...)` — fragile | `analytics.js` | Replaced with `db.getAll(...docRefs)` |
| Stripe card flow — `sessionUrl` never returned in order response | `main.js` | Separate `/create-session` call after order saved |
| Canvas chart `offsetWidth = 0` when section hidden | `admin.js` | Fallback to parent width or 600px |
| `nodemon` re-init crash — `admin.initializeApp()` called twice | `server.js` | Added `if (!admin.apps.length)` guard |
| Missing validation on incoming item data in orders | `orders.js` | Added price/quantity type checks |
| Stripe webhook body parsed before raw middleware | `payments.js` | Moved webhook route before json middleware |
| `superAdmin` role could be self-assigned via API | `auth.js` | Whitelisted only safe roles |
