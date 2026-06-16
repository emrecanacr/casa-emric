# Casa EmRic — Recipe Site

A single-page, self-contained recipe website. No build step, no dependencies, no Python needed — it's pure static HTML/CSS/JS, which Vercel serves instantly.

## Deploy to Vercel (2 minutes)

**Option A — drag & drop (easiest)**
1. Go to vercel.com and sign in.
2. Click "Add New… → Project".
3. Drag the `recipe-site` folder onto the page (or zip it and upload).
4. Hit Deploy. Done — you'll get a live URL like `casa-acar.vercel.app`.

**Option B — from the command line**
```bash
npm i -g vercel        # one-time
cd recipe-site
vercel                 # follow the prompts
```

## Customizing
Everything lives in `index.html`:
- Family name: search for `Casa Acar` and replace it.
- Colors: the `:root` block at the top holds every shade (tomato, saffron, olive, terracotta).
- Recipe data: the `ingredients` object near the bottom drives the scaler — edit amounts there and the serving math updates automatically.
