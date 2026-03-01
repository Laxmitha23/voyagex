# VoyageX 🚀 — Multi-Mode Travel Booking App

A beautiful, fully-functional online ticket booking application supporting **Bus**, **Train**, **Metro**, and **Flight** travel — all in one place.

![VoyageX Preview](https://img.shields.io/badge/VoyageX-Multi--Mode%20Travel%20Booking-6c63ff?style=for-the-badge)

## ✨ Features

| Feature | Details |
|---|---|
| 🚌 **Bus Booking** | Browse bus routes, choose AC/Non-AC/Sleeper classes, select seats |
| 🚂 **Train Booking** | Rajdhani, Shatabdi, Vande Bharat & more with class options |
| 🚇 **Metro Booking** | Real-time metro availability across Delhi, Mumbai, Hyderabad, Bangalore |
| ✈️ **Flight Booking** | Economy/Business/Premium Economy across IndiGo, Air India, Vistara & more |
| 💺 **Seat Selection** | Interactive seat map with available/taken/selected states |
| 📋 **Passenger Form** | Full passenger details collection |
| 💳 **Payment Flow** | Card payment with auto-formatting and price breakdown |
| 📦 **Bookings Database** | All bookings stored in localStorage with PNR generation |
| 📊 **Dashboard Stats** | Total trips, spending, upcoming journeys |
| 🎨 **Beautiful UI** | Dark glassmorphism design with animated components |

## 🚀 Live Demo

Deploy instantly on **GitHub Pages**:

1. Fork this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your app is live at `https://yourusername.github.io/voyagex/`

## 📁 Project Structure

```
voyagex/
├── index.html       # Main application (single-file SPA)
├── README.md        # Documentation
└── .github/
    └── workflows/
        └── deploy.yml  # Auto-deploy to GitHub Pages
```

## 🛠️ Tech Stack

- **Pure HTML/CSS/JS** — zero dependencies, no build step
- **localStorage** — client-side database for bookings persistence
- **Google Fonts** — Syne + DM Sans typography
- **CSS Variables** — full design token system
- **CSS Animations** — smooth transitions throughout

## 🏃 Running Locally

```bash
git clone https://github.com/yourusername/voyagex.git
cd voyagex
# Open index.html in browser — no server needed!
open index.html
```

Or use a local server:
```bash
npx serve .
# Visit http://localhost:3000
```

## 📖 How to Use

1. **Select travel mode** — Bus, Train, Metro, or Flight tab
2. **Enter route** — From/To city and travel date
3. **Search** — Click search to see available options
4. **Select ticket** — Browse results and click "Book Now"
5. **Fill details** — Passenger info, seat selection, payment
6. **Confirm** — Get PNR and booking confirmation
7. **View trips** — Navigate to "My Trips" to see all bookings

## 🎨 Design Highlights

- **Dark space aesthetic** with grid background and radial glows
- **Color-coded transport modes**: Bus (amber), Train (blue), Metro (purple), Flight (pink)
- **Animated ticket cards** with left border accent per mode
- **Interactive seat grid** with real-time state management
- **Toast notifications** on successful booking
- **Responsive** across desktop and mobile

## 🔧 Customization

### Adding Routes
Edit the route objects in the `<script>` section:
```javascript
BUS_ROUTES['city1-city2'] = [
  { id:'B999', carrier:'My Bus', dep:'08:00', arr:'12:00', dur:'4h', price:300, seats:20, class:'AC', amenities:['WiFi'] }
];
```

### Changing Colors
Edit CSS variables in `:root`:
```css
:root {
  --accent: #6c63ff;   /* Primary color */
  --bus: #f59e0b;      /* Bus mode color */
  --flight: #ec4899;   /* Flight mode color */
  /* ... */
}
```

## 📄 License

MIT License — free to use and modify.

---

Built with ❤️ · VoyageX 2025
