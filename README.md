# 🍲 The Recipe Box — Recipe Finder

A beautifully designed, feature-rich recipe finder web app built with vanilla HTML, CSS, and JavaScript. No frameworks, no dependencies — just open the file and start cooking.

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23F7DF1E.svg?style=for-the-badge&logo=javascript&logoColor=black)

---

## ✨ Features

### Recipe Discovery
- **Search by ingredient** — type any ingredient and instantly find matching recipes
- **Quick-pick chips** — one-click shortcuts for popular ingredients like Chicken, Paneer, Salmon, and more
- **Browse by cuisine** — scrollable cuisine strip (Italian, Indian, Thai, etc.) powered live from TheMealDB
- **Surprise me** — 🎲 pulls a completely random recipe with one click

### Recipe Details
- **Full recipe modal** — view ingredients, measurements, and step-by-step instructions in a clean overlay
- **Cook mode** 👨‍🍳 — step-by-step guided cooking view with a progress indicator and Next / Back navigation
- **Checkable ingredients** — tap any ingredient to strike it through as you gather or use it
- **Cuisine & category tags** — displayed on every recipe card and in the modal

### Saving & Sharing
- **Favorites** ⭐ — save any recipe to your personal favorites list with one tap
- **Recently viewed** 🕒 — automatically tracks the last 6 recipes you opened
- **Download PDF** 📄 — export a recipe as a formatted, multi-page PDF
- **Print recipe** 🖨 — clean print stylesheet strips away the UI and prints just the recipe
- **Share** 🔗 — copies recipe info to the clipboard for easy sharing

### Appearance
- **Dark mode toggle** persisted across sessions via `localStorage`
- Corkboard aesthetic — index-card style recipe cards with pinned angles and hover effects
- Skeleton loading cards — smooth shimmer placeholders while recipes load
- Toast notifications — non-intrusive feedback for every action

### Persistence
- Favorites and dark-mode preference are saved to `localStorage` — your data survives page refreshes
- Recently viewed history is also persisted across sessions

---

## 📂 File Structure

```
└── index.html    # Complete app — markup, styles, and logic in one file
```

No build step, no bundler, no dependencies beyond a CDN-hosted jsPDF library for PDF export.

---

## 🚀 Getting Started

No installation or build step required.

1. Clone or download the repository:
   ```bash
   git clone https://github.com/your-username/recipe-box.git
   ```

2. Open `index.html` in any modern browser:
   ```bash
   open index.html
   # or just double-click the file
   ```

That's it — the app runs entirely in the browser and fetches recipes live from the free [TheMealDB API](https://www.themealdb.com/api.php).

> **Note:** An active internet connection is required to fetch recipes and load images from TheMealDB.

---

## 🛠 How It Works

| Area | Detail |
| :--- | :--- |
| **Data source** | [TheMealDB free API](https://www.themealdb.com/api.php) — search by ingredient, browse by cuisine, random recipe, and full recipe lookup endpoints |
| **Favorites & recents** | Stored as JSON arrays in `localStorage`; persist across sessions |
| **Dark mode** | CSS custom properties (`--board-text`, `--paper`, `--ink`, etc.) toggled via a `body.dark` class; preference saved to `localStorage` |
| **Cook mode** | Parses the raw instruction string into individual steps; tracks current step index with dot-progress indicators |
| **PDF export** | Uses [jsPDF](https://github.com/parallax/jsPDF) (CDN) to generate a formatted, paginated PDF of the current recipe |
| **Skeleton loaders** | Shimmer-animated placeholder cards shown while API requests are in flight |
| **Error handling** | All fetch calls use `AbortController` with a 10-second timeout; errors surface as in-page messages and `console.error` logs |

---

## 🌐 Browser Compatibility

| Browser | Supported |
| :--- | :--- |
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Edge 90+ | ✅ |
| Safari 14+ | ✅ |

---

## 🔌 API Reference

All recipe data is sourced from the free tier of [TheMealDB](https://www.themealdb.com/api.php).

| Endpoint | Used for |
| :--- | :--- |
| `/filter.php?i={ingredient}` | Search recipes by ingredient |
| `/filter.php?a={area}` | Browse recipes by cuisine/area |
| `/lookup.php?i={id}` | Fetch full recipe details |
| `/random.php` | Fetch a single random recipe |
| `/list.php?a=list` | List all available cuisines |

---

## 🤝 Contributing

Contributions and suggestions are welcome! Some ideas for future improvements:

- User-added custom recipes (stored locally)
- Calorie / nutrition info via a secondary API
- Recipe rating system
- Meal planner — drag recipes onto a weekly calendar
- Offline support via a Service Worker
- Filter by dietary preference (vegetarian, vegan, gluten-free)

Feel free to open an issue or submit a pull request.

---

## 📄 License

This project is open source and free to use.

---

<p align="center">Built with ❤️ by Agnirva</p>
