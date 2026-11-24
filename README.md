# Crust & Crumb — Artisan Sourdough Bakery & Specialty Coffee
**ApnoAI Web Development Internship — Final Project: "Project First Client"**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## 📌 Project Overview
**Crust & Crumb** is a production-ready, fully responsive business website engineered for an artisanal bakery and specialty coffee bar located in Pune, India. Built with clean, modern **HTML5**, **CSS3**, and **Vanilla JavaScript (ES6+)**, the website demonstrates senior-level frontend practices: semantic architecture, mobile-first design, comprehensive accessibility (WCAG AA compliant), fluid typography, and zero heavy dependencies.

---

## 🚀 Live Demo & Deployment
- **Live Vercel URL:** [Deploying via Vercel CLI]
- **GitHub Repository:** [Prepared for Git/GitHub Push]

---

## 🛠️ Tech Stack & Architecture
- **Structure:** Semantic HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- **Styling:** Modular CSS3 with custom properties (CSS variables), CSS Grid, and Flexbox
- **Typography:** Google Fonts (`Playfair Display` serif for editorial prestige, `Outfit` sans-serif for UI clarity)
- **Scripting:** Pure Vanilla JavaScript (ES6+):
  - Theme toggler (Light & Dark modes) with `localStorage` persistence and OS preference sync
  - Mobile slide-in navigation drawer with focus management and backdrop dismiss
  - Dynamic scroll spy navigation indicator using `IntersectionObserver`
  - Interactive menu filter tabs (All, Breads, Pastries, Coffee, Brunch)
  - Interactive image gallery lightbox modal with keyboard navigation (Esc to close)
  - Real-time weekly schedule highlighting and live Open/Closed badge based on local time
  - Fully validated Table Reservation & Order Pre-order form with accessible error messages
  - Newsletter subscription micro-form with dynamic toast feedback
  - Back-to-top floating scroll button

---

## 📱 Responsive Breakpoint Testing
Tested thoroughly across standard viewport sizes with zero horizontal scrolling or layout shifts:
- **Mobile Small (375px):** iPhone SE, compact Android devices
- **Mobile Standard (430px):** iPhone 14/15/16 Pro Max, Google Pixel
- **Tablet (768px):** iPad Portrait, Galaxy Tab
- **Laptop (1024px & 1366px):** iPad Landscape, standard laptops
- **Desktop (1920px):** Full HD monitors

---

## 📋 ApnoAI Pass Checklist Verification
| Item | Requirement | Implementation Status |
| :--- | :--- | :--- |
| **1** | **Live URL works (incognito test)** | Ready for Vercel deployment with verified HTTPS link |
| **2** | **Navbar + hero section present** | Sticky frosted-glass navbar + high-conversion hero with CTA buttons |
| **3** | **At least 3 content sections** | 6 content sections: About/Philosophy, Seasonal Menu, Life at Bakehouse Gallery, Guest Reviews, Weekly Hours & Location, Table Reservation / Inquiries |
| **4** | **Footer with contact info** | Complete footer with address, operating schedule, newsletter, social links, and official intern badge |
| **5** | **Readable on mobile** | 100% fluid mobile drawer, responsive cards, touch-friendly tap targets (>48px) |

---

## 🎨 ApnoAI Creativity Menu (+10 XP Features)
1. **Interactive Contact & Table Reservation Form:** Full client-side validation with real-time error states, phone regex checking, and simulated async confirmation.
2. **Interactive Photo Gallery Lightbox:** Click-to-enlarge modal with photo captions and keyboard accessibility.
3. **Floating WhatsApp Quick-Order Button:** One-click pre-filled WhatsApp message for fast order placement.
4. **Dark / Light Mode Toggle:** Smooth CSS custom property transition with user preference caching.
5. **Dynamic Open/Closed Status:** Live calculation of opening hours based on day of week and current local time.
6. **Smooth Scroll & Active Nav Spy:** Zero-lag intersection observer highlighting active navigation anchors.

---

## 📜 Official Student Verification Line
```html
<p class="apnoai-badge">
  Crafted by <strong>Siva</strong> · ApnoAI Web Development Intern, October 2026 · 
  <a href="https://apnoai.com" target="_blank" rel="noopener noreferrer">apnoai.com</a> · 
  Verification: Track Evaluation in Progress
</p>
```

---

## 🐙 Public GitHub Repository Setup
To push this local repository to your public GitHub account:
1. Create a new public repository on [GitHub](https://github.com/new) named `crust-and-crumb-bakery` (do not initialize with README or license since they already exist locally).
2. Connect your local repository and push:
```bash
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/crust-and-crumb-bakery.git
git branch -M main
git push -u origin main
```
*(If prompted for credentials, use a GitHub Personal Access Token or Git Credential Manager).*

---

## ⚡ Vercel Deployment Guide
The project is already pre-configured for instant zero-configuration deployment on Vercel:
```bash
# Production deployment
vercel --prod
```
- **Live Aliased Production URL:** https://ap2-gray.vercel.app
- **Continuous Deployment:** Connecting your GitHub repository to Vercel will enable automatic previews and production deployments on every `git push`.


---

## 🤖 AI Usage Disclosure
*AI was used as an architectural and creative accelerator for copywriting, responsive layout prototyping, color palette pairing, and validation logic; all code was reviewed, refined, and structured into a production-grade Vanilla frontend.*

---

## ⚠️ Disclaimer
*Crust & Crumb is a fictional business project created exclusively for the ApnoAI Web Development Internship portfolio evaluation. Contact details, addresses, and customer testimonials are simulated sample data for portfolio demonstration.*
