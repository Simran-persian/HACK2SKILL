# HACK2SKILL# ⚡ StadiumIQ — Smart Venue Assistant

> A Gemini-powered AI assistant that transforms the physical experience of attending large-scale sporting events.

---

## 🎯 Chosen Vertical

**Physical Event Experience at Large-Scale Sporting Venues**

StadiumIQ addresses the three biggest pain points at sports stadiums:
- Crowd congestion and poor movement flow
- Long and unpredictable food & beverage wait times  
- Lack of real-time coordination between attendees and venue staff

---

## 🛠️ How the Solution Works

Attendees open a **mobile web app** and simply ask questions in natural language:

> *"Which food stall has the shortest queue right now?"*  
> *"Which gate should I use to exit?"*  
> *"Where is the nearest restroom to Section D?"*

**Gemini AI** receives the question along with a rich context window of **live venue data** — crowd density, queue times, parking status, match schedule — and returns a concise, actionable answer tailored to the current situation.

---

## 🏗️ Architecture

```
Attendee (Mobile Browser)
        │
        ▼
  StadiumIQ Web App (index.html + app.js)
        │
        ▼
  Gemini AI (gemini.js)  ◄──── Live context injected at every message
        │
   ┌────┴────────────────────────────┐
   │                                 │
Firebase RT DB            Google Sheets API
(crowd density,            (F&B stall queues,
 parking, alerts)           staff-entered data)
   │
Google Calendar API       Google Maps Indoor
(match schedule,           (turn-by-turn navigation
 kickoff timing)            within the venue)
   │
Google Pub/Sub
(push alerts to attendees:
 gate closures, surges)
```

---

## 🔌 Google Services Used

| Service | Purpose | File |
|---|---|---|
| **Vertex AI / Gemini** | Natural language understanding, context-aware responses | `gemini.js` |
| **Firebase Realtime Database** | Live crowd density per zone, parking availability, alerts | `firebase.js` |
| **Google Sheets API** | F&B stall queue times entered by staff in real-time | `sheets.js` |
| **Google Calendar API** | Match schedule, kickoff timing, halftime windows | `calendar.js` |
| **Google Maps (Indoor)** | Turn-by-turn walking directions within the venue | `maps.js` |

---

## 📂 Project Structure

```
stadiumiq/
├── index.html       # Mobile-first single-page app
├── app.js           # Main orchestrator — UI, subscriptions, state
├── gemini.js        # Gemini AI integration + context builder
├── firebase.js      # Firebase RT DB — crowd, parking, alerts
├── sheets.js        # Google Sheets — F&B queue data
├── calendar.js      # Google Calendar — match schedule
├── maps.js          # Google Maps — indoor navigation
├── config.js        # All API keys and venue configuration
├── styles.css       # Mobile-first CSS design system
├── package.json     # Project metadata and test scripts
└── tests/
    ├── gemini.test.js
    ├── firebase.test.js
    └── maps.test.js
```

---

## 🚀 How to Run

### Demo Mode (no API keys needed)

```bash
# Serve locally
npx serve . --single

# Open in browser
http://localhost:3000
```

The app runs in `DEMO_MODE = true` by default — all Google services are simulated with realistic data. The Gemini chat works with intelligent mock responses.

### Production Mode

1. Get API keys:
   - [Gemini API key](https://aistudio.google.com/) (Google AI Studio)
   - [Firebase project](https://console.firebase.google.com/) + Realtime Database
   - [Google Maps API key](https://console.cloud.google.com/) (Maps JavaScript API)
   - Google Sheets API key + a Spreadsheet ID with F&B data

2. Update `config.js`:
```js
GEMINI_API_KEY:      "your-gemini-key",
GOOGLE_MAPS_API_KEY: "your-maps-key",
FIREBASE_CONFIG:     { /* your firebase config */ },
SHEETS_API_KEY:      "your-sheets-key",
SHEETS_SPREADSHEET_ID: "your-sheet-id",
DEMO_MODE: false,
```

3. Set up Firebase Realtime Database with this schema:
```json
{
  "venue": {
    "crowd": {
      "north-stand": { "pct": 75, "status": "busy" },
      "south-stand": { "pct": 40, "status": "clear" }
    },
    "parking": { "available": 340, "total": 2000 },
    "alerts": {
      "a1": { "text": "Gate 2 closed", "active": true }
    }
  }
}
```

4. Set up Google Sheet with columns: `stall_name | location | queue_mins | status`

---

## 🧪 Testing

```bash
npm install
npm test
```

Tests cover:
- Gemini demo mode responses (food, exits, restrooms, parking)
- Firebase crowd/parking/alert subscriptions
- Maps indoor navigation and crowd rerouting logic

---

## 💡 Key Design Decisions

**Context injection over fine-tuning**: Instead of training a custom model, we inject live venue data into every Gemini prompt. This means the AI always has up-to-date information without any model retraining.

**Demo mode first**: The app is fully functional without any API keys, making it easy to evaluate and demo.

**Mobile-first**: Built for a phone screen — large touch targets, minimal typing, quick-access chip buttons for common questions.

**Proactive rerouting**: When a zone exceeds 80% density, the system proactively suggests alternatives even before the attendee asks.

---

## ⚠️ Assumptions

- Venue staff update F&B queue times in a Google Sheet every 2–5 minutes
- Crowd density sensors feed into Firebase Realtime Database (IoT/BLE gate counters)
- The match schedule is maintained in a Google Calendar by venue operators
- Attendees have mobile data access inside the venue
- The solution is deployed as a static web app (no server required)

---

## 🔒 Security Notes

- API keys must never be committed to the repository — use environment variables or Google Secret Manager in production
- Firebase security rules should restrict write access to venue staff only
- Gemini safety filters are configured to block harmful content
- All user input is HTML-escaped before rendering to prevent XSS

---

*Built for Google Antigravity Challenge · Smart Venue vertical*
