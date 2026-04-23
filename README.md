# Windsor Family Life Admin
## Deploy to GitHub Pages — Step by Step

---

### WHAT YOU'LL END UP WITH
- A private URL like `https://yourusername.github.io/windsor/`
- Password protected with your chosen PIN
- Installable on your iPhone home screen as an app icon
- Works offline after first load
- All data saved locally on each device

---

### STEP 1 — CREATE A GITHUB ACCOUNT (if you don't have one)
1. Go to github.com and sign up
2. Use a personal email — your username will appear in the URL

---

### STEP 2 — CREATE A NEW REPOSITORY
1. Click the **+** icon top right → **New repository**
2. Name it: `windsor` (or anything you like — it becomes part of the URL)
3. Set to **Public** (required for free GitHub Pages)
4. Click **Create repository**

---

### STEP 3 — UPLOAD THE FILES
You need to upload 5 files into the repository root:
- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`

In your new repository:
1. Click **Add file** → **Upload files**
2. Drag all 5 files in
3. Click **Commit changes**

---

### STEP 4 — ENABLE GITHUB PAGES
1. In your repository, click **Settings**
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)**
5. Click **Save**
6. Wait 2–3 minutes — your site will be live at:
   `https://yourusername.github.io/windsor/`

---

### STEP 5 — CHANGE YOUR PIN (important)
The default PIN is **2610**. To change it:

1. Open your site in a browser on desktop
2. Enter the current PIN (2610) to unlock
3. Open browser developer tools (F12)
4. Go to the **Console** tab
5. Type this and press Enter:
   ```
   hashPin("yournewpin").then(h => console.log(h))
   ```
6. Copy the long string that appears
7. Open `index.html` in a text editor
8. Find the line: `const HASH = "8bce5bb3f70b3a10b02d3ac30e0c7e4f4e7c6c77fdc6e5d1db4e8e38f3e8e25a";`
9. Replace the hash string with your new one
10. Re-upload `index.html` to GitHub

---

### STEP 6 — ADD TO IPHONE HOME SCREEN
1. Open Safari on your iPhone (must be Safari, not Chrome)
2. Navigate to your GitHub Pages URL
3. Tap the **Share** button (box with arrow pointing up)
4. Scroll down and tap **Add to Home Screen**
5. Rename it **Windsor** (or whatever you prefer)
6. Tap **Add**

It will appear as an app icon on your home screen and launch in full-screen mode without the browser bar.

---

### UPDATING DATA
All data is stored in your browser's localStorage — it stays on device.

**If you want shared data between you and your partner:**
- You each have your own copy on your own phone
- To sync, you'd need to deploy to Lovable/Supabase instead (I can build that spec)
- For now, the simplest approach: whoever manages life admin keeps the master copy

**To update data from this chat:**
- Tell me what's changed ("add a new insurance policy", "update the BMW MOT date")
- I update the DEFAULT_DATA in index.html and give you a new file to upload to GitHub

---

### IMPORTANT SECURITY NOTE
GitHub Pages is public — anyone who finds the URL can see your login page. Your actual data is protected by the PIN and stored only in localStorage on your device (not on GitHub or any server). Do not use a PIN you use for anything else important.

For stronger security, consider upgrading to a private Lovable deployment.

---

### FILES IN THIS PACKAGE
```
index.html      — The entire app (self-contained)
manifest.json   — PWA configuration
sw.js           — Service worker (offline support)
icon-192.png    — App icon (small)
icon-512.png    — App icon (large)
README.md       — These instructions
```
