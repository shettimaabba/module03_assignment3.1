# CSS Assignment Submission
Name: Shettima Abba
Assignment number: 3.1
GitHub repository URL: https://github.com/shetimaabba/module03_assignment3.1
Live preview URL: https://shetimaabba.github.io/module03_assignment3.1/module-03/Assignment%203.1/
Compulsory platform: X
Direct social post URL: https://x.com/dev_fadawu/status/2136106983346348543?Ki=GPr7YsJT8qa6HWFBhrs&s=20)

## What I built
I transformed my Module 02 "Amospikins Mentorship Program" HTML page into a
styled site using an external style.css. I added a product section with three
products (Laptop, Keyboard, Mouse), made Laptop the featured product, and
disabled the Mouse button ("Out of Stock"). I styled the background, headings,
body text, navigation lists, links, image, buttons, form and spacing, and made
the product grid responsive.

## What I learned (at least three points)
1. Specificity order: ID (1,0,0) > class (0,1,0) > element (0,0,1). I used
   `.product.featured` to override the base `.product` border without !important.
2. Descendant (` `) vs child (`>`) selectors: `nav ul` matches nested lists at
   any depth, while `nav > ul` only matches the direct child.
3. Pseudo-classes (`:hover`, `:disabled`, `:first-of-type`) style state and
   position without adding classes. I used `button:disabled:hover` so the
   disabled button doesn't change colour on hover.
4. `::first-letter` is a pseudo-element (double colon) and applies to block
   elements — I used `.product h3::first-letter`.

## Biggest problem and how I fixed it
The disabled button still changed colour on hover because `button:hover`
matched it. I fixed it with `button:disabled:hover` placed after the hover rule,
plus `cursor: not-allowed`. I also used `:first-of-type` instead of
`:first-child` on `.product` because the `<h2>` inside `.products` is the first
child, so `:first-child` would have matched the heading, not the first product.

## Evidence
- Screenshots: module-03/Assignment 3.1/evidence/before.png, module-03/Assignment 3.1/evidence/after.png
- Required exercise/game proof: module-03/Assignment 3.1/evidence/css-diner.png
- Relevant report file: module-03/Assignment 3.1/ANSWERS.md