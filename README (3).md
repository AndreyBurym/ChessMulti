# Chess Game with Real Multiplayer

A fully-featured chess game with real-time multiplayer capabilities built with HTML, CSS, and JavaScript. Play against AI or challenge your friends online!

## 🎮 [Play Now](https://andreyburym.github.io/Ches/)

## ✨ Features

### Core Chess Features
- ♟️ Full chess rules implementation
- 🎯 Legal move highlighting
- 👑 Check and checkmate detection
- 🔄 Castling (kingside and queenside)
- 🎭 En passant captures
- 👸 Pawn promotion
- ⚡ Premove support
- ↩️ Undo moves
- 🔄 Flip board

### AI Opponents
- 🤖 Multiple difficulty levels
- 🧠 Smart move evaluation
- 🎯 Strategic positioning

### Multiplayer Features
- 🌐 Real-time WebSocket multiplayer
- 🔐 Password-protected lobbies
- 🎲 Random 6-character lobby codes
- 👥 Two-player support
- 🔄 Automatic reconnection
- ⚡ Move synchronization
- 📡 Connection status indicator

## 🚀 Quick Start

### Play Online
Simply visit: [https://andreyburym.github.io/Ches/](https://andreyburym.github.io/Ches/)

### Play Locally
1. Clone this repository
2. Open `index.html` in your browser
3. Start playing!

### Host Multiplayer Server
For real multiplayer functionality, you'll need to run the WebSocket server:

```bash
# Install dependencies
npm install

# Start the server
npm start
```

The server will run on `http://localhost:8080` by default.

## 🎯 How to Play

### Single Player (vs AI)
1. Click "Play vs Computer"
2. Select your color (White/Black)
3. Choose AI difficulty
4. Start playing!

### Multiplayer (Online)
1. One player clicks "Create Lobby"
2. Share the 6-character lobby code
3. Other player clicks "Join Lobby" and enters the code
4. Game starts automatically after 5 seconds!

## 🛠️ Technical Details

### Built With
- Pure JavaScript (no frameworks)
- WebSocket for real-time communication
- HTML5 Canvas for piece rendering
- CSS3 for styling

### Server Technology
- Node.js
- ws (WebSocket library)
- Express-ready architecture

## 📦 Project Structure

```
chess-game/
├── index.html              # Main game file
├── chess-server.js         # WebSocket server
├── package.json           # Server dependencies
├── README.md              # This file
└── LICENSE               # MIT License
```

## 🌐 Deploying Multiplayer

### Option 1: Render.com (Recommended)
1. Create account at [render.com](https://render.com)
2. Create new "Web Service"
3. Connect your GitHub repository
4. Set build command: `npm install`
5. Set start command: `npm start`
6. Deploy!

### Option 2: Railway.app
1. Create account at [railway.app](https://railway.app)
2. Click "New Project" → "Deploy from GitHub"
3. Select this repository
4. Railway auto-deploys

### Option 3: Your Own Server
```bash
# Upload files to your server
scp chess-server.js package.json user@yourserver.com:~/chess/

# Install and run
cd ~/chess
npm install
node chess-server.js

# Or use PM2 for production
npm install -g pm2
pm2 start chess-server.js
pm2 save
```

After deploying, update the `wsUrl` variable in `index.html`:
```javascript
var wsUrl = 'wss://your-server-url.com';
```

## 🎮 Controls

- Click on a piece to select it
- Click on a highlighted square to move
- Click "Undo" to take back your last move
- Click "Flip Board" to rotate the board
- Click "New Game" to start over

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🐛 Known Issues

- Server needs to be publicly accessible for multiplayer to work between different networks
- No spectator mode (yet!)
- No move history replay (coming soon!)

## 🔮 Future Features

- [ ] Chat system
- [ ] Match history
- [ ] ELO rating system
- [ ] Spectator mode
- [ ] Game replay
- [ ] Time controls
- [ ] Tournament mode

## 👨‍💻 Author

Created by [Your Name]

## 🙏 Acknowledgments

- Chess piece designs
- WebSocket implementation inspiration
- Community feedback

---

**Enjoy your game! ♟️**
