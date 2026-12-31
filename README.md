# FORGE FITNESS — Midnight Slate Gym Website

A responsive React + Vite + Tailwind CSS gym website starter with Lucide icons.

## Run locally

1. Install Node.js 18+.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown by Vite.
5. Run `npm run build` to create the production build in `dist/`.

## Customize before publishing

Edit `src/data.js` to change the gym name, contact information, WhatsApp number, address, opening hours, prices, trainer profiles, gallery images, facilities, testimonials and statistics. The current values are placeholders; do not publish sample details as factual business information. Replace sample trainer and testimonial content with verified details and approved photos.

The contact form currently performs browser-side validation only. It deliberately does not show a fake success message or claim an enquiry was sent. Connect a backend/API or a form service before accepting enquiries. Add spam protection, server-side validation and a privacy notice appropriate to your jurisdiction.

Replace the Google Maps URL and social links in `src/data.js`. Gallery and hero images are remote Unsplash URLs; replace with optimized, owned/licensed images for production.

## Deploy to Vercel

Import the project repository into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
