# ⌨️ Command Console Feature - User Guide

## What's New?

I've added a **command-line console** at the bottom of your chess game! Now you can type commands to connect to servers without clicking buttons.

---

## 🎮 How to Use

### The Console
Look at the bottom of your screen - you'll see a dark terminal-style console that looks like this:

```
Type commands like: connect ws://localhost:8080 or connect wss://your-server.com
chess> [type here]                                           ● Disconnected
```

### Available Commands

#### 1. **Connect to a Server**
```bash
connect ws://localhost:8080
```
or for secure connections:
```bash
connect wss://your-server.glitch.me
```

**Examples:**
- Local testing: `connect ws://localhost:8080`
- Glitch server: `connect wss://my-chess-server.glitch.me`
- Render server: `connect wss://my-chess-server.onrender.com`

#### 2. **Disconnect**
```bash
disconnect
```
Closes the current server connection.

#### 3. **Check Status**
```bash
status
```
Shows connection status and current lobby info.

#### 4. **Help**
```bash
help
```
Shows list of available commands.

#### 5. **Clear Console**
```bash
clear
```
Clears the output message.

---

## 🎯 Quick Examples

### Connect to Local Server
```bash
chess> connect ws://localhost:8080
Connecting to ws://localhost:8080...
✓ Successfully connected to server!
```

### Connect to Glitch
```bash
chess> connect wss://my-project.glitch.me
Connecting to wss://my-project.glitch.me...
✓ Successfully connected to server!
```

### Check Connection
```bash
chess> status
Status: Connected | Lobby: ABC123
```

### Disconnect
```bash
chess> disconnect
Disconnected from server
```

---

## 🎨 Visual Indicators

### Connection Status (Top Right of Console)
- **● Disconnected** - Gray dot, not connected
- **● Connecting...** - Gray dot pulsing
- **● Connected** - Green dot, successfully connected

### Output Colors
- **Green** - Success messages
- **Yellow** - Info messages  
- **Red** - Error messages

---

## 💡 Pro Tips

1. **Press Enter** to execute commands (no button clicking needed!)

2. **Auto-complete URLs**: Just type the essential part
   ```bash
   connect ws://localhost:8080     ✓
   connect wss://my-app.glitch.me  ✓
   ```

3. **Case doesn't matter**: All commands work in any case
   ```bash
   CONNECT ws://localhost:8080   ✓
   Connect ws://localhost:8080   ✓
   connect ws://localhost:8080   ✓
   ```

4. **The old buttons still work!** The console is just an alternative way to connect.

5. **Watch the status indicator** - it shows real-time connection status

---

## 🛠️ Common Use Cases

### For Local Development
```bash
chess> connect ws://localhost:8080
chess> status
```

### For Playing with Friends (Glitch)
```bash
chess> connect wss://my-chess-game.glitch.me
# Wait for green status
# Create/join lobby as usual
```

### For Production (Render)
```bash
chess> connect wss://my-chess-server.onrender.com
# Wait for connection
# Game on!
```

### Quick Server Switch
```bash
chess> disconnect
chess> connect wss://different-server.com
```

---

## 🐛 Error Messages

### "URL must start with ws:// or wss://"
You forgot the protocol. Add `ws://` or `wss://`:
```bash
❌ connect localhost:8080
✓ connect ws://localhost:8080
```

### "Failed to connect to [url]"
The server isn't running or URL is wrong:
- Check if server is online
- Verify the URL is correct
- Make sure you're using `wss://` for HTTPS sites

### "Unknown command: xyz"
Command doesn't exist. Type `help` to see available commands.

---

## 🎮 Integration with Game

The console works seamlessly with the existing multiplayer features:

1. **Connect via console**
   ```bash
   chess> connect wss://your-server.com
   ```

2. **Use the GUI as normal**
   - Click "Create Lobby" button
   - Click "Join Lobby" button
   - Play your game!

3. **Check status anytime**
   ```bash
   chess> status
   ```

The console and buttons work together - use whatever you prefer!

---

## 🚀 Advanced Usage

### Quick Connection Workflow
```bash
# Start
chess> connect wss://my-server.glitch.me

# Check
chess> status

# Play games...

# When done
chess> disconnect
```

### Developer Mode
```bash
# Local testing
chess> connect ws://localhost:8080
chess> status

# Switch to production
chess> disconnect
chess> connect wss://production-server.com
```

---

## 📝 File Name

The updated HTML file with console is: **`index-with-console.html`**

To use it:
1. Replace your current `index.html` with this file
2. Or rename `index-with-console.html` to `index.html`
3. Upload to GitHub
4. The console will appear at the bottom of your game!

---

## ✨ Features

✅ Type commands directly - no clicking
✅ Real-time connection status indicator  
✅ Color-coded output (success/error/info)
✅ Works alongside existing buttons
✅ Keyboard-friendly (just press Enter)
✅ Retro terminal aesthetic 🎨
✅ Hints shown in console
✅ Auto-clear messages after 5 seconds

---

## 🎉 Enjoy!

Now you have a cool command-line interface for your chess game! Type away and connect to servers like a pro developer! ⌨️♟️

**Protip**: Try typing `help` as your first command to see what's available!
