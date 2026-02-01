# 🌐 Deploy Your Chess Multiplayer Server - Step by Step

## Quick Overview
Your friends can't join because the server is running on `localhost:8080`, which only works on your computer. We need to deploy it to the internet!

**Easiest Solution**: Deploy to Render.com (100% free, takes 10 minutes)

---

## 📦 Step 1: Prepare Your GitHub Repository

### Option A: Add Files to Your Existing Repository

1. Go to your repository: https://github.com/andreyburym/Ches
2. Click "Add file" → "Upload files"
3. Upload these files:
   - `chess-server.js`
   - `package.json`
4. Commit the changes

### Option B: Use Git Command Line

```bash
cd /path/to/your/Ches/repository

# Copy the server files (they're in the downloads I gave you)
# Then add and commit:
git add chess-server.js package.json
git commit -m "Add multiplayer server files"
git push origin main
```

---

## 🚀 Step 2: Deploy to Render.com (FREE)

### 2.1 Create Account
1. Go to: https://render.com
2. Click "Get Started" or "Sign Up"
3. Sign up with GitHub (easiest option)
4. Authorize Render to access your repositories

### 2.2 Create Web Service
1. Click **"New +"** button (top right)
2. Select **"Web Service"**
3. Connect your GitHub repository:
   - Click "Connect account" if needed
   - Find and select your `Ches` repository
   - Click "Connect"

### 2.3 Configure the Service
Fill in these settings:

- **Name**: `chess-multiplayer-server` (or any name you like)
- **Region**: Choose closest to you
- **Branch**: `main` (or `master`)
- **Root Directory**: Leave blank
- **Environment**: `Node`
- **Build Command**: `npm install`
- **Start Command**: `npm start`
- **Instance Type**: Select **"Free"** ⭐

### 2.4 Deploy!
1. Click **"Create Web Service"** button at the bottom
2. Wait 2-3 minutes while Render deploys your server
3. You'll see logs appearing - wait for "Chess multiplayer server running on port..."
4. Your server is now live! 🎉

### 2.5 Get Your Server URL
At the top of the Render dashboard, you'll see your server URL:
- Format: `https://chess-multiplayer-server.onrender.com`
- Or similar (depends on your chosen name)
- **Copy this URL** - you'll need it in the next step!

---

## 🔧 Step 3: Update Your Game to Use the Server

Now we need to tell your chess game to connect to your new server instead of localhost.

