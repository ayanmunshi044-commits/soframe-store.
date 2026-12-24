# SOFRAME (demo storefront)
## Run
Install Node 22, then `npm install` and `npm run dev`. Build with `npm run build`.
## Configure
Edit `src/data.ts`: bKash/Nagad numbers, email, delivery charges, VIP %, products. Photos go in `public/`.
## Deploy
Push to the `main` branch on GitHub, then set Settings > Pages > Source to "GitHub Actions".
## Before taking real orders
Orders, stock and VIP status live only in each visitor's browser. You never receive them.
Not yet built: Supabase database with Row Level Security, real authentication, admin dashboard (products, image upload, orders, status, VIP settings), newsletter, testimonials, social links.
The VIP password is in the frontend code and is not secure.

## Vercel
`package.json` and the `src` folder (with `main.tsx`, `App.tsx`, `data.ts`, `index.css`) must sit side by side in the repository. Root Directory must be the folder that holds them. Error TS18003 means Vercel found no source files in `src`.
