# Footprint LCA Studio

A browser-based life cycle assessment (LCA) prototype for companies.

**Flow:** log in → choose industry and country → get an editable supply chain and process diagram → see carbon hotspots → save and compare versions → apply ranked improvement actions.

## Features

- 18 industry templates (power, solar, wind, oil and gas, construction, cement, steel, IT and data centres, electronics, automotive, chemicals, packaging, textiles, food, agriculture, logistics, general manufacturing)
- 17 country options that set the electricity grid factor
- Drag-and-drop diagram editor (add, delete, connect, rename, edit energy and emissions per step)
- Results: footprint per functional unit, hotspots, category split, measured-data share
- Compare: saved versions, and the same model across countries
- Improve: seven levers, recalculated and ranked, with one-click apply

## Important limitations

- **No backend.** Login is a demo: any valid-looking email and a 6+ character password works, and nothing is verified. Data is stored in the browser's `localStorage` only.
- **Illustrative data.** Emission factors and grid values in `index.html` are rough placeholders, not from a licensed database. Do not use results for public claims, regulatory reports or comparisons.
- **Carbon only.** CO₂e is the sole impact category.

## Dependencies

None to install. It is one static file (`index.html`) with inline CSS and JavaScript. The only external request is the Google Fonts stylesheet (Public Sans), which falls back to system fonts if unavailable.

## Run locally

Open `index.html` in a browser, or serve it:

```bash
npm start          # runs: npx serve . -l 3000  (needs Node.js 18+)
# or
python3 -m http.server 3000
```

Then open http://localhost:3000.

## Deploy on GitHub Pages

1. Create a new repository on GitHub (for example `footprint-lca-studio`).
2. Push these files:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/footprint-lca-studio.git
   git push -u origin main
   ```
3. In the repository go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. The workflow in `.github/workflows/pages.yml` runs on every push to `main`. When it finishes, the site is live at `https://<your-username>.github.io/footprint-lca-studio/`.

Other static hosts (Netlify, Vercel, Cloudflare Pages, S3) also work: publish the repository root with no build command.

## Customise the data

Everything is in `index.html`:

| What | Where |
|---|---|
| Country grid factors (g CO₂e/kWh) | constant `C` |
| Industry templates (steps, flows, default values) | constant `T`; each step is `[id, label, type, column, row, kWh per unit, kg CO₂e per unit]` |
| Dropdown grouping | constant `IG` |
| Improvement levers | array `LV` |

Footprint of a step = electricity (kWh) × grid factor ÷ 1000 + direct emissions (kg CO₂e).

## Roadmap to a production product

Move calculation to a backend (Python with Brightway or openLCA), add real authentication and a database, use licensed LCI data (ecoinvent, EF datasets, national grid data), add more impact categories, and have an LCA practitioner review the methodology. Public comparative claims require ISO 14044 critical review.

## License

MIT, see `LICENSE`.
