# clinical_pipeline_tracker

Single static page that pulls **active interventional studies** for a watchlist of sponsors
live from the ClinicalTrials.gov API v2 (`https://clinicaltrials.gov/api/v2/studies`, CORS open, no key).

- **Pipeline** tab: assets (drug/biological interventions) × Phase 1–4, chips = condition (count), click → registry.
- **Catalysts** tab: upcoming primary completion dates, bucketed Next 30 / 31–180 / 180+ days. HIGH = Ph3, MEDIUM = Ph2.
- **Watchlist** tab: `TICKER | Name | lead sponsor query`, saved in browser localStorage.

Data source / timestamp: every load fetches fresh from ClinicalTrials.gov; the header shows fetch time,
each catalyst row shows the registry's last-update date. Nothing is stored on disk.

Run: `python3 -m http.server 8790` in this folder (or preview config `clinical-pipeline-tracker`), open http://localhost:8790.
