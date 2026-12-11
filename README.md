# HAVEN – Real Estate Group

A premium, fully responsive real estate agency website built with **React 19**, **Vite** and **Lucide React** icons, styled with hand-written CSS (no framework).

> HAVEN is a fictional brand. All properties, people, testimonials and market figures are sample content.

## Getting started

```bash
npm install
npm run dev      # local dev server
npm run build    # production build in dist/
npm run preview  # serve the production build
```

## Features

- **Hero search**: Buy/Rent toggle, location, property type, min/max price (with range validation). Results filter the listings live.
- **Listings**: reusable `PropertyCard`, status tabs, category pills, sorting, removable filter chips, empty state, save/favourite toggle, "View all" toggle.
- **Property details modal**: accessible dialog (focus trap, Esc, focus restore) with a "Schedule a Viewing" action that pre-fills the contact form.
- **Categories** open pre-filtered listings; **agent** and **List Your Property** buttons pre-fill the contact form.
- **Market insights**: hand-built responsive SVG line and bar charts with hover/keyboard tooltips and a table view.
- **Contact form** with inline, accessible validation (name, email, phone, message) and a simulated send state; **newsletter** validation in the footer.
- Scroll-spy navigation, sticky blurred header, mobile menu, smooth scrolling, scroll-reveal animations (respecting `prefers-reduced-motion`), image loading shimmer and fallbacks.

## Structure

```
src/
  App.jsx                 page composition + shared state (filters, saved, modal, contact intent)
  index.css               design tokens and all styles
  utils.js                price formatting, smooth scroll
  data/siteData.js        properties, agents, stats, testimonials, office info
  hooks/                  useReveal, useScrollSpy, useElementWidth
  components/             Navbar, Hero, SearchPanel, FeaturedProperties, PropertyCard,
                          PropertyModal, Categories, About, WhyChooseUs, Agents,
                          MarketInsights, charts/, Testimonials, Contact, Footer, ...
```

Photography is loaded from Unsplash; swap the URLs in `src/data/siteData.js` for your own images.
