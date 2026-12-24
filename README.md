# Cornerstone Infra website

A responsive React + Vite website for Cornerstone Infra. Catalogue photographs are extracted from the supplied 10-page company PDF and stored in `public/images/`.

## Requirements
- Node.js 20.19+ (or a current Node.js LTS release)
- npm
- Internet connection for Google Fonts and the embedded Google Maps view

## Run locally (Windows PowerShell)

1. Install Node.js from https://nodejs.org/ and restart PowerShell.
2. Open PowerShell in this project folder.
3. Install dependencies:

```powershell
npm install
```

4. Start the development server:

```powershell
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```powershell
npm run build
npm run preview
```

The production website is generated in the `dist` folder.

## Enquiry form

The contact form uses a no-backend `mailto:` workflow. It opens the visitor's default email application with the enquiry fields filled in; the visitor must press Send. No form data is stored or transmitted by this website. This keeps deployment simple and avoids collecting personal data on an unconfigured server.

WhatsApp opens a chat with the first published company phone number. To override the number, copy `.env.example` to `.env.local` and set `VITE_WHATSAPP_NUMBER` to the full international number without `+`, spaces or punctuation. Restart Vite after changing environment variables.

## Deploy to Vercel

1. Create a Git repository and push this project to GitHub.
2. Sign in at https://vercel.com/ and choose **Add New → Project**.
3. Import the GitHub repository.
4. Vercel detects Vite automatically. Confirm:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`
5. If desired, add `VITE_WHATSAPP_NUMBER` under Project → Settings → Environment Variables.
6. Click **Deploy**.
7. Add your custom domain under Project → Settings → Domains. Update the canonical URLs in `public/sitemap.xml` and submit the sitemap in Google Search Console after the domain is live.

`vercel.json` provides SPA route rewrites so direct links to pages and project details work after deployment.

## SEO checklist
- Page-specific document titles and meta description updates.
- Open Graph defaults in `index.html`.
- `public/robots.txt` and `public/sitemap.xml`.
- Organization/GeneralContractor JSON-LD with catalogue-sourced business details.
- Submit `https://YOUR-DOMAIN/sitemap.xml` in Google Search Console.
- Replace `https://www.cornerstoneinfra.in` in sitemap and robots with the actual production domain.

## Project content accuracy
- The Sumadhura project page uses catalogue photographs from pages 7–8. Original GPS overlays remain part of the extracted image files.
- The catalogue identifies the work as a Sumadhura site in Bengaluru, Karnataka. The site does not assert unverified coordinates or project area.
- Other catalogue photos are grouped as sports/recreation and civil construction work where the catalogue does not give individual project names or locations.
- No testimonials, awards, completion metrics or unsupported credentials are added.
- Company phone numbers, emails and founder details are transcribed from page 10.

## Main structure

```text
cornerstone-infra/
├── public/
│   ├── images/              # Extracted catalogue photographs and logo
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── App.jsx              # Pages, navigation, gallery and interactions
│   ├── data.js              # Catalogue-backed company/service/project content
│   ├── main.jsx
│   └── styles.css
├── .env.example
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vercel.json
└── vite.config.js
```
