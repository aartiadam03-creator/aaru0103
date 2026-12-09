# The Sweetest Think — dessert e-commerce + bakery management (React + TS + Tailwind)
## Run
```
npm install
npm run dev      # http://localhost:5173
```
## Demo logins (password: `password123`)
customer@ · owner@ · manager@ · chef@ · inventory@ · processing@ · delivery@ `sweetest.test`
Customers go to `/account`; staff are redirected to `/dashboard`, which shows only the sections their role permits (`PERMS` in `src/context/AppContext.tsx`). Route guards live in `src/routes/Protected.tsx`.
## Structure
`src/pages` (Customer.tsx, Dashboard.tsx) · `src/services/api.ts` (all API calls) · `src/mock-data/db.ts` · `src/context` · `src/routes` · `src/types`
## Order flow / roles
Pending → Accepted (processing) → Preparing → Ready (chef) → Packed → Out for Delivery (processing) → Delivered (delivery). Owner/manager can advance any step.
## Connecting a real backend
Every call is a method on `api` in `src/services/api.ts` and its comment names the REST endpoint (e.g. `POST /api/auth/login`). Set `VITE_API_URL`, set `USE_MOCK=false`, and replace each method body with `fetch(API_BASE_URL + path)` returning the same shapes.
## Payments
Cash on Delivery and a *simulated* online payment (with a "simulate failure" toggle). No real money moves; swap in a gateway inside `api.placeOrder`.
## Not yet included
Custom-cake builder page, recipes, coupons/banners admin, reviews, profile editing, role editor, analytics charts, kitchen/delivery as separate layouts.