### 3.1 Edit index.html in GitHub
1. Go to your repository: https://github.com/andreyburym/Ches
2. Click on `index.html` (or `chess-with-real-multiplayer__1_.html` if you haven't renamed it yet)
3. Click the **pencil icon** ✏️ (Edit this file)
4. Press `Ctrl+F` (or `Cmd+F` on Mac) and search for: `localhost:8080`
5. You should find this line (around line 1347):
   ```javascript
   var wsUrl = 'ws://localhost:8080';
   ```
6. Replace it with your Render URL:
   ```javascript
   var wsUrl = 'wss://your-app-name.onrender.com';
   ```
   ⚠️ **Important**: 
   - Use `wss://` (NOT `ws://`) - the extra 's' is for secure connection
   - Replace `your-app-name` with your actual Render app name
   - Remove the `:8080` port number

### Example:
**Before:**
```javascript
var wsUrl = 'ws://localhost:8080';
```

**After:**
```javascript
var wsUrl = 'wss://chess-multiplayer-server.onrender.com';
```

7. Scroll down and click **"Commit changes"**
8. Wait 1-2 minutes for GitHub Pages to update

---

## 🎮 Step 4: Test It!

### Test by Yourself First
1. Go to your game: https://andreyburym.github.io/Ches/
2. Click **"Connect to Server"** button
3. You should see "Connected to server" ✅
4. Click **"Create Lobby"**
5. You should get a 6-character code (e.g., "ABC123")

### Test with a Friend
1. Open your game in another browser/incognito window
2. Or send the link to a friend: https://andreyburym.github.io/Ches/
3. Click **"Connect to Server"**
4. Click **"Join Lobby"**
5. Enter the lobby code
6. Game should start automatically! 🎉

---

## 🎯 Complete Configuration Checklist

- [ ] `chess-server.js` uploaded to GitHub
- [ ] `package.json` uploaded to GitHub
- [ ] Render.com account created
- [ ] Web Service created on Render
- [ ] Server deployed successfully (shows as "Live")
- [ ] Server URL copied
- [ ] `index.html` updated with new WebSocket URL
- [ ] Using `wss://` (not `ws://`)
- [ ] No port number in URL
- [ ] Changes committed to GitHub
- [ ] GitHub Pages updated (wait 2 minutes)
- [ ] Tested connection
- [ ] Tested with friend

---

## 🐛 Troubleshooting

### "Can't connect to server"
**Check:**
1. Server is "Live" on Render (not sleeping)
2. URL in `index.html` matches your Render URL exactly
3. You're using `wss://` (with the 's')
4. No `:8080` in the URL
5. Wait 1-2 minutes after committing changes

**Solution:**
- Visit your Render URL in browser - you should see "Cannot GET /" (that's normal!)
- Check Render logs for errors
- Try clicking "Manual Deploy" on Render dashboard

### "Server takes long to connect"
**This is normal!** Render's free tier:
- Goes to sleep after 15 minutes of inactivity
- Takes 30-60 seconds to wake up on first connection
- After waking, works instantly

**Solutions:**
1. Wait 60 seconds on first connection
2. Keep a browser tab open with your game
3. Use UptimeRobot.com to ping your server every 5 minutes (keeps it awake)

### "Lobby not found" or "Can't join"
**Check:**
1. Both players clicked "Connect to Server"
2. Both see "Connected" status (green indicator)
3. Lobby code is correct (6 characters)
4. Lobby hasn't timed out
5. Only 2 players per lobby

### Game works locally but not online
**Make sure:**
- You updated the `wsUrl` in `index.html`
- You're using `wss://` not `ws://`
- You committed and pushed changes
- GitHub Pages updated (clear browser cache if needed)

---

## 💡 Pro Tips

### Keep Your Server Awake (Optional)
Free Render servers sleep after 15 minutes. To keep it awake:

1. Go to: https://uptimerobot.com
2. Create free account
3. Add new monitor:
   - Type: HTTP(s)
   - URL: Your Render URL
   - Interval: 5 minutes
4. This pings your server every 5 minutes, keeping it awake

### Check Server Status
Visit: `https://your-app-name.onrender.com` in browser
- Should see: "Cannot GET /" (this is normal - server is running!)
- If offline: Check Render dashboard

### View Server Logs
On Render dashboard:
1. Click on your service
2. Click "Logs" tab
3. See real-time connection logs
4. Useful for debugging

### Test WebSocket Connection
Use this tool: https://www.websocket.org/echo.html
- Connect to: `wss://your-app-name.onrender.com`
- Should connect successfully

---

## 📱 Share with Friends

Once everything works, share:
- **Game Link**: https://andreyburym.github.io/Ches/
- **Instructions**: 
  1. Click "Connect to Server"
  2. One person creates lobby and shares code
  3. Other person joins with code
  4. Play chess together!

---

## 🆘 Still Having Issues?

1. **Check Render logs** - Click "Logs" tab on Render dashboard
2. **Check browser console** - Press F12, look for red errors
3. **Verify files** - Make sure `chess-server.js` and `package.json` are on GitHub
4. **Wait longer** - First connection to free Render server takes 60 seconds
5. **Try different browser** - Test in Chrome incognito mode

---

## 🎉 Success!

When it works, you should be able to:
- ✅ Connect from anywhere in the world
- ✅ Create lobbies with 6-digit codes
- ✅ Share codes with friends
- ✅ Play real-time multiplayer chess
- ✅ See moves instantly synchronized

**Enjoy your multiplayer chess game!** ♟️
