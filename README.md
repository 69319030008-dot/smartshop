# SMART SHOP — Youth Hoodie & Streetwear E-Commerce

Modern multi-page storefront prototype built with HTML, CSS and JavaScript.

## Included
- 9 customer pages: Home, Shop, Product Detail, Cart, Checkout, Confirmation, About, Profile/Orders, Contact
- Admin dashboard preview (`admin.html`)
- Product catalog with SKU, price, color, sizes, description and stock
- Search/filter by category, color, size and price
- Product selection, cart quantity/edit/remove, subtotal, demo checkout and order history
- Responsive streetwear editorial styling and hover animation
- Firebase configuration template

## Run locally
1. Unzip the project.
2. Open the folder in Visual Studio Code.
3. Install the VS Code extension **Live Server** (recommended).
4. Right-click `index.html` → **Open with Live Server**.
5. Use the navigation to visit all pages. The cart and demo orders use browser `localStorage`.

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. Sign in to Vercel and import the repository.
3. Framework preset: **Other**; build command can be empty; output directory `.`.
4. Deploy. The site is static HTML/CSS/JS.

## Firebase setup (next integration step)
- Create a Firebase project at https://console.firebase.google.com/
- Enable Authentication (Email/Password) and Firestore.
- Copy project web configuration into `js/firebase-config.js`.
- Add Firebase SDK imports and auth/firestore logic before using real customer accounts or cloud orders.
- Use Firestore Security Rules to ensure customers can only read/write their own profile and orders.
- Grant Admin access with custom claims set from a trusted server/Admin SDK only. Never set admin status from client-side JavaScript.
- For production checkout, connect a trusted server or payment provider; this project does not process payments.

## Important
This is a functional front-end prototype with local demo storage, not a production-ready secured store. Firebase Auth/Firestore config is supplied as a template, but live Firebase integration, payment processing, image uploads and server-authorized admin CRUD must be configured before real customers use it.

## Product imagery
The catalog uses remotely hosted Unsplash image URLs for fashion/product visual assets. Replace these with your own verified hoodie product photography in `js/app.js` for accurate color, item matching and commercial brand consistency.
