# 🎯 How to Let Friends Join Your Chess Game

## The Problem
Right now your server runs on `localhost:8080` which only works on your computer. We need to put it on the internet!

---

## 🏆 Recommended: Use Glitch (Easiest - 5 minutes)

**Why Glitch?**
- ✅ Absolute easiest setup
- ✅ No command line needed
- ✅ Works in your browser
- ✅ Free forever
- ✅ Perfect for gaming

**Follow this guide**: `GLITCH-SETUP.md`

**Quick Steps:**
1. Go to glitch.com → Sign up
2. New Project → glitch-hello-node
3. Create file `chess-server.js` (copy code from guide)
4. Edit `package.json` (copy from guide)
5. Copy your Glitch URL (looks like: `your-project.glitch.me`)
6. Update `index.html` on GitHub with: `wss://your-project.glitch.me`
7. Done! 🎉

---

## 🥈 Alternative: Use Render.com (More Reliable)

**Why Render?**
- ✅ Better for long-term hosting
- ✅ Won't sleep as much
- ✅ Free forever
- ✅ More professional

**Follow this guide**: `MULTIPLAYER-SETUP.md`

**Quick Steps:**
1. Upload `chess-server.js` and `package.json` to GitHub
2. Go to render.com → Sign up with GitHub
3. New Web Service → Connect your repository
4. Deploy (takes 2-3 minutes)
5. Copy your Render URL (looks like: `your-app.onrender.com`)
6. Update `index.html` on GitHub with: `wss://your-app.onrender.com`
7. Done! 🎉

---

## 📊 Comparison Table

| Feature | Glitch | Render |
|---------|--------|--------|
| **Setup Time** | ⚡ 5 minutes | ⏱️ 10 minutes |
| **Difficulty** | 😊 Super Easy | 😌 Easy |
| **GitHub Required?** | ❌ No | ✅ Yes |
| **Free Forever?** | ✅ Yes | ✅ Yes |
| **Sleeps?** | Yes (5 min) | Yes (15 min) |
| **Wake Up Time** | 5 seconds | 30 seconds |
| **Best For** | Quick setup, testing | Long-term, reliable |
| **Code Editor** | In browser | GitHub only |

---

## 🎯 My Recommendation

### For You (First Time):
**Use Glitch!** It's the fastest way to get your friends playing right now.

### After Testing:
If you like it and want better performance, migrate to Render later.

---

## 📝 What You Need to Do

**Step 1**: Choose your platform:
- **Glitch** → Read `GLITCH-SETUP.md`
- **Render** → Read `MULTIPLAYER-SETUP.md`

**Step 2**: Deploy your server (5-10 minutes)

**Step 3**: Update your game:
```javascript
// In index.html, change this line:
var wsUrl = 'ws://localhost:8080';

// To this (Glitch):
var wsUrl = 'wss://your-project.glitch.me';

// Or this (Render):
var wsUrl = 'wss://your-app.onrender.com';
```

**Step 4**: Test with friends! 🎉

---

## ⚡ Super Quick Start (Choose One)

### Option A: Glitch (Recommended for Beginners)
```
1. glitch.com → Sign up
2. New Project → hello-node
3. Copy chess-server.js code
4. Copy package.json code
5. Get your glitch.me URL
6. Update index.html
```

### Option B: Render (Recommended for Serious Use)
```
1. Upload server files to GitHub
2. render.com → Sign up
3. New Web Service → Connect repo
4. Deploy
5. Get your onrender.com URL
6. Update index.html
```

---

## 🎮 After Setup

Once your server is deployed:

**To play with friends:**
1. Send them: https://andreyburym.github.io/Ches/
2. Both click "Connect to Server"
3. One creates lobby (gets 6-digit code)
4. Other joins with code
5. Play chess! ♟️

---

## 🆘 Need Help?

**Check these guides:**
- Simple setup: `GLITCH-SETUP.md`
- Detailed setup: `MULTIPLAYER-SETUP.md`
- Troubleshooting: `DEPLOYMENT.md`

**Common Issues:**
- Server won't start → Check logs, verify code copied correctly
- Can't connect → Make sure URL in `index.html` is correct
- Takes long to connect → Normal! Free servers sleep, wait 30 seconds

---

## 🎉 Bottom Line

**If you want to play RIGHT NOW:**
→ Use Glitch (5 minutes)

**If you want the best long-term solution:**
→ Use Render (10 minutes)

**Both are 100% free forever!** 🎁

Pick one and follow the guide. You'll be playing with friends in under 10 minutes! 🚀
