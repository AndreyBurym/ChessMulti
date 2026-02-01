# 🎯 EASIEST METHOD - Deploy to Glitch (5 Minutes!)

Glitch is the absolute easiest way to deploy your server. No command line, no complex setup!

---

## 🚀 Step 1: Create Glitch Project (2 minutes)

1. **Go to Glitch**: https://glitch.com
2. **Sign up** with GitHub (or email)
3. Click **"New Project"** button
4. Select **"glitch-hello-node"** (Node.js starter)
5. Your project is created instantly! 🎉

---

## 📝 Step 2: Add Your Server Code (2 minutes)

### 2.1 Delete Default Files
In the left sidebar, delete:
- `server.js` (click the three dots → Delete)
- Keep `package.json`

### 2.2 Create chess-server.js
1. Click **"New File"** button
2. Name it: `chess-server.js`
3. Copy and paste this code:

```javascript
const WebSocket = require('ws');
const http = require('http');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

const lobbies = new Map();

function generateLobbyCode() {
    return Math.random().toString(36).substring(2, 8).toUpperCase();
}

wss.on('connection', (ws) => {
    console.log('New client connected');
    
    ws.on('message', (message) => {
        try {
            const data = JSON.parse(message);
            console.log('Received:', data.type);
            
            switch(data.type) {
                case 'CREATE_LOBBY':
                    handleCreateLobby(ws, data);
                    break;
                case 'JOIN_LOBBY':
                    handleJoinLobby(ws, data);
                    break;
                case 'MAKE_MOVE':
                    handleMove(ws, data);
                    break;
                case 'CANCEL_LOBBY':
                    handleCancelLobby(ws, data);
                    break;
                case 'DISCONNECT':
                    handleDisconnect(ws);
                    break;
            }
        } catch (error) {
            console.error('Error processing message:', error);
        }
    });
    
    ws.on('close', () => {
        console.log('Client disconnected');
        handleDisconnect(ws);
    });
});

function handleCreateLobby(ws, data) {
    const code = generateLobbyCode();
    const lobby = {
        code: code,
        name: data.lobbyName || 'Chess Game',
        hasPassword: data.hasPassword || false,
        password: data.password || null,
        host: ws,
        guest: null,
        hostColor: 'white',
        guestColor: 'black'
    };
    
    lobbies.set(code, lobby);
    ws.lobbyCode = code;
    ws.isHost = true;
    
    ws.send(JSON.stringify({
        type: 'LOBBY_CREATED',
        code: code,
        color: 'white'
    }));
    
    console.log(`Lobby created: ${code}`);
}

function handleJoinLobby(ws, data) {
    const lobby = lobbies.get(data.code);
    
    if (!lobby) {
        ws.send(JSON.stringify({
            type: 'ERROR',
            message: 'Lobby not found'
        }));
        return;
    }
    
    if (lobby.guest) {
        ws.send(JSON.stringify({
            type: 'ERROR',
            message: 'Lobby is full'
        }));
        return;
    }
    
    if (lobby.hasPassword && lobby.password !== data.password) {
        ws.send(JSON.stringify({
            type: 'ERROR',
            message: 'Incorrect password'
        }));
        return;
    }
    
    lobby.guest = ws;
    ws.lobbyCode = data.code;
    ws.isHost = false;
    
    ws.send(JSON.stringify({
        type: 'LOBBY_JOINED',
        code: data.code,
        color: 'black'
    }));
    
    lobby.host.send(JSON.stringify({
        type: 'OPPONENT_JOINED'
    }));
    
    setTimeout(() => {
        if (lobby.host && lobby.guest) {
            lobby.host.send(JSON.stringify({ type: 'START_GAME', color: 'white' }));
            lobby.guest.send(JSON.stringify({ type: 'START_GAME', color: 'black' }));
        }
    }, 5000);
    
    console.log(`Player joined lobby: ${data.code}`);
}

function handleMove(ws, data) {
    const lobby = lobbies.get(ws.lobbyCode);
    if (!lobby) return;
    
    const opponent = ws.isHost ? lobby.guest : lobby.host;
    if (opponent && opponent.readyState === WebSocket.OPEN) {
        opponent.send(JSON.stringify({
            type: 'OPPONENT_MOVE',
            move: data.move
        }));
    }
}

function handleCancelLobby(ws, data) {
    const lobby = lobbies.get(data.code);
    if (!lobby) return;
    
    if (lobby.guest) {
        lobby.guest.send(JSON.stringify({
            type: 'LOBBY_CANCELLED',
            message: 'Host cancelled the lobby'
        }));
    }
    
    lobbies.delete(data.code);
    console.log(`Lobby cancelled: ${data.code}`);
}

function handleDisconnect(ws) {
    if (!ws.lobbyCode) return;
    
    const lobby = lobbies.get(ws.lobbyCode);
    if (!lobby) return;
    
    const opponent = ws.isHost ? lobby.guest : lobby.host;
    if (opponent && opponent.readyState === WebSocket.OPEN) {
        opponent.send(JSON.stringify({
            type: 'OPPONENT_DISCONNECTED',
            message: 'Your opponent disconnected'
        }));
    }
    
    lobbies.delete(ws.lobbyCode);
    console.log(`Lobby closed due to disconnect: ${ws.lobbyCode}`);
}

const PORT = process.env.PORT || 8080;
server.listen(PORT, () => {
    console.log(`Chess multiplayer server running on port ${PORT}`);
});
```

