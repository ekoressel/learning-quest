# Learning Quest — Full Setup Guide (beginner, step-by-step)

You'll do this in 5 parts, in this order:

1. **GitHub account** (you'll sign into the other two with it)
2. **Supabase** — the cloud database (get 2 secret values)
3. **Paste those 2 values** into `index.html`
4. **GitHub repo** — upload your files
5. **Vercel** — put it online
6. **iPhone/iPad** — add to home screen + link devices

Everything here is free. Take it one part at a time.

---

## PART 1 — Create a GitHub account

1. Open a web browser and go to **https://github.com**.
2. Click **Sign up** (top-right).
3. Enter your email → **Continue**. Make a password → **Continue**. Pick a username → **Continue**.
4. Solve the little puzzle if asked, then click **Create account**.
5. GitHub emails you a code. Open your email, copy the code, type it in.
6. If it asks questions about team size/interests, you can pick anything or skip. Choose the **Free** plan if asked.
7. You're in. Leave this tab open — you'll come back in Part 4.

---

## PART 2 — Create the Supabase project + database

### 2a. Sign in
1. Go to **https://supabase.com**.
2. Click **Start your project** (or **Sign In**).
3. Click **Continue with GitHub** → click **Authorize Supabase**. (Using GitHub means one less password.)

### 2b. Create the project
4. Click **New project** (if it asks you to create an "Organization" first, type any name like `Koressel`, plan **Free**, **Create organization**).
5. Fill in:
   - **Name:** `learning-quest`
   - **Database Password:** click **Generate a password**, then copy it somewhere safe (you likely won't need it, but keep it).
   - **Region:** pick the one closest to you (e.g., East US).
6. Click **Create new project**. Wait ~2 minutes while it says "Setting up project."

### 2c. Run the database setup
7. In the left sidebar, click **SQL Editor** (icon looks like `</>` or "SQL").
8. Click **+ New query** (or you'll already have an empty editor).
9. Now open the setup file: in File Explorer go to `C:\Users\erick\learning-quest`, **right-click `supabase.sql` → Open with → Notepad**.
10. In Notepad press **Ctrl+A** (select all) then **Ctrl+C** (copy).
11. Back in the Supabase SQL editor, click in the big text area, press **Ctrl+V** (paste).
12. Click the green **Run** button (bottom-right, or press Ctrl+Enter).
13. You should see **"Success. No rows returned"** at the bottom. ✅ (If you see a red error, copy it and send it to me.)

### 2d. Get your two values
14. In the left sidebar, click the **gear icon ⚙️ (Project Settings)** near the bottom.
15. Click **API** (or **Data API**).
16. You need TWO things from this page — keep this tab open:
    - **Project URL** — under "Project URL", looks like `https://abcd1234efgh.supabase.co`. Click the copy icon.
    - **API key for the browser** — under "Project API keys", copy the key labeled **`anon` `public`**. (If your project shows newer names instead, copy the one labeled **Publishable** — it starts with `sb_publishable_`. Do **NOT** use anything labeled "secret" or "service_role".)

> These two values are safe to put in your code and on GitHub — they're designed to be public, and the database is locked so the only way in is a Family Code.

---

## PART 3 — Paste the two values into the app

1. In File Explorer at `C:\Users\erick\learning-quest`, **right-click `index.html` → Open with → Notepad**.
2. Press **Ctrl+F** (Find), type `CLOUD CONFIG`, press Enter. It jumps to these two lines:
   ```js
   const SUPABASE_URL      = 'PASTE_YOUR_SUPABASE_URL_HERE';
   const SUPABASE_ANON_KEY = 'PASTE_YOUR_SUPABASE_ANON_KEY_HERE';
   ```
3. Carefully replace ONLY the text between the quotes:
   - Select `PASTE_YOUR_SUPABASE_URL_HERE` (don't delete the quotes) and paste your **Project URL**.
   - Select `PASTE_YOUR_SUPABASE_ANON_KEY_HERE` and paste your **anon/Publishable key**.
   - It should end up looking like:
     ```js
     const SUPABASE_URL      = 'https://abcd1234efgh.supabase.co';
     const SUPABASE_ANON_KEY = 'eyJhbGciOi....(a very long string)....';
     ```
4. Press **Ctrl+S** to save (do NOT "Save As" — just save, so it stays `index.html`).
5. **Test it now:** double-click `index.html` to open it in your browser. Click the **☁️** button in the top bar → **Create my Family Code**. If you get a code like `FOXY-CAT-22` and it says "Connected!", the database works. 🎉
   (If it still says "Cloud not set up yet", the values weren't pasted right — re-open and check the quotes are intact.)

---

## PART 4 — Put your files on GitHub

1. Go to **https://github.com/new** (you should still be logged in).
2. **Repository name:** `learning-quest`.
3. Leave it **Public** (or Private — both work with Vercel).
4. Do NOT check "Add a README" (you already have files). Click **Create repository**.
5. On the next page you'll see a quick-setup screen. Find the link that says **"uploading an existing file"** and click it. (Or go to `https://github.com/YOUR-USERNAME/learning-quest/upload/main`.)
6. Open File Explorer at `C:\Users\erick\learning-quest`. Select these files (Ctrl-click each):
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
   - `coin-penny.jpg`, `coin-nickel.jpg`, `coin-dime.jpg`, `coin-quarter.jpg`

   (You can also include `supabase.sql`, `README.md`, `SETUP-GUIDE.md` — optional. You can skip `make-icons.js`.)
7. **Drag all selected files** into the GitHub upload box (the area that says "Drag files here").
8. Wait for them to finish uploading (you'll see each filename appear).
9. Scroll down, click the green **Commit changes** button.

---

## PART 5 — Deploy on Vercel

1. Go to **https://vercel.com**.
2. Click **Sign Up** (or **Log In**) → **Continue with GitHub** → **Authorize Vercel**.
3. If asked about a plan, choose **Hobby** (free). Enter a name if prompted.
4. On your Vercel dashboard, click **Add New…** → **Project**.
5. You'll see your GitHub repos. Find **learning-quest** and click **Import**.
   - If you don't see it, click **Adjust GitHub App Permissions / Configure**, allow access to the repo, come back.
6. On the configure screen, **don't change anything**:
   - Framework Preset: **Other** (it should auto-pick this)
   - Build/Output settings: leave blank/default
7. Click **Deploy**.
8. Wait ~30–60 seconds. You'll see confetti and a **"Congratulations"** screen.
9. Click **Continue to Dashboard**, then click the **Visit** button (or the `https://learning-quest-xxxx.vercel.app` link). That link is your live app — bookmark it / text it to yourself.

---

## PART 6 — Install on iPhone/iPad + link devices

1. On the iPad/iPhone, open your Vercel link in **Safari** (must be Safari, not Chrome, for "Add to Home Screen").
2. Tap the **Share** icon (square with an up-arrow, bottom or top of Safari).
3. Scroll down, tap **Add to Home Screen** → **Add** (top-right).
4. The ⭐ Learning Quest icon now sits on the home screen and opens full-screen like a real app.

### Link all devices with one Family Code
5. On the **first** device, open the app → tap **☁️** → **Create my Family Code**. Write the code down (e.g., `FOXY-CAT-22`).
6. On **each other** device, open the app → tap **☁️** → type that exact code → **Connect**.
7. Now coins, stickers, stars, and the sticker scene stay the same everywhere. ✅

---

## Troubleshooting

- **App says "Cloud not set up yet"** → the keys in `index.html` weren't pasted correctly. Re-open it, check both values are inside the quotes with no extra spaces, save, and re-upload to GitHub (Part 4) so the live version updates.
- **A device won't sync** → make sure you typed the *exact* same code (it's not case-sensitive, but spelling/dashes matter), and that the device has internet.
- **Vercel page is blank or 404** → make sure the file is named exactly `index.html` and is at the top level of the repo (not inside a folder).
- **Changed your code after deploying?** → upload the changed file to GitHub again; Vercel re-deploys in under a minute. To force phones to grab the new version, also bump `learning-quest-v1` → `-v2` inside `sw.js`.
- **Stuck anywhere** → tell me which Part and step number, and what you see on screen.
