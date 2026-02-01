# 🚨 QUICK FIX - Your GitHub Pages Issue

## The Problem
Your GitHub Pages shows only "Ches" because GitHub can't find `index.html`.

## The Solution (2 Steps)

### Step 1: Rename Your File

**Via GitHub Website** (Easiest):
1. Go to: https://github.com/andreyburym/Ches
2. Click on file: `chess-with-real-multiplayer__1_.html`
3. Click the pencil icon ✏️ (Edit this file)
4. Change filename from `chess-with-real-multiplayer__1_.html` to `index.html`
5. Scroll down and click "Commit changes"

**OR Via Command Line**:
```bash
cd /path/to/your/Ches/repository
git mv chess-with-real-multiplayer__1_.html index.html
git commit -m "Fix: Rename to index.html for GitHub Pages"
git push origin main
```

### Step 2: Wait & Verify
1. Wait 1-2 minutes for GitHub Pages to rebuild
2. Visit: https://andreyburym.github.io/Ches/
3. Your full chess game should now appear! ✅

---

## Why This Fixes It

GitHub Pages looks for a file named `index.html` as the entry point. Your file was named `chess-with-real-multiplayer__1_.html`, so GitHub couldn't find it and only showed the page title.

---

## Next Steps (After It Works)

Once your game is displaying correctly, you can set up multiplayer:

1. **Deploy the server** (see DEPLOYMENT.md for details)
2. **Update the WebSocket URL** in `index.html`
3. **Test multiplayer** with friends!

That's it! 🎉
