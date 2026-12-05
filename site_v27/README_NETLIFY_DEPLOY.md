# PHANG Unified Portal V2.7 — Static Website Package

## Deployment Instructions (Netlify Drop)
1. Open https://app.netlify.com/drop (or your existing Netlify site's Deploys tab).
2. Drag and drop `PHANG_Unified_Portal_V2.7_Website.zip` directly into the deploy zone.
3. Root `index.html` is at the top level of the ZIP archive so clean URLs (`/`), `/institutions/`, `/oversight/`, `/forensic-tech/`, `/assets/`, and `/downloads/` resolve immediately without nested wrapper folders.

## Included Canonical Components
- `index.html`: 14-Tab PHANG Master Evidence & Statutory Portal (Version 2.7)
- `institutions/index.html`: 39-Tab EPSTEIN Institutions & People Portal (13 Entities x 3 Tracks)
- `oversight/index.html`: PHANG Oversight, Impeachment & Court Filings Suite
- `forensic-tech/index.html`: Master TECH Workflow & Forensic Definitions Portal (143 Entries)
- `assets/*.html`: 6 Self-Contained Text-Native HTML Visual Masters (Charts 01, 02, 03, 07, 08A, 08B)
- `downloads/*.xlsx`: Standalone Styled Excel Workbooks (`PHANG_Evidence_LATEST.xlsx` & `Master_TECH_Definitions_LATEST.xlsx`)
- `SHA256_MANIFEST.txt`: Cryptographic integrity manifest for all packaged assets
