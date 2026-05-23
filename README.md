# 🦀 Rusty Crab Daddy — SaaS Restaurant Platform

> **Multi-tenant, production-ready restaurant SaaS platform.**  
> Rusty Crab Daddy is the default demo instance. This system supports unlimited restaurants.

---

## 📁 Project Structure

```
rusty-crab-daddy/
├── backend/               # Node.js / Express API server
│   ├── server.js          # Main entry point
│   ├── routes/
│   │   ├── auth.js
│   │   ├── menu.js
│   │   ├── orders.js
│   │   ├── reservations.js
│   │   ├── payments.js
│   │   ├── analytics.js
│   │   ├── settings.js
│   │   └── restaurants.js
│   ├── package.json
│   └── .env.example       ← Copy to .env
├── public/                # Public-facing restaurant website
│   ├── index.html
│   ├── css/main.css
│   └── js/main.js
├── admin/                 # Admin dashboard (SaaS panel)
│   ├── index.html
│   ├── css/admin.css
│   └── js/admin.js
└── firebase/
    ├── firebase-config.js # Firebase config template
    ├── firestore.rules    # Security rules
    └── seed.js            # Demo data seeder
```

---

## ⚡ Quick Start (5 Steps)

### Step 1 — Create Firebase Project

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **"Add project"** → name it `rusty-crab-daddy`
3. Enable **Firestore Database** (start in production mode)
4. Enable **Authentication** → Email/Password provider
5. Go to **Project Settings** → copy your config object

### Step 2 — Configure Firebase

Replace `YOUR_API_KEY`, `YOUR_PROJECT_ID`, etc. in:
- `public/index.html` (search for `firebaseConfig`)
- `admin/index.html` (search for `firebaseConfig`)
- `firebase/seed.js` (update `serviceAccountKey.json` path)

### Step 3 — Deploy Firestore Rules

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Init (select your project)
firebase init firestore

# Deploy rules
firebase deploy --only firestore:rules
```

### Step 4 — Set Up Backend

```bash
cd backend

# Install dependencies
npm install

# Copy and fill in environment variables
cp .env.example .env
# Edit .env with your values

# Start server
npm start
# Or for development with auto-reload:
npm run dev
```

### Step 5 — Seed Demo Data

```bash
# Download serviceAccountKey.json from:
# Firebase Console → Project Settings → Service Accounts → Generate new private key
# Save it as: firebase/serviceAccountKey.json

node firebase/seed.js
```

---

## 🔐 Create Your First Admin User

1. Go to Firebase Console → Authentication → Add user
2. Enter email + password for the restaurant owner
3. Copy the UID shown
4. In Firestore, create a document: `users/{uid}` with:

```json
{
  "uid": "PASTE_UID_HERE",
  "email": "admin@rustycrabdaddy.com",
  "role": "restaurantOwner",
  "restaurantId": "rusty_crab_daddy",
  "displayName": "Restaurant Owner"
}
```

5. Visit `/admin/` and sign in

---

## 🌐 Deployment

### Backend → Render (Free Tier)

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo, set root to `backend/`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add all environment variables from `.env`

### Frontend → Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy public site
cd public
vercel --prod

# Deploy admin panel
cd ../admin
vercel --prod
```

Or use Firebase Hosting:

```bash
firebase init hosting
# Set public directory to "public"
# Configure as single-page app: No

firebase deploy --only hosting
```

---

## 💳 Stripe Setup (Card Payments)

1. Create account at [stripe.com](https://stripe.com)
2. Get your **Secret Key** from Stripe Dashboard → Developers
3. Add to `.env`:
   ```
   STRIPE_SECRET_KEY=sk_live_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   ```
4. In Admin Panel → Payments → toggle **Card Payments ON**
5. Click **Connect Stripe** (requires Stripe Connect setup for SaaS)

For the Connect button, add your `STRIPE_CONNECT_CLIENT_ID` in `admin/js/admin.js`.

---

## 👥 Role System

| Role | Access |
|------|--------|
| `superAdmin` | All restaurants, platform analytics, create restaurants |
| `restaurantOwner` | Full control of their restaurant |
| `staff` (kitchen) | View orders only |
| `staff` (cashier) | Orders + payment status |
| `staff` (manager) | All except settings |

Set role in Firestore: `users/{uid}.role`

---

## 🏢 Adding a New Restaurant (SaaS)

Via Admin Panel (superAdmin):
1. Admin → All Restaurants → "+ Add Restaurant"
2. Fill in ID (slug), name, address, phone
3. Create Firebase Auth user for their owner
4. Set `users/{uid}.restaurantId` to the new restaurant's ID
5. Run seed script or add menu items via admin

Via API:
```bash
POST /api/restaurants
{
  "id": "ocean_breeze",
  "name": "Ocean Breeze Seafood",
  "address": "123 Main St, Miami FL",
  "phone": "+1 305-555-0000"
}
```

---

## 📊 Analytics

Real-time from Firestore. Data auto-aggregated per day when orders are placed.
- Access via Admin → Analytics
- View 7, 14, or 30-day summaries
- Revenue chart + top items list
- All per-restaurant (multi-tenant isolated)

---

## 🔒 Security

- Firestore rules enforce role-based access
- Firebase Auth JWT verified on every API call  
- Rate limiting: 100 requests / 15 min
- Helmet.js HTTP headers
- Input validation on all routes
- Public: can only read menu, create orders/reservations/messages
- Private: all admin data requires valid auth token + role check

---

## 🧩 Customization per Restaurant

All content is dynamic from Firestore — nothing is hardcoded:
- Hero image, title, subtitle, CTA text
- Brand/theme color
- Hours of operation
- Menu items and categories
- Open/closed override switch
- Payment methods

---

## 📞 Support & Scaling

- Add more restaurants via SuperAdmin panel
- Each restaurant is fully isolated by `restaurantId`
- To scale: Firebase auto-scales, deploy backend to multiple Render instances
- For high-volume: upgrade to Firestore paid plan + enable CDN caching

---

*Built with: HTML · CSS · Vanilla JS · Node.js · Express · Firebase Firestore · Firebase Auth · Stripe*
