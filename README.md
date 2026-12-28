# Wahj

<p align="center">
  <strong>Arabic RTL landing and support site for the Wahj Salla e-commerce theme</strong>
</p>

<p align="center">
  <a href="https://fady-ezzat-garras.github.io/Wahj/">
    <img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-00a3aa?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://github.com/fady-ezzat-garras/Wahj">
    <img src="https://img.shields.io/badge/GitHub-Wahj-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repository" />
  </a>
  <img src="https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19.1.0" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.1.7-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4.1.7" />
  <img src="https://img.shields.io/badge/Language-Arabic_RTL-0f172a?style=for-the-badge" alt="Arabic RTL" />
</p>

Wahj is a polished, single-page Arabic experience for merchants exploring the **Wahj** theme on [Salla](https://salla.sa). The site presents the theme’s value, showcases storefront surfaces, lists product highlights, shares customer quotes, and puts technical support one tap away.

The interface is built for right-to-left reading: `lang="ar"`, `dir="rtl"`, Cairo typography, and RTL-aware spacing throughout. This repository holds the production build that GitHub Pages serves at the live URL below.

**Live demo:** [https://fady-ezzat-garras.github.io/Wahj/](https://fady-ezzat-garras.github.io/Wahj/)

---

## Overview

| | |
| --- | --- |
| **Product** | Marketing and support site for the Wahj Salla theme |
| **Audience** | Arabic-speaking Salla merchants |
| **Experience** | One scrolling page with sticky header, feature sections, support, and a floating WhatsApp action |
| **Locale** | Arabic, RTL |
| **Hosting** | GitHub Pages |
| **Author** | [Fady Ezzat](https://github.com/fady-ezzat-garras) |

The browser title is **ثيم وهج - الدليل الشامل والدعم الفني** (Wahj Theme — Comprehensive Guide and Technical Support). The page itself is a complete landing flow: brand header, hero, animated stats, storefront highlights, feature grids, testimonials, support contacts, purchase call-to-action, and footer.

---

## Features

### Brand and navigation
- Sticky glass header with the Wahj mark, the line **ثيم سلة المتطور**, and header actions for theme preview and purchase
- Dark gradient canvas, teal hero accents, and frosted cards for a focused storefront-product look
- Responsive layout from compact two-column stats on small screens to multi-column grids on desktop

### Hero and social proof
- Hero headline **استمتع بمزايا غير محدودة** with supporting copy for the new Wahj theme on Salla
- Primary **شراء الآن** and secondary **معاينة الثيم** actions
- Animated counters that settle on **500+** active stores, **98%** customer satisfaction, **24/7** support, and **99.9%** uptime

### Storefront highlights
A three-card showcase for the merchant’s new store on Salla:
- **تصميم الهاتف** — mobile-optimized interface
- **الصفحة الرئيسية** — modern homepage presentation
- **صفحة المنتج** — product-page display

### Theme feature grids
Core highlights presented as icon cards:
- Responsive design across screen sizes
- Customizable colors and fonts
- Performance-focused speed
- Security-minded implementation
- Straightforward store customization
- Comfortable customer experience

Additional highlights:
- Arabic and English language support
- Clean, modern code
- Recurring updates, presented as free lifetime updates
- Quality positioning with a five-star rating

### Testimonials
Three customer quotes with names, roles, and five-star ratings, including feedback on design, support, ease of customization, speed, and sales impact.

### Technical support
A dedicated support section with:
- 24/7 technical support
- Free lifetime updates
- A comprehensive video guide
- Free theme customization
- WhatsApp, email, and phone contact links
- Working hours: Saturday–Thursday, 9:00 AM–6:00 PM; closed on Friday
- A floating WhatsApp button that opens a prefilled inquiry about the Wahj theme

### Conversion close and footer
- Closing call-to-action **ابدأ رحلتك مع وهج اليوم** with purchase pricing of **299 SAR**
- Assurance row: 30-day guarantee, free updates, free technical support, and free installation
- Footer with brand summary, Salla as partner, and contact icon buttons
- Copyright line for 2025

---

## Tech stack

The published site is a React single-page application with a production JavaScript bundle and a Tailwind CSS stylesheet.

| Layer | What the build uses |
| --- | --- |
| UI library | React **19.1.0** and React DOM **19.1.0** (`createRoot`, `StrictMode`) |
| Styling | Tailwind CSS **4.1.7** with custom tokens, `.gradient-bg`, `.hero-gradient`, and `.glass-effect` |
| Components | `data-slot` primitives for button, card, card content, and badge |
| Icons | [Lucide](https://lucide.dev) **0.510.0** |
| Typography | [Cairo](https://fonts.google.com/specimen/Cairo) from Google Fonts |
| Document | Arabic RTL HTML shell with a favicon and a single `#root` mount |
| Hosting | Static files on GitHub Pages under the `/Wahj/` base path |

Asset URLs in `index.html` are rooted at `/Wahj/`, matching the GitHub Pages project path.

---

## Project structure

```text
Wahj/
├── index.html                 # RTL document shell, Cairo font, hashed asset links
├── favicon.ico                # Site icon
├── assets/
│   ├── index-jSPP1EaS.js      # Production React bundle
│   └── index-D584my-e.css     # Production Tailwind stylesheet
└── README.md
```

This repository publishes the compiled site. There is no `package.json` or application source tree in the current tree; local preview is a static serve of these files.

---

## Run locally

Because the build references `/Wahj/...`, serve the repository as a folder named `Wahj` and open that path.

```bash
git clone https://github.com/fady-ezzat-garras/Wahj.git
mkdir -p /tmp/wahj-preview
ln -sfn "$(pwd)/Wahj" /tmp/wahj-preview/Wahj
python3 -m http.server 8080 --directory /tmp/wahj-preview
```

Then open [http://localhost:8080/Wahj/](http://localhost:8080/Wahj/).

Any static server works if the site is reachable at `/Wahj/` so the script, stylesheet, and favicon resolve.

---

## Deployment

GitHub Pages hosts the default branch of this repository. After the static files are on `main`, the site is available at:

**[https://fady-ezzat-garras.github.io/Wahj/](https://fady-ezzat-garras.github.io/Wahj/)**

The repository homepage and the live demo use that same URL.

---

## Author

**Fady Ezzat** — full-stack engineer who builds Salla and Zid themes, with a focus on Arabic-first, RTL e-commerce experiences.

- GitHub: [https://github.com/fady-ezzat-garras](https://github.com/fady-ezzat-garras)
- Portfolio: [https://fady-ezzat.vercel.app/](https://fady-ezzat.vercel.app/)

---

<p align="center">
  <a href="https://fady-ezzat-garras.github.io/Wahj/">Open the live Wahj site</a>
  ·
  <a href="https://github.com/fady-ezzat-garras">Fady Ezzat on GitHub</a>
  ·
  <a href="https://fady-ezzat.vercel.app/">Portfolio</a>
</p>
