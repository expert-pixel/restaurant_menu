# Restaurant Digital Menu + WhatsApp Ordering

Mobile-only menu for table QR codes. React + TypeScript + Tailwind CSS (Vite). Free hosting on GitHub + Cloudflare Pages. No backend or database.

> **Before going live:** `src/data/menu.ts` and the restaurant name in `src/config/restaurant.ts` contain **sample placeholder data**. Replace them with the real menu card details.

## Project structure

```
index.html                 page shell
package.json               dependencies and scripts
.node-version              Node 20 for Cloudflare
vite.config.ts / tailwind.config.js / postcss.config.js / tsconfig.json
public/logo.svg            logo (replace with the real one, keep or update the path in config)
src/config/restaurant.ts   name, logo, WhatsApp number, welcome text
src/data/menu.ts           THE MENU: edit this to update dishes and prices
src/lib/                   table detection, WhatsApp message builder
src/hooks/useCart.ts       cart logic
src/components/            Header, CategoryNav, MenuItemCard, CartBar, CartDrawer, TableInput
```

## 1. Put the project on GitHub (no software needed)

1. Create a free account at https://github.com and click **New repository**. Name it e.g. `cafe-menu`, keep it Public or Private, click **Create repository**.
2. **Unzip this ZIP on your computer.**
3. On the new repository page click **uploading an existing file**.
4. Drag **everything inside the unzipped folder** (not the ZIP, not the outer folder) into the page. Make sure hidden files `.gitignore` and `.node-version` are included. If your file manager hides them, enable "show hidden files".
5. Click **Commit changes**. The repository root must show `package.json`, `index.html`, `src`, `public`.

## 2. Deploy on Cloudflare Pages (free)

1. Sign up at https://dash.cloudflare.com (no credit card is needed for Pages).
2. Go to **Workers & Pages → Create → Pages → Connect to Git**. Authorise GitHub and choose your repository.
3. Use these settings:
   - **Production branch:** `main`
   - **Framework preset:** Vite (or None)
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Root directory:** leave empty
   - Optional environment variable: `NODE_VERSION` = `20`
4. Click **Save and Deploy**.
5. Choose the **project name carefully**: it becomes your permanent address `https://PROJECT-NAME.pages.dev`. Do not rename or delete the project after printing QR codes.

Every commit to `main` now redeploys automatically at the same address. Pull requests/other branches only create temporary preview URLs: never print those.

**Check a deployment:** Cloudflare → your project → **Deployments**. "Success" means it is live. Open `https://PROJECT-NAME.pages.dev/?table=12` on your phone: the header should say "Table 12".

## 3. Edit the menu on GitHub

1. Open your repository → `src` → `data` → `menu.ts`.
2. Click the **pencil icon** (Edit this file).
3. **Change a price:** change the number after `price:`, e.g. `price: 220` → `price: 240`.
4. **Add a dish:** copy one full line `{ id: "...", ... },` inside a category's `items`, paste it below, and change `id` (unique, lowercase, no spaces), `name`, `price`.
5. **Remove a dish:** delete its whole line.
6. **Make unavailable / available:** set `available: false` / `available: true`.
7. **Add a category:** copy a whole `{ id: "...", category: "...", items: [ ... ] },` block.
8. Keep commas, quotes and brackets exactly as they are. Click **Commit changes…** → **Commit directly to the main branch**.
9. Wait 1–2 minutes, then refresh the website. If the Cloudflare deployment shows "Failed", see Troubleshooting.

Restaurant name, WhatsApp number and welcome text are in `src/config/restaurant.ts`. The number must be in international format without `+` or spaces (e.g. `918770886234`). Put a logo file in `public/` and set `logo: "/yourfile.png"`. Dish photos (optional): add files to `public/images/` and set `image: "/images/dish.jpg"`. Only use real photos of that dish.

## 4. QR codes

1. Format for each table: `https://PROJECT-NAME.pages.dev/?table=1`, `...?table=2`, and so on.
2. Open https://qrvisual.com/, choose a **static** URL QR code, paste the URL, download in high resolution (PNG/SVG). Use a static code, never a "dynamic" one.
3. Make one code per table and label the files clearly.
4. Print at least 3 cm × 3 cm with a white margin. Test every printed code with an Android and an iPhone camera: the table number in the header must match.
5. QR codes keep working after menu updates because they only contain the website address and table number.

## 5. Order message

The website opens WhatsApp with this pre-filled text (no prices or totals): `NEW ORDER`, table number, each dish with quantity and optional special instructions, `Total Items`, `Please confirm this order.` The customer must press Send themselves. The restaurant is only notified when that happens.

## 6. Run locally (optional)

```
npm install
npm run dev        # http://localhost:5173/?table=12
npm run build      # outputs dist/
npm run typecheck
```

## Troubleshooting

- **Cloudflare build failed:** open the failed deployment → read the log. Usual causes: `package.json` not in the repository root (files were uploaded inside an extra folder); wrong build command/output directory (`npm run build` / `dist`); a typo in `menu.ts` (missing comma, quote or bracket). Fix and commit again, or use **View file history** on GitHub to restore the previous version of `menu.ts`.
- **Blank page after an edit:** a syntax error in `menu.ts`. Undo the last commit's change.
- **Table not detected:** the URL must contain `?table=NUMBER` with a number from 1 to 999.
- **WhatsApp opens the wrong number:** check `whatsappNumber` in `src/config/restaurant.ts`.
- **Menu change not visible:** wait for the deployment to finish, then hard-refresh the page.
- **Free plan changes:** if Cloudflare or GitHub ever ask for payment details, stop and check their current free-plan terms first.
