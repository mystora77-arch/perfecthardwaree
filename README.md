# Jaiswal Hardware (Dhabla Fanta) — Billing, Inventory & Analytics App

Yeh ek **plain HTML** online web app hai — koi npm, build step ya terminal command nahi chahiye! Bas files GitHub par upload karein aur GitHub Pages ON karein.

## Files Included
- `index.html` — Poora app (HTML + CSS + JS ek hi file mein)
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` — Phone par "Add to Home Screen" (PWA) install karne ke liye
- `firestore.rules` — Firebase database security rules (taaki sirf aapki dukaan ka login data padh/likh sake)
- `test_barcodes_jaiswal_hardware.pdf` — 50 sample items ke printable test barcodes

---

## Step 1: Firebase Free Account Setup (5 Minute — Ek hi baar karna hai)
Isse laptop aur sabhi family members ke phones par **same live data** dikhega.

1. Browser mein kholein: **https://console.firebase.google.com** aur apne Google account se login karein.
2. **"Create a project"** click karein → Naam rakhein `jaiswal-hardware` → Google Analytics OFF kar sakte hain → **Create Project**.
3. **Authentication (Shop Login) banayein:**
   - Left menu mein **Build → Authentication** → **Get Started** click karein.
   - **Email/Password** par click karein → **Enable** ON karein → **Save**.
   - **Users** tab par jayein → **Add User** click karein.
   - Apni dukaan ka ek common email (jaise `jaiswalhardware.dhabla@gmail.com`) aur 6+ characters ka password/PIN daalein → **Add User**.
   - *Note:* Is app mein koi "Sign Up" button nahi hai, isliye koi aur account nahi bana sakta.
4. **Firestore Database banayein:**
   - Left menu mein **Build → Firestore Database** → **Create Database**.
   - Location: **asia-south1 (Mumbai)** chunein → **Start in production mode** → **Enable**.
   - **Rules** tab par jayein, `firestore.rules` file ka code paste karein, usmein `"YOUR_SHOP_EMAIL@gmail.com"` ki jagah apna upar banaya hua email likhein, aur **Publish** click karein.
5. **Firebase Config copy karein:**
   - Left menu mein upar **⚙️ Project Settings** → neeche **Your apps** mein **`</>` (Web)** icon click karein.
   - App nickname: `jaiswal-web` → **Register app**.
   - Aapko `const firebaseConfig = { apiKey: "...", ... };` milega — isko copy kar lein.
6. `index.html` file kholein (Notepad ya GitHub editor mein), bilkul upar **`FIREBASE_CONFIG`** dhundhein, aur apna copied config wahan paste karke save kar dein. *(Password kabhi code mein mat likhna!)*

---

## Step 2: GitHub Par Upload Aur Live Karna (Free HTTPS)
1. **https://github.com** par login karein → **New Repository** banayein (naam: `jaiswal-hardware`, Public rakhein).
2. **"uploading an existing file"** par click karein aur ye 5 files drag-and-drop karein:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. **Commit changes** click karein.
4. Repository ke **Settings → Pages** par jayein:
   - Source: **Deploy from a branch**
   - Branch: **main** aur folder **`/ (root)`** → **Save**.
5. 1-2 minute mein aapka live **HTTPS** link mil jayega:
   `https://<aapka-username>.github.io/jaiswal-hardware/`

---

## Step 3: Phone Par Install Aur Camera Barcode Test Kaise Karein
1. Apne phone ke **Chrome** browser mein wahi GitHub Pages `https://...` link kholein. *(Camera scanning sirf HTTPS link par kaam karti hai — GitHub Pages free HTTPS deta hai!)*
2. Chrome menu (**⋮**) → **"Install app"** ya **"Add to Home screen"** par tap karein. App phone par icon ban kar aa jayega!
3. **Test Scanning:** `test_barcodes_jaiswal_hardware.pdf` ko laptop screen par kholein ya print kar lein.
4. Phone par **Billing → 📷 Scan** dabayein → Camera permission **Allow** karein → PDF ke kisi bhi barcode par phone dikhayein! Beep + vibrate hoga aur item turant bill mein jud jayega.
5. **USB / Bluetooth Scanner:** Laptop mein USB scanner lagayein, Billing screen par bina kisi box mein click kiye seedha scan karein — item apne aap bill mein jud jayega!
6. Jab asli dukaan ka data daalna ho: **Settings → Clear Demo Data (Start Fresh)** dabayein.
