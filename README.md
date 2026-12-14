# PeakFit — Sports & Fitness E-Commerce Store

A multi-page responsive sports and fitness online store built strictly with **HTML5** and **CSS3** (No JavaScript, no frameworks, offline-ready) for the Practical Course (*Web and Network Programming*) at the Faculty of Computers and Informatics, Zagazig University.

## Store Overview
- **Business Domain:** Sports & Fitness E-Commerce (selling gym equipment, sportswear, and workout accessories in EGP).
- **Product Categories:**
  1. Gym & Home Equipment
  2. Sportswear & Shoes
  3. Fitness Accessories

## Strict Rules
- **HTML5 & CSS3 only:** No `<script>`, no inline events (`onclick`), and no CSS/JS libraries (Bootstrap, Tailwind, etc.).
- **Single Stylesheet:** All styles must live in `css/style.css`. No inline `style=""` attributes or `<style>` tags.
- **Offline First:** All product and store images must be stored locally inside `images/` using relative paths.
- **Documentation Comment:** Every HTML file must include a comment right after `<!DOCTYPE html>` stating the team name, page purpose, and author name.

## Folder Structure
- `index.html` & `about.html` — Home & Store Info / Gear Guide pages
- `catalogue*.html` — Main sports catalogue and static filter/sort/search states
- `product-01.html` to `product-08.html` — Individual sports product detail pages
- `login.html`, `register.html`, `cart.html`, `checkout.html`, `confirmation.html` — User & order flow
- `css/style.css` — Global and page-specific styles
- `images/` — Local sports product and store assets

## Team Task Distribution (4 Members)
1. **Omar AboElmaaty (Team Lead):** Project setup, `css/style.css` base, `index.html`, `about.html`
2. **Omar Wael:** `catalogue.html` + 4 catalogue state pages (`category`, `price`, `search`, `empty`)
3. **Omar Hossam:** `product-01.html` through `product-08.html` + product images
4. **Omar Soliman:** `login.html`, `register.html`, `cart.html`, `checkout.html`, `confirmation.html`
