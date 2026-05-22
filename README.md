# Deb-web

> A fully simulated Debian GNOME desktop — running entirely in your browser.

![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-in%20development-orange)
![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)

---

## What is this?

WebDebian is a browser-based simulation of a Debian Linux desktop environment.  
No installation. No virtual machine. Just open a tab and start using it.

It looks and feels like real Debian — you get a working desktop, a terminal, a file manager, a browser, and more. It's built with plain HTML, CSS and JavaScript on the frontend, and Node.js on the backend.

> **Inspired by** [webvm.io](https://webvm.io) — but taken further, with a full graphical desktop experience.

---

## Features

- 🖥️ **Full desktop GUI** — taskbar, app launcher, draggable & resizable windows
- 💻 **Terminal emulator** — with real commands (`ls`, `cd`, `mkdir`, `cat`, `echo`, and more)
- 📁 **Virtual filesystem** — a Debian-style directory structure, persisted server-side
- 🌐 **Built-in browser** — surf the web via iframes, with tabs and an address bar
- 📝 **Text editor** — edit files directly in the desktop
- ⚙️ **Settings app** — change wallpaper, theme, username
- 🎨 **Authentic Debian styling** — Adwaita theme, Cantarell font, Debian red accents
- 🌗 **Dark & light mode** — switchable from settings
- 👤 **User sessions** — login screen, per-user filesystem and preferences

---

## Demo

> 🚧 Live demo coming soon.

---

## Tech Stack

| Layer         | Technologies                                |
| ------------- | ------------------------------------------- |
| **Frontend**  | HTML5, CSS3, Vanilla JavaScript             |
| **Backend**   | Node.js, Express, Socket.io                 |
| **Database**  | SQLite (per-user filesystem & settings)     |
| **Real-time** | Socket.io (terminal ↔ server communication) |

---

## Getting Started

### Prerequisites

- Node.js >= 18.0.0
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/webdebian.git
cd webdebian

# Install dependencies
npm install

# Start the server
npm start
```

Then open your browser and go to:

```
http://localhost:3000
```

### Development mode (with auto-reload)

```bash
npm run dev
```

---

## Project Structure

```
webdebian/
│
├── frontend/
│   ├── index.html          # Boot screen / login page
│   ├── desktop.html        # Main desktop
│   ├── css/                # Styles (desktop, windows, terminal, apps)
│   ├── js/
│   │   ├── windowManager.js
│   │   ├── terminal.js
│   │   ├── filesystem.js
│   │   ├── appLauncher.js
│   │   └── apps/           # Individual app modules
│   └── assets/             # Icons, wallpapers, sounds
│
├── backend/
│   ├── server.js           # Express + Socket.io entry point
│   ├── routes/             # REST API routes (files, apps, session)
│   ├── terminal/           # Command parser + individual commands
│   └── db/                 # SQLite schema and migrations
│
└── package.json
```

---

## Roadmap

- [x] Project planning & architecture
- [ ] Desktop shell (taskbar, window manager)
- [ ] Terminal emulator (frontend)
- [ ] Backend + Socket.io terminal bridge
- [ ] Virtual filesystem
- [ ] File manager app
- [ ] Text editor app
- [ ] Iframe browser app
- [ ] Login screen & user sessions
- [ ] Settings app
- [ ] Boot animation
- [ ] Extra apps (calculator, image viewer, system monitor)
- [ ] CORS proxy for iframe browser
- [ ] Mobile / touch support

---

## License

none (for now)

---

## Author

Built by [Quinten Vanhalst](https://github.com/Hollow-devQV) & [Yarne Lemmens](https://github.com/TLB1)
