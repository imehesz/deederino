# Clay County, FL — Tax Deed GIS Screener

A single-page, static web application for early screening of Clay County, Florida tax deed parcels with live **FEMA NFHL Flood Zone** and **USFWS National Wetlands Inventory (NWI)** GIS overlays, client-side geocoding, local notes, and CSV import/export.

## What's Included

* `index.html` — Standalone app (all CSS and JS inline; all CDN dependencies loaded over HTTPS with no build step or local asset dependencies).
* Preloaded upcoming parcels sourced from official *Clay Today* legal notices (Jan 13, 2027 and Feb 17, 2027 sales), plus one partial Jan 13 listing flagged for verification on Landmark.
* Live ArcGIS REST overlays for FEMA Flood Zones (`NFHL/MapServer`) and USFWS Wetlands (`Wetlands/MapServer`) with opacity sliders and color legends.
* Click-to-inspect and per-parcel `identify` checks with graceful fallback to manual verification links.
* 3-tier client-side geocoder: **US Census Geocoder (JSONP)** → **Esri ArcGIS World Geocoder** → **OpenStreetMap Nominatim**.
* Browser-local persistence (`localStorage`) for edits, notes, and imported CSV rows.

## Deploy to GitHub Pages

1. **Create a repository** on [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnew) (e.g., `clay-tax-deed-screener`). Public repositories support GitHub Pages on the free plan.
2. **Upload files:** Open the new repository → click **Add file** → **Upload files** → drag in `index.html` and `README.md` → click **Commit changes**.
3. **Enable GitHub Pages:**
   * Go to **Settings** → **Pages** (in the left sidebar).
   * Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
   * Select **Branch: `main`** and folder **`/ (root)`**, then click **Save**.
4. **Open your live site:** After 1–2 minutes, GitHub will publish your site at: `https://<your-username>.github.io/<repo-name>/`

### Optional: Custom Updates via Git

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
git add index.html README.md
git commit -m "Update Clay County Tax Deed GIS Screener"
git push
```

## Official Verification Resources

* **Clay County RealAuction:** https://clay.realtaxdeed.com
* **Clay County Clerk Tax Deeds (Landmark):** https://landmark.clayclerk.com/TaxDeed
* **Clay County GIS Maps:** https://www.claycountygov.com/community/maps-and-map-data
* **FEMA Flood Map Service Center:** https://msc.fema.gov/portal/home
* **Clerk Tax Deed Office:** 904-529-4221

## Disclaimer

This tool is for **early screening only**. Flood zones, wetlands, geocoded coordinates, opening bids, legal descriptions, and auction schedules must be independently verified against official FEMA, USFWS, Clay County Clerk, and Clay County GIS records before bidding.