# 🛒 Trolley

A smart, playful grocery shopping list app that lives in a single HTML file. No install, no account, no server — just open it in your phone browser and go.

![Trolley App](https://img.shields.io/badge/version-1.0-green) ![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![Works offline](https://img.shields.io/badge/offline-yes-blue)

---

## Features

- **Weekly shopping list** with tap-to-check items
- **Swipe left to delay** any item to next week
- **Smart suggestions** based on your buying history and frequency
- **Frequency editing** — tap any item's frequency pill to change it
- **AI Smart Timing** — Claude learns from your actual patterns and delays to suggest better frequencies
- **4-week kanban forecast** — see what's coming up, drag items between weeks
- **Seasonal suggestions** — April brings asparagus, Jersey royals, strawberries and more
- **Saves locally** — your data persists in your browser's localStorage, private to your device

---

## How to use it

### Option 1 — Open directly on your phone

1. Download `index.html`
2. Send it to your phone (WhatsApp, AirDrop, email)
3. Open it in Safari or Chrome
4. Done — tap "+ Add item" to start

### Option 2 — Host on GitHub Pages (so you can share a URL)

See the [setup instructions](#github-pages-setup) below.

### Option 3 — Add to your home screen (feels like a real app)

**iPhone (Safari):**
1. Open the URL or file in Safari
2. Tap the Share button
3. Tap "Add to Home Screen"
4. Name it "Trolley" and tap Add

**Android (Chrome):**
1. Open in Chrome
2. Tap the three-dot menu
3. Tap "Add to Home screen"

---

## GitHub Pages setup

This is the recommended way to share Trolley with others. Each person gets their own private copy of the data stored on their own device.

### Step-by-step (takes about 5 minutes)

**1. Create a GitHub account**
Go to [github.com](https://github.com) and sign up if you don't have one.

**2. Create a new repository**
- Click the **+** button in the top right
- Choose "New repository"
- Name it `trolley` (or anything you like)
- Set it to **Public**
- Click "Create repository"

**3. Upload the file**
- On your new repo page, click "uploading an existing file"
- Drag and drop `index.html` into the upload area
- Scroll down and click "Commit changes"

**4. Enable GitHub Pages**
- Go to your repo's **Settings** tab
- Click **Pages** in the left sidebar
- Under "Source", select **Deploy from a branch**
- Choose branch: `main`, folder: `/ (root)`
- Click **Save**

**5. Get your URL**
- Wait about 1 minute
- Refresh the Settings > Pages page
- Your app is live at: `https://YOUR-USERNAME.github.io/trolley`

Share that URL with anyone — they'll get their own fresh copy of the app with their own private data.

---

## How the smart features work

### Frequency system

Every item has a frequency (how often you buy it). The app uses these defaults:

| Category | Examples | Default frequency |
|---|---|---|
| Fresh produce | tomatoes, spinach, avocado | Every week |
| Dairy | milk, eggs, yakult | Every week |
| Meat | chicken | Every week |
| Meat | burgers, steak | Every 2 weeks |
| Bakery | bread | Every week |
| Pantry | pasta, rice | Every 2-3 weeks |
| Household | toilet paper, washing up liquid | Every 3-4 weeks |

You can tap any frequency pill on an item to change it manually.

### AI Smart Timing

After a few weeks of use, tap the **Smart Timing** button in the header. Claude analyses:
- How often you actually buy each item (average gap between purchases)
- How many times you've delayed an item (swipe-left signals)
- Whether your set frequency matches your real behaviour

It then suggests adjustments, which you can apply one by one or all at once.

### Swipe to delay

Swipe any unchecked item to the left to move it to next week. The app logs this as a "skip signal" which the AI uses to learn your real patterns over time.

### 4-week kanban

Tap the ⚙️ gear icon to see a 4-column forecast of the next 4 weeks. Items are predicted based on their frequency and last purchase date. You can drag any item between columns to reschedule it manually.

---

## Data and privacy

- All data is stored in your browser's `localStorage`
- Nothing is sent to any server
- Each device/browser has its own independent data
- Clearing your browser data will reset the app
- There is no account, login, or sync between devices

---

## Customising the defaults

If you want to change the default shopping list or frequencies, open `index.html` in a text editor and find the `seedDemo()` function. Edit the `items` array for the default list and the `userFreqs` object for default frequencies.

To force the app to reload fresh data for all users after an edit, find this line and increase the number by 1:

```javascript
const DATA_VERSION = 5;  // bump this to force a reseed
```

---

## Tech stack

Single HTML file. No frameworks, no build step, no dependencies.

- Vanilla JavaScript
- CSS custom properties
- localStorage for persistence
- Anthropic Claude API for the Smart Timing feature (requires internet)
- Google Fonts (Nunito) for typography

---

## Credits

Built with [Claude](https://claude.ai) by Anthropic.
