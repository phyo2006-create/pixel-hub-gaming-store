# Pixel Hub — Online Gaming Storefront

A responsive, multi-page online gaming shop built from Figma wireframes for **Introduction to Internet Technologies (Semester 3)** and upgraded beyond the base HTML/CSS requirement with interactive JavaScript.

**Live Demo:** https://pixelhub-phi.vercel.app

---

## Features

- **Home Page (`index.html`)** — Hero showcase, trust strip, featured drops, category bento grid, membership packages (Gold, Platinum, Diamond), and newsletter signup.
- **Product Catalog (`product.html`)** — Browse games, consoles, accessories, peripherals, and membership packages with category pill filters and live search.
- **Authentication & Membership (`register.html`)** — Sign-in and registration tabs with URL plan pre-selection (`?plan=gold`, `?plan=platinum`, `?plan=diamond`) synced across all pages via `localStorage` (`pixelhub_user`).
- **Shopping Cart & Checkout (`checkout.html`)** — Persistent `localStorage` cart (`pixelhub_cart`) with live navbar badge syncing, quantity controls, item removal, promo code support (`PIXEL10` for an extra 10% off), and automatic membership tier discounts:
  - **Gold Package:** 5% off
  - **Platinum Package:** 15% off
  - **Diamond Package:** 25% off
- **Contact & Support Hub (`contact.html`)** — Direct contact channels, topic-based support message form, interactive dual 5-star rating widget (Website Experience & Customer Service), and expandable FAQ accordion.
- **Responsive Navigation** — Sticky navbar with mega-dropdown menu, search bar, profile account dropdown, and mobile hamburger menu.

---

## Tech Stack

- **Front-End:** HTML5, CSS3, JavaScript (ES6+)
- **Design & Icons:** Figma, Google Fonts (*Orbitron* & *Inter*), Font Awesome 6
- **State Persistence:** Browser `localStorage`
- **Deployment:** GitHub + Vercel (automatic redeployment on push)

---

## Project Structure

```text
├── index.html      # Landing page & featured drops
├── product.html    # Filterable product catalog
├── register.html   # Sign in / create account & package selection
├── checkout.html   # Cart, promo code & tier discount checkout
├── contact.html    # Support hub, star rating & FAQ
└── *.jpg           # Background & showcase images
