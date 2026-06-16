# VivaTech 2026 — Sessions, Speakers & Exhibitors

A single-file, offline-capable web app to browse the **VivaTech 2026** programme.

👉 **Open `index.html`** in any browser (no install, no build step).

## Features
- **Sessions** (1,248): stage + company-stand sessions, with date, 24h time, location, category, description and full speaker list. Filters by stage/stand, day, time-slot, location and category.
- **Speakers** (2,423): clickable profile cards with photo, title, company, inferred nationality, *About Me* bio and *Hear My Insights* (their sessions).
- **Exhibitors** (3,105): clickable cards with country / category / sector / theme filters and a live dashboard.
- **Plan**: interactive schematic of Hall 7.3 with search by stand name, number or zone, cross-linked to exhibitors.

Everything runs client-side from data embedded in the HTML — it works offline (photos load from the web when online).

## Hosting (free public URL via GitHub Pages)
After pushing this repo to GitHub:
1. Repo → **Settings** → **Pages**
2. **Source**: *Deploy from a branch* → Branch **main** / **/(root)** → **Save**
3. Your app goes live at `https://<your-username>.github.io/<repo-name>/`

## Data
Programme data compiled from public VivaTech 2026 pages. Maintained by Justn.
