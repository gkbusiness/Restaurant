# SAGAR — Premium Restaurant Experience

A responsive, editorial restaurant website with a cinematic hero, Three.js ambient 3D particles, animated signature dish carousel, category-filtered menu, food configurator, and localStorage-powered cart.

## Run locally
Open `index.html` in a modern browser, or use a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages
1. Open repository **Settings → Pages**.
2. Select **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then Save.

## Functionality
- Menu category filtering and dish selection.
- Custom sizes, add-ons, special instructions, quantity and live price calculation.
- Cart add/remove/quantity updates and persistence via localStorage.
- Swipe-enabled signature carousel with automatic rotation.
- Responsive mobile navigation and cart/configurator drawers.
- Mailto-based order enquiry handoff.

## Integration status
Online payment, live reservations, delivery, inventory and order management are **not connected**. The cart's “Continue to enquiry” action opens a prefilled email and does not submit or charge an order. Restaurant address, opening hours, contact email/phone, verified reviews and final menu prices must be supplied by the restaurant before public launch. The site intentionally avoids inventing these details.

## Stack
HTML5, CSS3, Vanilla JavaScript, Three.js, GSAP + ScrollTrigger, Lucide icons.
