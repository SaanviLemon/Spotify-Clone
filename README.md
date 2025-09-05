# Spotify Clone (Static UI)

A responsive **Spotify web player UI** built with **HTML, CSS, and Bootstrap**. This project replicates Spotify’s layout and controls as a front‑end practice project—no real audio streaming is implemented.

## ✨ Features
- **Sidebar navigation** with Home, Search, and Library sections
- **Sticky top navigation** with back/forward controls and action buttons (Explore Premium, Install App)
- **Card-based grids** for sections like *Recently Played*, *Trending now near you*, and *Featured Charts*
- **Bottom music player bar** with album art/info, player controls, progress bar, and a volume slider
- **Responsive layout** using the Bootstrap grid/utilities approach and custom CSS

## 🧰 Tech Stack
- **HTML5** (semantic structure)
- **CSS3** (custom styles)
- **Bootstrap** (grid & responsive utilities via CDN)
- **Font Awesome** (icons via CDN)

## 🚀 Quick Start
```bash
# Clone the repository
git clone https://github.com/<your-username>/spotify-clone.git
cd spotify-clone

# Open in your browser
# (double‑click index.html) or serve locally:
python -m http.server 5500
# visit http://localhost:5500
```

## 🗂️ Project Structure
```
.
├─ index.html
├─ style.css
└─ assets/
   ├─ logo.png
   ├─ library_icon.png
   ├─ backward_icon.png
   ├─ forward_icon.png
   ├─ player_icon1.png
   ├─ player_icon2.png
   ├─ player_icon3.png
   ├─ player_icon4.png
   ├─ player_icon5.png
   ├─ card1img.jpeg
   ├─ card2img.jpeg
   ├─ card3img.jpeg
   ├─ card4img.jpeg
   └─ card5img.jpeg
```

## 🖼️ Screenshots
Add screenshots to `assets/` and reference them here:
```
![Home](assets/screenshot-home.png)
![Player Bar](assets/screenshot-player.png)
```

## 🧩 How It Works (Layout Overview)
- **Sidebar (`.sidebar`)**: Contains the primary nav and library actions.
- **Main Content (`.main-content`)**: Sticky nav at the top, followed by card sections for playlists/charts.
- **Music Player (`.music-player`)**: Fixed to the bottom, split into three regions:
  - **Album**: album art, title, artist, and a heart icon
  - **Player**: transport controls + progress range input
  - **Controls**: microphone, queue, device, and volume (range slider)

## ♿ Accessibility & Performance Notes
- Uses semantic HTML and alt‑text on images where applicable
- Large tappable targets and visible hover/focus states
- Optimized images (recommended) for faster load times

## 🛠️ Roadmap / Next Steps
- Add basic JavaScript to simulate play/pause and progress updates
- Keyboard accessibility for player controls
- Theme toggle (light/dark) and reduced‑motion options
- Active states on cards and playlists

## ⚠️ Known Issues / Small Fixes (good first PRs)
- In `style.css`, remove the extra space in the player height: `height: 72 px;` → `height: 72px;`
- In `.nav`, the background is missing a `#`: `background-color: 121212;` → `background-color: #121212;`
- In `index.html`, the progress range has a typo: `step:"1"` → `step="1"`
- Consider adding `alt` attributes for decorative images (or `alt=""`) and meaningful alt for content images.

## 📄 License
MIT — feel free to use, learn from, and modify.
