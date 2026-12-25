<div align="center">

# Geelume ✦

**Glow in your own rhythm.**

A mobile-first web app to manage your daily skincare routine and track how your skin changes over time.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?logo=pwa&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

[**🔗 Live Demo**](https://skincare-routine-tracker-geelume.vercel.app)

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| 👤 **Account** | Sign up, log in, and get a personal greeting |
| 🌞 **Routines** | Morning and evening checklists with live progress and custom steps |
| 🔥 **Daily Streak** | A day counts when both routines are complete |
| 📔 **Skin Journal** | Daily skin logs, weekly chart, tracked concerns, and photo log |
| 💯 **Skin Health Score** | Calculated from your last 7 skin logs |
| 🧴 **Product Cabinet** | Search, filter, add, and remove products |
| ⚙️ **Profile** | Stats, display name, log out, and data reset |
| 📱 **PWA** | Installable and works offline |

## 🛠️ Tech Stack

- **React 18** and **React Router**
- **Vite**
- **Plain CSS** with variables and responsive layout
- **localStorage** for data persistence (no backend)
- **Web manifest** and **service worker** for PWA support

## 🚀 Getting Started

```bash
git clone https://github.com/gitaacahyaaa/skincare-routine-tracker.git
cd "skincare-routine-tracker/geelume 3"
npm install
npm run dev
```

Then open the local URL shown in your terminal.

## 📁 Project Structure

```
src/
├── components/   # Button, Card, Chip, ProductCard, BottomNav
├── pages/        # Splash, SignUp, Home, Routine, Tracker, Products, Profile
├── hooks/        # useStore (global state + localStorage)
├── lib/          # progress, streak, and skin score helpers
├── data/         # seed data and constants
└── styles/       # global.css
public/           # manifest, service worker, icons
```

## 🗺️ Roadmap

- [ ] Real authentication and cloud database (Supabase or Firebase)
- [ ] Morning and evening reminders
- [ ] Link cabinet products to routine steps
- [ ] Long-term skin progress insights

## 📝 Notes

- All products and brands are fictional and for demo purposes only.
- Login is a simulation stored in your browser, so **do not use a real password**.
- Data stays on one device and does not sync.

## 🎨 Design

Designed in Figma and built into a functional web app by the author.

## 👩‍💻 Author

**Ni Luh Gede Gita Cahya Narayani** · [@gitaacahyaaa](https://github.com/gitaacahyaaa)

## 📄 License

MIT
