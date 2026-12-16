# Aradhya PG website (Boys only)
## Local
`npm install`, copy `.env.example` to `.env.local`, `npm run dev`.
## Database
Create a free Postgres database on neon.tech, run `db/schema.sql` in its SQL editor, set `DATABASE_URL`.
Enquiries: `/admin` (username `admin`, password `ADMIN_PASSWORD`; use a long one).
## Deploy (Vercel)
Push to GitHub, import in Vercel, add the variables from `.env.example`, deploy. Set NEXT_PUBLIC_SITE_URL to the live URL and redeploy.
## Owner checklist
- Edit `lib/config.ts`: facilities, rooms, rent, photos (WebP in `public/`).
- Check the map pin; the embed searches by name and address.
- Confirm details in `lib/content.ts`.
## SEO plan
1. Claim Google Business Profile with the same name, address, phone.
2. Submit `/sitemap.xml` in Search Console.
3. Add real photos; ask genuine tenants for reviews.
4. `seo/keywords.csv` holds generated variations (no search volume data). Use it for ideas; do not paste into pages.
FAQPage schema is omitted: Google shows FAQ rich results only for limited site types.
