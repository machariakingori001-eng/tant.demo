# TANT ARTS Website

## Overview

TANT ARTS is a static marketing website for a creative agency based in Nairobi, Kenya. The agency specializes in photography, videography, and brand visibility services. The website serves as a portfolio and lead generation tool with pages for home, about, portfolio, and contact.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- Pure HTML5, CSS3, and vanilla JavaScript (no build tools or frameworks)
- Bootstrap 5.3 for responsive grid and utility classes (loaded via CDN)
- Font Awesome 6.0 for icons (loaded via CDN)
- Google Fonts (Manrope) for typography

**File Structure:**
```
/assets
  /css
    styles.css      # All custom styles with CSS variables
  /js
    main.js         # Theme toggle, mobile menu, utilities
  /images
    logo.jpg        # Brand logo
index.html          # Home page
about.html          # About page
portfolio.html      # Portfolio page
contact.html        # Contact page
```

**Design System:**
- CSS custom properties (variables) define the entire color palette and spacing
- Light/dark theme support via `data-theme` attribute on `<html>` element
- Theme preference persists in localStorage
- Smooth theme transitions with `.theme-transition` class
- Respects `prefers-reduced-motion` for accessibility

**Theme Implementation:**
- Default theme is light mode
- Inline script in `<head>` applies stored theme before page render to prevent flash
- Toggle button switches between light/dark and triggers CSS transition
- All color values reference CSS variables that change based on `data-theme`

**Navigation Pattern:**
- Desktop navigation with logo, menu links, and theme toggle
- Mobile hamburger menu with slide-in overlay
- Consistent header with social links and contact info across pages

### Backend Architecture

This is a static website with no backend. There is no server-side code, database, or API.

### Data Storage

- **localStorage**: Used only for persisting theme preference (light/dark mode)
- No other client-side or server-side data storage

## External Dependencies

**CDN Resources:**
- Bootstrap 5.3.0 - CSS framework for responsive layout
- Font Awesome 6.0.0 - Icon library
- Google Fonts - Manrope font family

**Third-Party Integrations:**
- Social media links (Facebook, Instagram, X/Twitter, YouTube, TikTok) - external links only, no API integration
- No analytics, form backends, or embedded widgets currently implemented

**Contact Methods:**
- Phone: +254 792 564 712
- Email: hello@tantarts.co.ke
- No form submission backend configured