### 2.3 Update package.json
1. Click on `package.json` in the left sidebar
2. Replace everything with:

```json
{
  "name": "chess-multiplayer-server",
  "version": "1.0.0",
  "description": "WebSocket server for chess multiplayer",
  "main": "chess-server.js",
  "scripts": {
    "start": "node chess-server.js"
  },
  "dependencies": {
    "ws": "^8.14.2"
  },
  "engines": {
    "node": "16.x"
  }
}
```

3. Glitch will automatically install dependencies and restart your server!

---

## 🔗 Step 3: Get Your Server URL (30 seconds)

1. Click **"Share"** button (top right)
2. Copy the **"Live App"** URL
3. It looks like: `https://your-project-name.glitch.me`

**Your server is now live!** 🎉

---

## 🎮 Step 4: Update Your Game (1 minute)

1. Go to your GitHub repository: https://github.com/andreyburym/Ches
2. Click on `index.html`
3. Click the pencil icon ✏️
4. Find this line (Ctrl+F for `localhost:8080`):
   ```javascript
   var wsUrl = 'ws://localhost:8080';
   ```
5. Change it to:
   ```javascript
   var wsUrl = 'wss://your-project-name.glitch.me';
   ```
   ⚠️ Replace `your-project-name` with your actual Glitch project name
   ⚠️ Use `wss://` (NOT `ws://`)
   
6. Commit changes
7. Wait 2 minutes for GitHub Pages to update

---

## ✅ Test It!

1. Go to: https://andreyburym.github.io/Ches/
2. Click **"Connect to Server"**
3. You should see "Connected to server" ✅
4. Create a lobby and test with a friend!

---

## 🎯 Quick Comparison: Glitch vs Render

| Feature | Glitch | Render |
|---------|--------|--------|
| Setup Time | 5 min | 10 min |
| Difficulty | Easiest | Easy |
| GitHub Required? | No | Yes |
| Always On? | Yes (with boost) | No (sleeps) |
| Free Tier | Limited hours | Unlimited (but sleeps) |
| Best For | Quick testing | Long-term hosting |

---

## 💡 Glitch Pro Tips

### Keep Project Awake
Glitch free projects sleep after 5 minutes of inactivity:

**Option 1**: Visit your game regularly
**Option 2**: Upgrade to Glitch Pro ($8/month - always awake)
**Option 3**: Use UptimeRobot to ping it every 5 minutes

### View Logs
1. Click **"Logs"** button (bottom left)
2. See real-time connection logs
3. Useful for debugging

### Make Project Private
1. Click project name (top left)
2. Click **"Make Private"**
3. Only you can see the code

---

## 🐛 Troubleshooting

### "Installing dependencies..." forever?
- Glitch is installing the `ws` package
- Usually takes 30 seconds
- If stuck, refresh the page

### Can't connect to server?
1. Check Glitch logs for errors
2. Make sure `chess-server.js` has no typos
3. Wait 1 minute after making changes
4. Verify URL in `index.html` matches Glitch URL exactly

### Project says "Sleeping"?
- Glitch projects sleep after inactivity
- Just visit your game URL - it wakes up in 5 seconds
- Use UptimeRobot to keep it awake

---

## 🎉 You're Done!

Your multiplayer chess server is now live on Glitch!

**Share with friends:**
- Game URL: https://andreyburym.github.io/Ches/
- Both players click "Connect to Server"
- Create lobby → Share code → Play!

**Glitch Advantages:**
- ✅ No GitHub required for server
- ✅ Code editor in browser
- ✅ Auto-saves and deploys
- ✅ Easy to edit and update
- ✅ See changes instantly

Enjoy! ♟️
