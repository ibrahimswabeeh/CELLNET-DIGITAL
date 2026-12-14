# CELL NET DIGITAL website
React + TypeScript + Tailwind CSS v4 + Lucide + Framer Motion (Vite).

## Run
    npm install
    npm run dev        # http://localhost:5173
    npm run build      # outputs dist/
    npm run preview

## Deploy
Upload `dist/` to any static host (Netlify, Vercel, Cloudflare Pages, GitHub Pages) – build command `npm run build`, output `dist`.

## Brand logos
Bundled glyphs exist for 11 brands (Simple Icons). For the rest, drop official files into `src/assets/logos/<slug>.svg|png`
(slugs in `src/data/brands.ts`, e.g. `whirlpool.svg`). They are picked up automatically and override any glyph.

## Contact form
No backend is connected. After validation the form opens WhatsApp with the details pre-filled. To store enquiries instead,
connect a service (e.g. Formspree, EmailJS, or your own API) in `src/components/ContactForm.tsx`.

## Maps
The embed searches "P.K. Tower, Mudipu"; replace `mapEmbed` in `src/data/business.ts` with the share-embed URL from Google Maps once the exact pin is verified.
