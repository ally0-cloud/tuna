# TUNA — Design Studio Website

**Design that stands out.**

Official responsive website for **TUNA**, a Rwanda-based design studio providing social media posts, flyers and posters, digital menus, and logo concepts for growing businesses.

Built with **HTML5**, **CSS3**, and **Vanilla JavaScript** — no frameworks, build tools, backend servers, or databases required. Frontend only: "Order Now" buttons open WhatsApp with a pre-filled message, and the contact form opens the visitor's email app.

---

## Project Structure

```text
tuna/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── assets/
│   ├── images/
│   │   ├── logo.png            (full logo)
│   │   ├── logo-header.jpg     (full logo, trimmed)
│   │   ├── logo-mark.png       (transparent T-mark, header/footer)
│   │   ├── favicon.png         (browser tab icon)
│   │   ├── apple-touch-icon.png
│   │   └── portfolio/          (empty for now — all slots Coming Soon)
│   └── icons/
│
└── README.md
```

---

## Running the Website Locally

### Option 1: Open Directly
Double-click `index.html` to open it in your default web browser.

### Option 2: Local Development Server (Recommended)

```bash
# Using Python 3
python -m http.server 8080

# Or using Node.js
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## Services & Pricing

| Service | Starting rate |
|---|---|
| Social Media Post | 3,000 RWF |
| Flyer | 4,000 RWF |
| Digital Menu | 8,000 RWF |
| Logo Concept | 5,000 RWF |

Prices are introductory starting rates. Final pricing depends on project requirements, complexity, and agreed deliverables.

## Portfolio

All 7 portfolio slots currently display the **"Portfolio Image Coming Soon"** placeholder. To add real work later:

1. Save your image inside `assets/images/portfolio/` (e.g. `restaurant-poster-1.jpg`).
2. Open `index.html`, locate the corresponding `.portfolio-media` container in `#portfolio`, and wrap the `<img>` in a `.portfolio-preview-btn` button with `data-lightbox-*` attributes (copy an existing pattern from the RNZ Digital site). CSS (`:has(img)`) automatically hides the placeholder.
3. For several pictures in one slot, add multiple `.portfolio-slide` buttons inside a `.portfolio-track` with matching `.gallery-dot` buttons (see RNZ Digital implementation).

---

## Configuring Contact Details & WhatsApp

All contact configuration lives in one object at the top of `js/script.js`:

```js
const TUNA_CONFIG = {
  businessName: 'TUNA',
  businessEmail: 'anidarachidally4@gmail.com',
  whatsappNumber: '250792700180', // Digits only with country code
  whatsappDisplay: '+250 792 700 180',
};
```

- **Updating WhatsApp:** Change `whatsappNumber` and `whatsappDisplay`. All "Order Now" pricing buttons and WhatsApp links update automatically.
- **Disabling WhatsApp:** Set `whatsappNumber: ''`. All WhatsApp action buttons and blocks are hidden automatically so no broken links appear.
- **Updating Email:** Update `businessEmail` in `js/script.js` and the `mailto:` links in `index.html`.
