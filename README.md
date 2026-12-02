# BillSatyapana – Capstone Responsive Website (Web Dev I, Lab Assignment 5)

**Theme:** Fintech Dashboard  
**Author:** Kartikeay Kumar

BillSatyapana is a hospital bill verification service for Indian patients. It compares each charge on an itemised bill with CGHS and NPPA reference rates and explains every flag in plain language. This static site is built with only HTML5 and CSS3 (no JavaScript).

## Sections implemented
- **Header / navigation:** logo, brand name, internal links, "Skip to main content" link, CSS-only mobile menu
- **Hero:** headline, tagline, two call-to-action buttons, dashboard illustration with a slide-up animation
- **Stats:** four key numbers (demo figures)
- **Features:** four `<article>` cards
- **Recent bill checks:** transaction-style cards with status pills and score meters, plus a filter sidebar (visual only)
- **How it works:** ordered list of four steps
- **Pricing:** three plan cards (sample pricing)
- **FAQ:** accordion built with `<details>`
- **Contact / check form:** labels, `required`, placeholders, file upload, consent checkbox
- **Footer:** contact links, SVG social icons, copyright

## Layout techniques
- CSS Grid for all card layouts, stats, steps, pricing, contact and footer
- Flexbox for header, navigation, buttons, filters and pricing cards
- CSS variables in `:root` for colours, fonts, spacing, radius and shadow
- Relative units (`rem`, `%`, `clamp()`), root font-size 100%
- Hover effects with `transition: all .25s ease` and one `@keyframes` animation (hero slide-up)

## Breakpoints
| Range | Behaviour |
|---|---|
| ≥ 1440px | Wider container |
| ≥ 1024px (desktop) | 4-column feature grid, 3-column cards, sidebar beside cards |
| ≤ 1023px | 2-column grids, filters move above the cards |
| ≤ 768px | Single column, stacked header with toggle menu |
| ≤ 480px | Full-width buttons, single-column form |

## Accessibility
Semantic landmarks (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`), alt text on images, `aria-label` on the menu toggle and social links, labels on all form fields, visible focus styles, and reduced-motion support.

## How to run
1. Keep `index.html`, `style.css` and the `images/` folder together.
2. Open `index.html` in any browser. No build step is needed.

## Notes
All figures, hospitals and prices are made-up demo data.
