# Deployment Guide for Chess Game

## 📋 GitHub Pages Setup (For the Game Interface)

Your GitHub Pages is already set up, but here's what you need to do:

### Fix the Current Issue

**Problem**: GitHub Pages shows only "Ches" title because it can't find `index.html`

**Solution**: Rename your main HTML file

1. In your repository, go to the file: `chess-with-real-multiplayer__1_.html`
2. Click the pencil icon (Edit)
3. Change the filename to: `index.html`
4. Commit the changes

**OR** via command line:
```bash
git mv chess-with-real-multiplayer__1_.html index.html
git commit -m "Rename to index.html for GitHub Pages"
git push
```

### Verify GitHub Pages Settings

1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under "Source", ensure it's set to deploy from `main` branch, `/ (root)` folder
4. Save if needed
5. Wait 1-2 minutes for the site to update
6. Visit: `https://andreyburym.github.io/Ches/`

---

## 🌐 Deploying the Multiplayer Server

The game interface is hosted on GitHub Pages, but the WebSocket server needs a separate hosting platform.

### Option 1: Render.com (Free, Recommended)

1. **Create Account**
   - Go to [render.com](https://render.com)
   - Sign up with GitHub

2. **Create New Web Service**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Or manually upload `chess-server.js` and `package.json`

3. **Configure Service**
   - Name: `chess-multiplayer-server`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Free instance type

4. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment (2-3 minutes)
   - Copy your server URL: `https://your-app-name.onrender.com`

5. **Update Your Game**
   - In `index.html`, find the line:
   ```javascript
   var wsUrl = 'ws://localhost:8080';
   ```
   - Change it to:
   ```javascript
   var wsUrl = 'wss://your-app-name.onrender.com';
   ```
   - Commit and push to GitHub

### Option 2: Railway.app (Free)

1. **Create Account**
   - Go to [railway.app](https://railway.app)
   - Sign in with GitHub

2. **Deploy**
   - Click "New Project"
   - Select "Deploy from GitHub"
   - Choose your repository
   - Railway auto-detects Node.js

3. **Get URL**
   - Click on your deployment
   - Go to Settings → Generate Domain
   - Copy the public URL

4. **Update Game**
   - Same as Render.com step 5 above

### Option 3: Heroku (Free Tier Ended, but Good Option if Paid)

```bash
# Install Heroku CLI
# Create Procfile
echo "web: node chess-server.js" > Procfile

# Deploy
heroku create your-chess-server
git push heroku main
heroku open
```

### Option 4: Your Own VPS (DigitalOcean, Linode, etc.)

```bash
# SSH into your server
ssh user@yourserver.com

# Install Node.js (if not installed)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Upload files
scp chess-server.js package.json user@yourserver.com:~/chess/

# Setup
cd ~/chess
npm install

# Run with PM2 (recommended for production)
sudo npm install -g pm2
pm2 start chess-server.js --name chess-server
pm2 startup
pm2 save

# Or run with systemd
sudo nano /etc/systemd/system/chess-server.service
```

**systemd service file**:
```ini
[Unit]
Description=Chess Multiplayer Server
After=network.target

[Service]
Type=simple
User=youruser
WorkingDirectory=/home/youruser/chess
ExecStart=/usr/bin/node chess-server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable chess-server
sudo systemctl start chess-server
```

---

## 🔧 Configuration

### Update WebSocket URL in Your Game

After deploying the server, you need to update the WebSocket URL in `index.html`:

**Find this line** (around line 2000-3000):
```javascript
var wsUrl = 'ws://localhost:8080';
```

**Change to your deployed server**:
```javascript
// For Render.com
var wsUrl = 'wss://your-app.onrender.com';

// For Railway.app  
var wsUrl = 'wss://your-app.up.railway.app';

// For custom domain
var wsUrl = 'wss://chess-server.yourdomain.com';
```

**Important**: Use `wss://` (secure WebSocket) for HTTPS sites, not `ws://`

---

## 🧪 Testing Your Deployment

### Test GitHub Pages
1. Visit `https://andreyburym.github.io/Ches/`
2. You should see the full chess game interface
3. Try playing against AI (should work without server)

### Test Multiplayer Server
1. Click "Connect to Server" button
2. Should see "Connected to server" message
3. Try creating a lobby
4. Open another browser/incognito window
5. Join the lobby with the code
6. Test gameplay

### Troubleshooting

**GitHub Pages shows blank page or just "Ches"**
- Ensure file is named `index.html` (not `chess-with-real-multiplayer__1_.html`)
- Check GitHub Pages is enabled in Settings
- Wait 1-2 minutes after pushing changes

**Can't connect to multiplayer server**
- Check server is running (visit the URL in browser - should see "Chess multiplayer server running")
- Verify `wsUrl` in `index.html` matches your server URL
- Ensure you're using `wss://` (not `ws://`) for HTTPS sites
- Check browser console (F12) for connection errors

**Lobby creation fails**
- Check server logs for errors
- Verify WebSocket connection is open (look for green indicator)
- Try refreshing the page

**Moves not syncing between players**
- Check both players are in the same lobby
- Verify server is receiving messages (check logs)
- Ensure WebSocket connection is stable

---

## 📊 Monitoring

### Render.com
- View logs in the dashboard
- Monitor CPU/memory usage
- Set up health checks

### Railway.app
- View deployment logs
- Monitor metrics
- Configure custom domains

### PM2 (VPS)
```bash
pm2 logs chess-server        # View logs
pm2 status                    # Check status
pm2 restart chess-server      # Restart if needed
pm2 monit                     # Monitor resources
```

---

## 🔒 Security Considerations

For production deployment:
1. Enable rate limiting on the server
2. Validate moves server-side (not just client-side)
3. Add CORS headers if needed
4. Use environment variables for configuration
5. Set up HTTPS/WSS
6. Consider adding authentication

---

## 💡 Pro Tips

1. **Free Tier Sleeping**: Free servers on Render.com sleep after inactivity. First connection may take 30-60 seconds.

2. **Keep Server Alive**: Use a service like [UptimeRobot](https://uptimerobot.com/) to ping your server every 5 minutes.

3. **Custom Domain**: Point your domain to GitHub Pages and server for a professional setup.

4. **Environment Variables**: Store WebSocket URL as environment variable for easy updates.

---

## ✅ Deployment Checklist

- [ ] Rename HTML file to `index.html`
- [ ] Push to GitHub
- [ ] Verify GitHub Pages is enabled
- [ ] Deploy server to hosting platform
- [ ] Get server URL
- [ ] Update `wsUrl` in `index.html`
- [ ] Push updated `index.html`
- [ ] Test game interface
- [ ] Test multiplayer connection
- [ ] Test full gameplay with two players
- [ ] Share with friends! 🎉

---

## 🆘 Need Help?

If you run into issues:
1. Check browser console (F12) for errors
2. Check server logs
3. Verify all URLs are correct
4. Ensure WebSocket protocol matches (ws vs wss)
5. Test locally first before deploying
