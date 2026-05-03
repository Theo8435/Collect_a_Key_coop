# By Theo8435

# 🔑 Collect a Key — Co-op Edition

A browser-based co-op platformer for 2–4 players. **No server required** — runs entirely in the browser via WebRTC peer-to-peer connections. Deploy to GitHub Pages and share the link!

## 🎮 Play Now

Just open `index.html` in any modern browser, or deploy to GitHub Pages.

## 🚀 Deploy to GitHub Pages (free, instant)

1. Fork or upload this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Click **Save** — your game will be live at `https://yourusername.github.io/repo-name`
5. Share that URL with friends!

## 👥 How to Play

### Starting a Session
- One player clicks **Create Room** → gets a 4-letter code (e.g. `KXRQ`)
- Others click **Join Room** → enter the code
- Host clicks **▶ Start Game** when 2–4 players are ready

### In-Game
| Key | Action |
|-----|--------|
| Arrow Keys / WASD | Move |
| Space / W / ↑ | Jump |
| R | Restart current level |

### Co-op Rules
- Each player plays on **their own copy of the same level** simultaneously
- **See teammates** as colored ghosts on your screen
- **Stand on each other** to reach higher platforms — use your teammate as a stepping stone!
- Each player must collect **their own key** and reach **their own door**
- Advance through all **30 levels**

### 🎙️ Voice Chat
- Click **Mic: OFF** in the side panel to enable your microphone
- Talk to teammates in real-time via WebRTC audio
- Speaking indicator lights up green when someone is talking

### 💬 Text Chat
- Type messages in the side panel chat box
- Press Enter or click → to send

## 🛠️ Technical Details

- **Networking**: PeerJS (WebRTC) — peer-to-peer, no backend server
- **Voice**: WebRTC MediaStream API
- **Signalling**: PeerJS public cloud server (free)
- **Hosting**: Any static file host (GitHub Pages, Netlify, etc.)

## 📁 File Structure

```
index.html   ← entire game (single file, no dependencies except PeerJS CDN)
README.md
```

## 🎨 Player Colors

| Player | Color |
|--------|-------|
| Host (Player 1) | 🔵 Blue |
| Player 2 | 🩷 Pink |
| Player 3 | 🟢 Green |
| Player 4 | 🟠 Orange |
