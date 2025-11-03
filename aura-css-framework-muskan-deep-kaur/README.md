# AURA CSS Framework

A lightweight, professional CSS framework built with Sass partials and designed for clean, corporate-style interfaces.

**Project lead:** Muskan Deep Kaur (team leader)
**Team:** Solo project (can add collaborators later)

## What you get
- `scss/` — Sass partials to customize and extend the framework
- `dist/aura.css` — compiled CSS build ready to use
- `demo/index.html` — simple demo page showcasing basic components

## Installation
1. Clone the repository (leader should create a **public** GitHub repo named `aura-css` or similar):

```bash
git clone https://github.com/<leader-username>/aura-css.git
cd aura-css
```

2. To compile SCSS locally (optional), install Dart Sass:

```bash
npm install -D sass
```

Then compile:

```bash
npx sass scss/main.scss dist/aura.css --style=expanded
```

3. Use `dist/aura.css` in your projects:

```html
<link rel="stylesheet" href="dist/aura.css">
```

## Customization
- Edit `scss/_variables.scss` to change primary color, fonts, border radius, etc.
- Recompile `main.scss` to produce an updated `dist/aura.css`.

## Usage
Open `demo/index.html` to preview basic components.

## GitHub Setup (team leader)
1. Create a **public** GitHub repo (e.g., `aura-css`).
2. Push the project files and invite team members as collaborators via Settings → Collaborators.

Recommended Git commands:
```bash
git init
git add .
git commit -m "Initial commit - AURA CSS"
git branch -M main
git remote add origin https://github.com/<leader-username>/aura-css.git
git push -u origin main
```

## License
MIT
