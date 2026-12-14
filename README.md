# Curvy-Women-Fashion-CapStone
# Curvy Women Wardrobe — Digital Storefront & AI Stylist

## 1. Business Theme
Curvy Women Wardrobe is an inclusive clothing boutique specializing in proportion-tailored apparel (sizes 12W–28W) designed specifically for curvy women.

## 2. Live Links
- **Live GitHub Pages Site:** https://yourusername.github.io/curvy-women-wardrobe/
- **GitHub Repository:** https://github.com/yourusername/curvy-women-wardrobe
- **Deployed Proxy Server (Render):** https://your-proxy-app.onrender.com

## 3. How `proxy-key` Is Used
All chat requests from `script.js` are sent via `fetch()` to a proxy server deployed on Render. The actual AI API key is stored safely inside Render's Environment Variables so no secret keys appear in the frontend code or Git history.

## 4. System Prompt Guardrails
The AI Stylist is configured with a strict system prompt containing Curvy Women Wardrobe's exact 6-piece catalog, prices, size range (12W–28W), showroom address, and operating hours. It is instructed to answer solely from those business facts, never invent items or discounts, and politely decline off-topic questions while redirecting shoppers back to the store.

## 5. Challenges Completed
- **Challenge A (Products from Data):** Stored all 6 garments as objects in a JavaScript `products` array and dynamically rendered each `<article>` card into `#product-grid` using `.forEach()` and `document.createElement()`.
- **Challenge B (Category Filter):** Added category buttons (`All`, `Dresses`, `Denim`, `Tops`, `Outerwear`) with click event listeners that use `.filter()` on the `products` array and re-render matching cards immediately.