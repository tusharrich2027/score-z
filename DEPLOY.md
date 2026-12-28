# SCORE//Z — Live Deploy Guide (3 Minutes)

This folder (`score-z-deploy`) is ready to drag-and-drop online.

## Step 1: Upload to Netlify Drop (Free)
1. Open **https://app.netlify.com/drop** (sign in free).
2. Drag the **`score-z-deploy`** folder (or `score-z-app.zip`) onto the page.
3. Copy your live website link (example: `https://your-name.netlify.app`).

*(Or push these files to a GitHub repo and enable **Settings → Pages**.)*

## Step 2: Create Free Live Sync Database (Firebase)
1. Open **https://console.firebase.google.com** → **Create a project**.
2. Go to **Build → Realtime Database → Create Database**.
3. Copy your database URL (looks like `https://your-app-default-rtdb.firebaseio.com`).
4. In the **Rules** tab, paste the contents of `firebase-rules.json` and click **Publish** (so it doesn't expire after 30 days).

> Note: Public `.write: true` allows anyone with a room code to write to that room — great for casual street/turf matches, not for sensitive data.

## Step 3: Go Live & Share on WhatsApp
1. Open your live Netlify link on your phone (tip: tap **Add to Home Screen** to install like an app!).
2. Tap the **Broadcast icon** (top-right) → **Spectator Room** tab.
3. Select **Firebase RTDB**, paste your database URL, keep **"Include public DB URL in spectator link"** checked, and tap **Save Sync Config**.
4. Tap **Go Live (Host)**.
5. Tap **Send Spectator Link on WhatsApp** — your friends just tap the link and watch live in **Read-Only Spectator Mode**!
