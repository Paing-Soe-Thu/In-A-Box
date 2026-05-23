# In A Box (Food Delivery Web Pages)

**In A Box** is a simple multi-page front-end website for a food delivery / meal service. It’s built using plain **HTML** with shared styling from **all.css**, and uses **Bootstrap** + **Font Awesome** via CDN for layout, UI components, and icons.

## Live / Demo
Open any page directly in your browser (example):
- `Home.html`
- `SignUp.html`
- `SignIn.html`

> This project is static (no backend code included), so it runs directly in the browser.

## Features / Main Pages
From the navigation bar, the site provides access to:
- **Home** (`Home.html`) – landing page with carousel + “About Us”
- **Sign Up** (`SignUp.html`) – user registration form
- **Sign In** (`SignIn.html`) – login page
- **Recipe** (`Recipe.html`) – recipe section
- **Package** (`Package.html`) – package options
- **Contact Us** (`ContactUs.html`) – contact page (includes embedded map area styling)
- **Meal Planner** (`MealPlanner.html`) – meal planning page
- **Nutritional Information App** (`NutritionalInformationApp.html`) – nutrition related UI
- **Weekly Recipies Choice** (`WeeklyRecipies.html`) – weekly recipe selection
- **Gift Boxes** (`Giftbox.html`) – gift box options
- **Baked At Home Set** (`BakedAtHomeSet.html`)
- **Ingredients** (`Ingredients.html`)
- Additional recipe pages:
  - `Recipes1.html`, `Recipes2.html`, `Recipes3.html`

## UI/Styling
- Shared stylesheet: **`all.css`**
- Media assets: **`photos/`** (images used across pages)
- Design theme: a dark “glass” / modern culinary look (custom CSS variables + component styling)
- Layout & components: **Bootstrap (CDN)**
- Icons: **Font Awesome (CDN)**

## Folder Structure
```text
.
├─ all.css
├─ Home.html
├─ SignUp.html
├─ SignIn.html
├─ ContactUs.html
├─ Recipe.html
├─ Package.html
├─ MealPlanner.html
├─ NutritionalInformationApp.html
├─ WeeklyRecipies.html
├─ Giftbox.html
├─ BakedAtHomeSet.html
├─ Ingredients.html
├─ Recipes1.html
├─ Recipes2.html
├─ Recipes3.html
└─ photos/
   └─ (all images used by the site)
```

## How to Run
Because this is a static front-end project:

1. Ensure you have the full folder contents (HTML files, `all.css`, and `photos/`).
2. Open the file in a browser:
   - double-click `Home.html`, or
   - right-click → **Open with** your preferred browser.

## Notes
- Links between pages use relative URLs (e.g., `Home.html`, `SignUp.html`), so keep the same folder structure.
- The `SignUp.html` form currently provides the UI only (no backend submission logic is included in this project).

## Credits / Libraries
- Bootstrap CSS/JS (via CDN)
- jQuery / Popper (via CDN)
- Font Awesome (via CDN)
- Google Fonts (Outfit font referenced in `all.css`)

