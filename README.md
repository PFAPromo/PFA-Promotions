# Vercel reseller starter

A plain Next.js storefront you can deploy to Vercel and later connect to a supplier API such as TRENDS.

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Deploy to Vercel

1. Upload this folder to GitHub.
2. Import the repo into Vercel.
3. In Vercel Project Settings > Environment Variables, add:
   - `TRENDS_API_KEY`
   - `TRENDS_API_BASE_URL`
4. Redeploy.

## Files to edit first

- `app/layout.js` for your site name
- `app/page.js` for your hero text
- `lib/mockProducts.js` for sample products
- `app/api/products/route.js` for your real supplier endpoint path

## Notes

- API keys belong in environment variables only.
- The `/api/products` route returns sample data until your real API is connected.
