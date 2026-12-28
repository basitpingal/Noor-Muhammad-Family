# Noor Muhammad Family Tree

An interactive, real-time collaborative family tree web app built as a single `index.html` file—ready to host for free on **GitHub Pages** and sync live across family members' devices with **Firebase Firestore**.

## What's Pre-Loaded
- **5 generations** across all **6 brothers' branches** (eldest to youngest): Muhammad Ismail, Muhammad Siddiq, Abdul Aziz, Abdul Sattar, Muhammad Younus, and Muhammad Yaseen
- **80 entries** (62 named + 18 bracketed placeholders like `[Child 1]` and `[Husband]` ready to click and fill in)
- **4 cross-branch marriages** color-coded as **M1** (Sadiq & Sabra), **M2** (Anees & Erum), **M3** (Asim & Sajda), and **M4** (Ovais & Abeer)
- **Zero-config local fallback:** Until Firebase keys are added, edits still save in the browser's `localStorage` and can be shared via **Export JSON / Import JSON**

---

## 1. Host on GitHub Pages (Free, ~3 minutes)
1. Create a new repository on GitHub named `noor-muhammad-family-tree` (or `NoorMuhammad-Family-Tree`).
2. Upload **`index.html`** and this **`README.md`** to the root of the `main` branch.
3. Go to **Settings → Pages → Build and deployment**.
4. Set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. After ~1 minute, your site will be live at:
   `https://<your-github-username>.github.io/noor-muhammad-family-tree/`

---

## 2. Connect Firebase Firestore for Real-Time Sync (~7 minutes)
1. Go to [console.firebase.google.com](https://console.firebase.google.com) and click **Add project**.
2. In the left menu, click **Build → Firestore Database → Create database**.
   - Choose a region near your family (e.g., `northamerica-northeast1` for Ontario/Canada).
   - Start in **Production mode** (we'll add clean rules below).
3. Go to **Project Settings → General → Your apps** and click the Web icon (`</>`).
   - Register the app (e.g., `family-tree-web`).
   - Copy the `firebaseConfig` object shown on screen.
4. Open **`index.html`** in GitHub (click the pencil icon to edit) and replace the placeholder values in `FIREBASE_CONFIG`:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project-id",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef"
   };
   ```
5. Commit the change—GitHub Pages will automatically redeploy. When you open your site, the status badge at the top will switch from **Local Preview** to **Live Sync Connected**.

---

## 3. Recommended Firestore Security Rules
Since GitHub Pages URLs are public, consider protecting your living relatives' names in **Firestore → Rules**:

**Quick start (family testing only):**
```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /familyTrees/noor-muhammad-family-tree {
      allow read, write: if true;
    }
  }
}
```
*(Anyone who knows the exact URL can view/edit with this rule—good for a short family collection sprint. Once done, switch `allow write` to `if false;` to lock it read-only, or enable Firebase Authentication so only invited emails can write.)*

## Backups
Tap **Export JSON** regularly to keep a local snapshot of the full family tree on your computer.
