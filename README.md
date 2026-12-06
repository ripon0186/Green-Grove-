# Green Grove BD

Mobile-first, bilingual (English & বাংলা) online potted plant shop for Bangladesh, built with **React + Vite + TypeScript + Tailwind CSS** and **Firebase (Firestore + Auth)** on the free tier.

## Features
- **Bilingual Storefront (`EN / বাংলা`):** Persisted language toggle, translated UI dictionaries (`src/i18n/en.ts`, `src/i18n/bn.ts`), `Hind Siliguri` Bangla web font, `৳` currency + Bangla numerals (`৳১,২৫০`), and automatic English fallback for empty Bangla fields.
- **Customer Pages:** Home, Shop (max 6 filter/sort controls + empty-state suggestions), Plant Detail, lightweight QR Care Guides (`/care` & `/care/:slug`), Cart, Guest Checkout (COD, bKash, Nagad with manual TrxID), Order Confirmation, Track My Order (`Order ID + Phone`), Office/Bulk Inquiry, About, FAQ, Contact.
- **Admin (`/admin`):** Protected login, Plants CRUD (bilingual EN/BN fields, required attributes, out-of-stock/featured toggles, `Needs Review` badge), Orders management + status updates, Bulk Inquiries handling, and Printable QR Care Card (`/admin/care-card/:slug`) with English/Bangla card selector.

## Local Development
```bash
npm install
npm run dev
```
Without `.env` Firebase keys, the app automatically runs in **Local Demo Mode** using browser `localStorage` and pre-seeds all 12 sample plants.

## Connecting Firebase (Free Spark Tier)
1. Create a Firebase project and enable **Firestore Database** and **Authentication (Email/Password)**.
2. Copy `.env.example` to `.env` and fill in your `VITE_FIREBASE_*` keys.
3. Deploy `firestore.rules` to your project.
4. Create an admin user in Firebase Authentication (Email/Password) and sign in at `/admin` (the 12 sample plants auto-seed into Firestore on first read if the `plants` collection is empty).

## Store Configuration
Update delivery zones/fees, bKash/Nagad numbers, WhatsApp, and Facebook links in `src/config/storeConfig.ts`.

## Free Static Hosting
Build production assets with `npm run build` (`dist/`), then deploy to Firebase Hosting, Vercel, Netlify, or Cloudflare Pages (configure SPA fallback to `index.html`).
"# Green-Grove-" 
"# Green-Grove-" 
"# Green-Grove-" 
"# Green-Grove-" 
