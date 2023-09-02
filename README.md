# Personal Portfolio Website

A responsive personal portfolio template built with HTML, Sass, and vanilla JavaScript. Originally designed by [Bucky Maler](https://github.com/buckymaler) — customized for personal use.

## Live Demo

Open `portfolio/index.html` in a browser, or deploy to GitHub Pages / Netlify / Vercel.

## Technologies

- **HTML5** – Semantic markup
- **Sass (SCSS)** – Modular styling with variables, mixins, partials
- **JavaScript (ES6+)** – Vanilla JS for interactions (no framework)
- **jQuery** – DOM manipulation (via CDN fallback)
- **Google Fonts** – Typography

## Features

- **Responsive design** – Mobile-first, works on all screen sizes
- **Sections**: Hero/Intro, About, Portfolio/Work, Blog, Contact
- **Smooth scrolling** – Anchor navigation
- **Project showcase** – Image thumbnails with hover effects
- **Contact form** – Formspree-ready (configure endpoint)
- **Preloader animation** – Loading screen on page load
- **Burger menu** – Mobile navigation toggle
- **Back-to-top** – Footer arrow with smooth scroll

## Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── assets/
│   ├── css/
│   │   └── main.css    # Compiled CSS (from Sass)
│   ├── js/
│   │   └── functions-min.js  # Minified JS
│   ├── img/            # Images (about, work, blog, contact)
│   └── sass/           # Sass source files (not in repo — compile locally)
├── License.txt         # Template license (Bucky Maler)
└── README.md           # This file
```

## Customization

1. **Content**: Edit `index.html` — update name, bio, projects, blog posts, contact info
2. **Images**: Replace files in `assets/img/` with your own
3. **Styling**: Modify Sass variables in `assets/sass/` (if you have source) or override in `main.css`
4. **Colors**: Primary colors defined in Sass — search for `$primary`, `$secondary`
5. **Form**: Update Formspree endpoint in contact form `action` attribute

## Build (Sass → CSS)

If you have Sass source files:

```bash
# Install Sass
npm install -g sass

# Compile
sass assets/sass/main.scss assets/css/main.css

# Watch for changes
sass --watch assets/sass:assets/css
```

## Deploy

### GitHub Pages

1. Push to a repo named `username.github.io` OR enable Pages in repo settings
2. Set source to `/portfolio` folder (or root if you move `index.html` up)

### Netlify / Vercel

Drag `portfolio/` folder to deploy — zero config.

## Keyboard Shortcuts

This is a static website — no custom keyboard shortcuts.  
Standard browser shortcuts apply.

## Attribution

**Template by:** [Bucky Maler](https://github.com/buckymaler)  
**License:** See `License.txt` (typically MIT for personal use)

> **Note:** This repo contains the compiled template only. Sass source files are not included — customize via CSS or obtain the original source from the author.

## Contributor Assessment

**Would a new contributor understand this project today?**

**Partially.** The project is a static template — there's no "codebase" to contribute to in the traditional sense.

**What works:**
- Clear file structure
- Standard HTML/CSS/JS — easy to modify
- Well-organized sections in `index.html`

**Gaps:**
- No Sass source files included (only compiled CSS)
- No build process documented (added above)
- No deployment guide (added above)
- Contact form needs Formspree endpoint configuration
- License attribution could be more prominent

**Recommended for a new contributor:**
1. Decide if you want to maintain Sass source or work with compiled CSS
2. Add a `package.json` with build scripts if using Sass
3. Document the Formspree setup for contact form
4. Consider adding a `CONTRIBUTING.md` if accepting design/content PRs

## Status

**Static template — ready to customize and deploy.**  
No backend, no build pipeline required (unless modifying Sass).

**Author:** [Ikraama Sayed](https://github.com/ikraamasayed) (customization)  
**Original Template:** Bucky Maler