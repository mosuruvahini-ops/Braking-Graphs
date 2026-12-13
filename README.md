# Kavach Test Analysis Tool

A single-page, browser-only tool that builds the Kavach field-test workbook from SHM data:

- Separates each test listed in the **Test Scenario** sheet
- Renames sheets by station code
- Creates **Distance vs Speed** graphs
- Fills **Braking V&D**

**Privacy:** everything runs locally in the browser. No files are uploaded to any server.

## Inputs

| Input | Format |
|-------|--------|
| SHM data | `.xlsx` |
| Kavach SIM report | `.xls` / `.xlsx` |

## Project structure

```
kavach-test-analysis-tool/
├── public/
│   └── index.html     # the entire app (HTML + CSS + JS, no dependencies)
├── vercel.json        # static config: output dir, clean URLs, security headers
├── package.json
├── .gitignore
└── README.md
```

No build step and no npm dependencies are required.

## Deploy to Vercel

### Option A: Vercel CLI

```bash
npm i -g vercel
cd kavach-test-analysis-tool
vercel          # preview deployment
vercel --prod   # production deployment
```

On first run, accept the defaults. Vercel reads `vercel.json` and serves `public/`.

### Option B: Git + Dashboard

1. Push this folder to GitHub, GitLab or Bitbucket.
2. In Vercel, click **Add New → Project** and import the repo.
3. Leave **Framework Preset** as `Other`, with no build command and no install command. The output directory comes from `vercel.json` (`public`).
4. Click **Deploy**.

### Option C: Drag and drop

Run `vercel` from the project folder, or import the folder through the Vercel dashboard.

## Run locally

```bash
npx vercel dev
```

Or simply open `public/index.html` in a browser, or run `npx serve public`.

## Updating

Edit `public/index.html`, commit and push (Option B redeploys automatically), or run `vercel --prod` again.

## Notes

- The security headers in `vercel.json` (`X-Frame-Options: DENY`, etc.) can be removed if you need to embed the tool in an iframe.
- Large workbooks are processed in browser memory, so very large files depend on the user's device.
