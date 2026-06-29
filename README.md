# Yash Jain — Developer Portfolio

A premium, production-ready developer portfolio with glassmorphism design, smooth animations, Dark/Light mode, and full responsive layout.

**Live demo:** https://yashjaineportfolio.netlify.app/

---

## Folder Structure

```
portfolio/
├── index.html          ← Main portfolio (all sections)
├── resume.html         ← Printable resume page
├── css/
│   └── style.css       ← All styles (tokens, layout, components, responsive)
├── js/
│   └── main.js         ← Particles, typed animation, counters, filters, AOS
└── assets/
    ├── resume/
    │   └── Yash_Jain_Resume.pdf   ← Place your PDF here
    └── images/                    ← Profile photo, project screenshots
```

---

## Features

- **Dark / Light mode** with localStorage persistence
- **Custom animated cursor** with magnetic hover effect
- **Particles background** (canvas, no library dependency)
- **Typed.js-style** typewriter animation (vanilla JS)
- **AOS scroll animations** on every section
- **Animated counter** for hero stats
- **Project filtering** by category
- **Skill progress bars** triggered by IntersectionObserver
- **Power BI dashboard mockup** section
- **Scroll progress bar**
- **Back to Top button**
- **Printable / downloadable resume page**
- **Fully responsive** (mobile, tablet, desktop)
- **Accessible** — keyboard focus, ARIA labels, reduced-motion support

---

## Quick Start

```bash
# Clone or download and open index.html in a browser
open index.html

# Or use a local dev server (recommended)
npx serve .
# or
python -m http.server 8000
```

No build step required — pure HTML, CSS, vanilla JS.

---

## Customisation

### 1. Replace placeholder content

In `index.html`, search for `github.com/yash-jain` and replace with your actual GitHub URL. Add your LinkedIn URL, phone, etc.

### 2. Add your photo

Place your photo at `assets/images/profile.jpg`, then replace the `.about-photo-placeholder` div in `index.html` with:

```html
<img src="assets/images/profile.jpg" alt="Yash Jain" class="about-photo-img" />
```

And add to `css/style.css`:
```css
.about-photo-img { width:100%; height:100%; object-fit:cover; border-radius:var(--radius-lg); }
```

### 3. Add your resume PDF

Place `Yash_Jain_Resume.pdf` inside `assets/resume/`. The download button in the navbar and footer will work automatically.

### 4. Change colours

Edit the CSS token block at the top of `css/style.css`:
```css
:root {
  --accent:  #6c63ff;   /* Purple — primary accent */
  --accent2: #00d4ff;   /* Cyan — secondary accent  */
}
```

---

## Deployment

### GitHub Pages

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Then go to **Settings → Pages → Source: main branch / root** and save. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

---

### Netlify

**Drag & Drop (fastest):**
1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag the entire `portfolio/` folder onto the deploy zone
3. Done — live in seconds

**CLI:**
```bash
npm install -g netlify-cli
netlify deploy --prod --dir .
```

**From GitHub:**
1. Push your repo to GitHub
2. Connect repo in Netlify dashboard
3. Build command: *(leave empty)*  
4. Publish directory: `.`

---

### Vercel

```bash
npm install -g vercel
cd portfolio
vercel --prod
```

Or import your GitHub repo at [vercel.com/new](https://vercel.com/new) — framework preset: **Other**, root directory: `portfolio/`.

---

## Performance Tips

- Use [Squoosh](https://squoosh.app/) to compress images to WebP before adding them
- Add `loading="lazy"` to all `<img>` tags
- Use [PageSpeed Insights](https://pagespeed.web.dev/) to audit after deployment

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 (semantic) |
| Styles | CSS3 (custom properties, grid, flexbox, animations) |
| Scripts | Vanilla JavaScript (ES6+) |
| Animations | AOS 2.3.4 |
| Icons | Font Awesome 6.5 |
| Fonts | Google Fonts (Space Grotesk, Inter, JetBrains Mono) |
| Hosting | Netlify / GitHub Pages / Vercel |

---

## License

MIT — free to use and adapt for your own portfolio.

---

*Built by Yash Jain · 2026*
