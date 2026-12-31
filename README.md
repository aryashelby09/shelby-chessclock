# ♟️ Shelby ChessClock — Arcane Edition

**A luxury, mobile-first physical chess clock, Grand Tournament Arena, and free 3-engine game review studio — built as an installable, zero-backend Progressive Web App (PWA).**

[](https://aryashelby09.github.io/shelby-chessclock/)
[Version](https://www.google.com/search?q=https://github.com/aryashelby09/shelby-chessclock)
[](https://aryashelby09.github.io/shelby-chessclock/)
[](https://aryashelby09.github.io/shelby-chessclock/)

> **Play Live:** [https://aryashelby09.github.io/shelby-chessclock/](https://aryashelby09.github.io/shelby-chessclock/)

---

## ✨ Overview

**Shelby ChessClock — Arcane Edition** brings the feel of a carved walnut-and-gold tournament chronometer to your phone or desktop browser, paired with a full local **Tournament Arena** and **Free 3-Engine Game Review** powered by Lichess Cloud Eval and in-browser Stockfish 19 Lite NNUE WebAssembly. Everything runs 100% client-side with instant offline support and zero account requirements.

---

## 🚀 Key Features

### ⏱️ Physical Split-Screen Chess Clock
- **Tournament Presets & Custom Controls:** One-tap `10 MIN`, `5 MIN`, `15 MIN`, and `CUSTOM` time controls with increment support.
- **Over-the-Board Ergonomics:** 180° flipped top player (`Opposite` mode), instant side `Swap`, and responsive split-screen touch targets.
- **Precision Time Tracking:** Monotonic `performance.now()` timing with `visibilitychange` background sync, tracking **exact time spent by each player** alongside remaining clock time.
- **Illegal Move Counter:** Selectable **2 or 3 illegal moves** limit with instant visual and acoustic alerts.
- **Match Controls:** Dedicated `Win`, `Resign`, and opponent-confirmed `Draw` (`YES / NO` banner) actions.

### 🏆 Shelby Grand Arena (Tournament Mode)
- **Two Tournament Formats:** Run **Knockout Brackets** (with automatic BYE handling) or **Round Robin Leagues** with live standings and fixtures.
- **Roster Builder:** Add participating players, load sample rosters, and optionally shuffle seeds before launch.
- **Official Written Rewards Plaque:** Define and display 1st Place Champion, 2nd Place Runner-Up, and 3rd Place / Special Prize rewards right inside the arena.
- **1-Tap Live Clock Integration:** Launch any fixture straight into the Shelby Live Clock pre-loaded with player names and rules—results save automatically back into the bracket.
- **Champion Podium Ceremony:** Dedicated winner screen with one-tap **Copy Official Winner Announcement**.

### 🔍 Free 3-Engine Game Review
- **Flexible Game Import:** Pull recent games directly by **Chess.com** or **Lichess** username, paste/upload any `.pgn` file, or explore a built-in sample game.
- **Multi-Engine Analysis:** Combines **Lichess Cloud Eval** (Depth 40+, MultiPV 3) with in-browser **Stockfish 19 Lite NNUE WASM** (with automatic Stockfish 17.1 NNUE and Stockfish 10 asm.js fallbacks) plus MultiPV cross-checking.
- **Move Classification & Accuracy:** Full move quality breakdown, accuracy scoring, GPU-accelerated piece gliding, Pro Transport Deck, and **Full Screen Review Mode** with slide-up Report, Moves, and Lines drawers.
- **10 Chessboard Themes & 6 Refined Pure SVG Piece Sets:** Switch live between `Tournament Green`, `Walnut & Maple`, `Wizard's Marble`, `Icy Sea`, `Ocean Blue`, `Lichess Brown`, `Obsidian Slate`, `Royal Purple`, `Forest Emerald`, and `Rosewood & Sand`, paired with `Neo Staunton`, `Wizard's Stone`, `Carved Wood 3D`, `Arcane Royal Gold`, `Classic Flat`, and `Crystal Glass`.

### 📊 Match History, Cross-Phone Hand-Off & Admin Vault
- **Detailed Match Logs & Live Score Card:** Records exact start-to-end timestamps, match duration, per-player time taken, remaining clocks, move counts, illegal penalties, and editable notes, summarized in a live **Score Card & Player Leaderboard**.
- **Cross-Phone Hand-Off (`#resume=...`):** Pause a live match and share a link to continue seamlessly on another phone.
- **Result Save-Back (`#import-result=...`):** Share finished score cards back to your primary device so every game stays recorded in one history.
- **Admin Key Vault:** Protected results hub (case-insensitive customizable key, default `SHELBY-ADMIN`) to view all player result cards, export JSON backups, or optionally sync with a Firebase Realtime Database URL.

### 🎨 Luxury Themes & Custom Sound Engine
- **8 App Themes:** `Walnut Royale`, `Obsidian Gold`, `Panisa Minimal`, `Tournament Classic`, `Emerald Sovereign`, `Crimson Velvet`, `Midnight Sapphire`, and `Arcane Amethyst`.
- **Synthesized Acoustic Engine:** 3 Web Audio sound packs (`Classic Wooden`, `Grandmaster Tournament`, `Digital Precision`), 13 distinct events including a **Half-Time Over** chime, plus unlimited custom audio uploads saved locally in IndexedDB.

---

## 📱 Install as an App (PWA)

1. Open [https://aryashelby09.github.io/shelby-chessclock/](https://aryashelby09.github.io/shelby-chessclock/) on Android (Chrome), iOS (Safari), or Desktop (Chrome / Edge).
2. Tap the **Install** button in the top bar—or choose **Add to Home Screen** from your browser menu.
3. Once installed, the app runs full-screen offline, automatically hides the Install button, and fetches future updates cleanly via its Network-First Service Worker (`sw.js`) without wiping your saved history, tournaments, or settings.

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Core UI** | Single-file HTML5, CSS3, Tailwind CSS (`3.4.17`), Vanilla JavaScript |
| **Chess Logic & Review** | `chess.js`, Stockfish 19 Lite NNUE WASM, Lichess Cloud Eval API, Chess.com & Lichess Public APIs |
| **Audio Engine** | Web Audio API (procedural synthesis) + IndexedDB custom audio storage |
| **Persistence & Offline** | `localStorage`, IndexedDB, Web App Manifest, Network-First Service Worker (`sw.js`) |
| **Hosting** | GitHub Pages (static zero-backend deployment) |

---

## 📂 Repository Structure

| File | Purpose |
| :--- | :--- |
| `index.html` | Complete self-contained Shelby ChessClock v20 web application |
| `manifest.json` | PWA metadata, display mode, theme colors, and app icons |
| `sw.js` | Network-First HTML / Cache-First asset Service Worker (`shelby-chessclock-v20`) |
| `icon-192.png` / `icon-512.png` | Home-screen and splash icons |
| `_headers` | Optional static caching and security headers |

---

## 📄 License

Built for personal, club, and over-the-board chess play by [@aryashelby09](https://www.google.com/search?q=https://github.com/aryashelby09).
