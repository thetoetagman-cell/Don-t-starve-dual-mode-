# 🕯️ Don't Starve — Field Compendium

**A dual-game survival reference app for Don't Starve Together and Don't Starve: Shipwrecked**

Built by **SoloYo101**, project leader of the **thetoetagman** series of game assistant app projects. Designed to be used alongside active gameplay — fast tab navigation, no internet required after installation, fits entirely on one screen without page-level scrolling.

---

## 👤 About the Project

This app is part of the **thetoetagman** series — a collection of iOS home screen game assistant apps built by SoloYo101. Each app in the series is a self-contained HTML reference tool designed to sit on your iPhone home screen and give you fast, offline access to everything you need while playing.

---

## 📱 What's Inside

This is a single self-contained `index.html` file — no server, no framework, no dependencies. Everything is embedded: all data, all images, all logic.

### ⚔️ Don't Starve Together Side
- **18 playable characters** with portraits, stat bars, tier ratings, full perk lists, tips and warnings
- **Seasons & Giants** — Autumn, Winter, Spring, Summer with boss guides and drop priorities
- **Cooking** — Crock Pot recipes with stat values, Birdcage trick, spoilage tips
- **Crafting Tiers** — Science Machine → Alchemy Engine → Prestihatitator → Shadow Manipulator
- **Creatures & Mobs** — Hostile and neutral mobs with HP, damage, drops and behaviour
- **Survival Mechanics** — Health, Hunger, Sanity, Charlie (darkness), temperature
- **Biomes** — All surface biomes with resources and dangers
- **Strategy Guides** — First week roadmap, combat basics, base building, mid-late game
- **Caves & Ruins** — Underground biomes, cave creatures, Nightmare Cycle, Ruins progression
- **Boss Fight Guides** — Per-character strategies for Deerclops, Bearger, Moose/Goose, Dragonfly and Ancient Fuelweaver, filterable by skill level (Beginner / Intermediate / Expert)
- **Item Database** — Weapons, armour, tools and food with recipes and stats, filterable by category
- **Ask Wilson** — Local keyword advisor answering DST survival questions in Wilson's voice. No internet or API required.

### ⚓ Don't Starve: Shipwrecked Side
- **4 Shipwrecked exclusive characters** — Walani, Woodlegs, Wilbur and Warly with custom artwork
- **SW Seasons** — Mild, Hurricane, Dry and Monsoon with boss encounters
- **Seafood Cooking** — SW-exclusive recipes including Seafood Gumbo, Lobster Bisque and Ceviche
- **Nautical & Volcanic Crafting** — Boats, sails, Obsidian weapons and Snakeskin gear
- **SW Creatures** — Crocodogs, Poison Snakes, Ballphins, Doydoys, Tiger Shark and more
- **SW Survival Hazards** — Wetness, Poison, Volcanic eruptions, ocean dangers
- **SW Biomes** — Beach, Jungle, Mangrove, Coral Reef, Open Ocean, Volcano Interior
- **SW Strategy** — First days at sea, island navigation, boss order, Volcano guide
- **Boss Fight Guides** — Tiger Shark, Sealnado, Quacken and Dragoon with per-character strategies by skill level
- **Item Database** — SW weapons, armour, tools and food with recipes
- **Ask Walani** — Local keyword advisor for all Shipwrecked content. No internet or API required.

### Shared Features
- **Dual-game toggle** at the top — one tap switches between DST and Shipwrecked
- **Two-row tab navigation** — all 11 sections always visible, no sideways scrolling
- **Search** — searches characters, recipes, creatures and biomes across the active game
- **Skill filter on boss guides** — tap Beginner, Intermediate or Expert to show only relevant strategies
- **Item category filter** — Weapons / Armour / Tools / Food
- **Advisor drawer** — slides up from the bottom, fully offline keyword engine
- **No internet required** — works completely offline after the page loads once
- **No API calls** — Wilson and Walani advisors run entirely on local data

---

## 🎮 The Games

This app covers two separate iOS titles:

| App | Description |
|-----|-------------|
| **Don't Starve: Pocket Edition** | Base game + Reign of Giants DLC. 18 playable characters. |
| **Don't Starve: Shipwrecked** | Standalone DLC. Ocean survival on island chains. 4 exclusive characters. |

Both are available separately on the App Store. This compendium covers both.

> **Note:** Don't Starve: Hamlet is PC/console only and is not covered here.

---

## 📲 How to Install to iPhone Home Screen

This app is designed to be saved as a **home screen web app** on iOS, giving it a native app-like experience — full screen, no browser chrome, instant launch.

### Step 1 — Open in Safari
The file must be opened in **Safari** specifically. Home screen installation does not work from Chrome or other iOS browsers.

- Navigate to the GitHub Pages URL in Safari, **or**
- Tap the downloaded `index.html` file and choose **Open in Safari**

### Step 2 — Tap the Share button
At the bottom of Safari, tap the **Share icon** (the box with an arrow pointing up).

### Step 3 — Add to Home Screen
Scroll through the share sheet and tap **"Add to Home Screen"**.

### Step 4 — Name it and confirm
Give the app a name (e.g. *Don't Starve Guide*) and tap **Add** in the top right corner.

### Step 5 — Launch from Home Screen
The icon appears on your home screen. Tap it to open in full-screen mode with no browser interface — just the app.

> **Tip:** When launched from the home screen the app runs in standalone mode, behaves like a native app, and does not require an internet connection after the first load.

---

## 🗂️ File Structure

```
index.html    ← The entire app. One file, fully self-contained.
README.md     ← This file.
```

All character portraits, game data, UI logic, styles and advisor knowledge bases are embedded directly inside `index.html`. There are no external files, no build steps and no dependencies.

---

## 🛠️ Technical Notes

- Pure HTML, CSS and vanilla JavaScript — no frameworks
- All images embedded as base64 data URIs
- App shell uses CSS Grid with `height: 100dvh` to fill the screen exactly with no page scroll
- Content area scrolls independently within its grid cell
- Both advisor bots use local keyword matching against embedded data arrays — zero network requests
- Compatible with iOS Safari in both browser and standalone (home screen) modes

---

## 🔗 The thetoetagman Series

This is one of several game assistant apps developed by SoloYo101 under the **thetoetagman** project. Each entry in the series follows the same philosophy — a single offline HTML file that lives on your iPhone home screen and gives you instant reference access while you play.

---

*Made by SoloYo101. Don't Starve and Don't Starve: Shipwrecked are developed by Klei Entertainment.*
