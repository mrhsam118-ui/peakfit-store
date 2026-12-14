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

## Official Product Catalog (Single Source of Truth)
All team members must use these exact product names, categories, prices (in EGP), and image paths:

| ID | Product Name | Category | Price (EGP) | Image Path | Detail Page |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | Adjustable Dumbbell Set (20kg) | Gym Equipment | 1,850 | `images/product-01.jpg` | `product-01.html` |
| 02 | Non-Slip Pro Yoga Mat | Gym Equipment | 450 | `images/product-02.jpg` | `product-02.html` |
| 03 | Pull-Up Doorway Bar | Gym Equipment | 620 | `images/product-03.jpg` | `product-03.html` |
| 04 | Dry-Fit Training T-Shirt | Sportswear | 380 | `images/product-04.jpg` | `product-04.html` |
| 05 | Flex Running Shorts | Sportswear | 340 | `images/product-05.jpg` | `product-05.html` |
| 06 | AeroStride Running Shoes | Sportswear | 1,650 | `images/product-06.jpg` | `product-06.html` |
| 07 | Insulated Gym Shaker Bottle | Accessories | 220 | `images/product-07.jpg` | `product-07.html` |
| 08 | Padded Weightlifting Gloves | Accessories | 290 | `images/product-08.jpg` | `product-08.html` |

## Team Task Distribution (4 Members)
1. **Omar AboElmaaty:** Project setup, `css/style.css` base, `index.html`, `about.html`
2. **Omar Wael:** `catalogue.html` + 4 catalogue state pages (`category`, `price`, `search`, `empty`)
3. **Omar Hossam:** `product-01.html` through `product-08.html` + product images
4. **Omar Soliman:** `login.html`, `register.html`, `cart.html`, `checkout.html`, `confirmation.html`

https://github.com/omar-maaty/peakfit-store.git
