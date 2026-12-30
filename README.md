# HashPage

Zero-database static HTML and ZIP hosting platform with a live code editor, AES-256-GCM password protection, ZIP auto-bundling, downloadable QR codes, and instant URL hash deployment (`#v=` and `#p=`).

## Deploy to Vercel

No environment variables, database, or backend setup are required — everything runs 100% client-side in `index.html`.

### Option 1: GitHub + Vercel Dashboard
1. Push this repository to GitHub.
2. Open [vercel.com/new](https://vercel.com/new) and import the repository.
3. Click **Deploy** — `vercel.json` automatically configures Vite (`npm run build` -> `dist`).

### Option 2: Vercel CLI
```bash
npx vercel --prod
```

## Local Development
```bash
npm install
npm run dev
```
