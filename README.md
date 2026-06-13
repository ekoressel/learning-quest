# Learning Quest 🚀

A bright, playful learning app for early readers and counters (clock-reading, reading,
adding, counting coins) with a sticker shop, sticker scene, and cross-device cloud save.

It's a single static web page — no build step. It runs by double-clicking `index.html`,
and becomes an installable phone/tablet app once deployed.

---

## What you'll set up (≈20 minutes, all free)

1. **Supabase** – stores each child's progress in the cloud (the "Family Code").
2. **GitHub** – holds the code.
3. **Vercel** – puts it online at a real web address.
4. **Add to Home Screen** – makes it look like a real app on the iPhone/iPad.

You did this exact flow for the family dashboard, so it'll feel familiar. The only app-specific
part is Supabase, below.

---

## Step 1 — Create the Supabase project

1. Go to **https://supabase.com** → sign in → **New project**.
2. Name it `learning-quest`, pick a database password (save it somewhere), choose the closest region, **Create new project**. Wait ~2 minutes for it to finish.
3. In the left sidebar click **SQL Editor** → **New query**.
4. Open the file **`supabase.sql`** (in this folder), copy ALL of it, paste into the editor, click **Run**. You should see "Success".
5. In the left sidebar click **Project Settings** (the gear) → **API**. Copy these two values:
   - **Project URL** (looks like `https://abcd1234.supabase.co`)
   - **anon public** key (a long string under "Project API keys")

> The `anon` key is *meant* to be public — it's safe to put in the code and on GitHub. The database is locked so the only way in is a Family Code.

## Step 2 — Paste your keys into the app

1. Open **`index.html`** in a text editor.
2. Near the top of the `<script>` (search for `CLOUD CONFIG`), replace the two placeholders:
   ```js
   const SUPABASE_URL      = 'PASTE_YOUR_SUPABASE_URL_HERE';
   const SUPABASE_ANON_KEY = 'PASTE_YOUR_SUPABASE_ANON_KEY_HERE';
   ```
   with your **Project URL** and **anon public** key (keep the quotes).
3. Save the file. (You can double-click `index.html` to test — tap ☁️ in the top bar → **Create my Family Code**.)

## Step 3 — Put it on GitHub

1. Create a new repository at **https://github.com/new** named `learning-quest` → **Create repository**.
2. Upload these files (drag-and-drop on the repo page → **commit changes**):
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
   - `coin-penny.jpg`, `coin-nickel.jpg`, `coin-dime.jpg`, `coin-quarter.jpg`
   - `supabase.sql`, `README.md` (optional but nice)

   *(You can skip `make-icons.js` — it was only used to draw the app icon.)*

## Step 4 — Deploy on Vercel

1. Go to **https://vercel.com** → sign in with GitHub → **Add New… → Project**.
2. **Import** the `learning-quest` repo.
3. Leave everything default (Framework Preset: **Other**, no build command) → **Deploy**.
4. After ~30 seconds you'll get a link like `https://learning-quest-xxxx.vercel.app`. That's your app!

## Step 5 — Add to the iPhone / iPad home screen

1. Open the Vercel link in **Safari** on the device.
2. Tap the **Share** button → **Add to Home Screen** → **Add**.
3. The star icon appears on the home screen and opens full-screen like a real app.

## Step 6 — Link your devices with a Family Code

1. On one device, tap the **☁️** button (top bar) → **Create my Family Code**. Write down the code (e.g. `FOXY-CAT-22`).
2. On every other device, open the app → **☁️** → type that same code → **Connect**.
3. Done! Coins, stickers, stars, and the sticker scene now stay in sync across all of them.

---

## How the cloud save works

- Progress is saved to the browser instantly (works offline), and pushed to Supabase a moment later when online.
- The Family Code is the only "login" — simple enough for a child, and the data (coins/stickers/progress) isn't sensitive.
- If two devices are used at once, the most recent save wins. For one child moving between devices, this just works.

## Updating the app later

Edit `index.html`, push the change to GitHub — Vercel redeploys automatically. To force devices to pull a
new version, bump `const CACHE = 'learning-quest-v1'` to `-v2` in `sw.js`.

## Customizing

- Word/sentence lists, number ranges, coin types, sticker list & prices are all near the top of each game
  section in `index.html` (search for `SENTENCES`, `COIN_TYPES`, `STICKERS`, etc.).
