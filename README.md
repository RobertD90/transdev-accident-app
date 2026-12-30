# Transdev Accident Report V3 — alignment and online-save build

## What changed
- Corrected the PDF text baseline so text is vertically centered inside each extracted PDF widget rectangle instead of sitting against the lower edge.
- Fixed the 37 page-1 checklist rows that were incorrectly sharing one data key. Each checklist row now saves and exports independently.
- Kept the original 22-page PDF, shared fields, drawings on pages 11 and 13, photo appendix, local draft storage, PDF export and ZIP export.
- Added **Save & submit online**. It generates the PDF, uploads it and each original photo to private R2 storage, then marks the report complete in D1.
- Added an online reports list on Review & Export. Authorized supervisors can download completed PDFs.
- Kept **Save draft on this device** separate. It is still a local IndexedDB draft, not a shared online draft.

## Important deployment requirement
This ZIP contains both the static app and a Cloudflare Worker API. The online save feature will NOT work until the Worker is deployed and configured. Do not treat this as deployed or production-approved.

### 1. Create Cloudflare resources
1. Create a private R2 bucket, e.g. `transdev-accident-reports`.
2. Create a D1 database, e.g. `transdev-accident-reports`.
3. Run `schema.sql` against that D1 database.
4. Deploy `worker.js` as a Worker.
5. Add Worker bindings:
   - R2 bucket binding: `BUCKET` → your private bucket.
   - D1 database binding: `DB` → your D1 database.
6. Add Worker variables:
   - `ACCESS_TEAM_DOMAIN` = your Cloudflare Access team hostname, e.g. `yourteam.cloudflareaccess.com` (no https://).
   - `ACCESS_AUD` = the Application Audience (AUD) tag for the Cloudflare Access application protecting this app/API.
7. Route the Worker on the same hostname as the static app for `/api/*`. The frontend calls relative `/api/...` paths.

### 2. Protect the application
- Put the app hostname behind Cloudflare Access.
- Limit the Access policy to the approved Transdev supervisor/management group. Anyone admitted by that policy can see and download all completed reports in this app; configure the policy accordingly.
- The Worker independently validates the Cloudflare Access JWT signature, issuer, expiry and audience before serving any API request.
- Keep the R2 bucket private. Do not enable public `r2.dev` access.
- Use company-approved account ownership, backups, retention and audit requirements. Obtain Transdev IT/security approval before uploading real accident records, employee information or photos.

### 3. Static app hosting
Upload `index.html`, `app.js`, `fields.json`, `diagram-11.png`, `diagram-13.png` and `transdev-original-22-page-form.pdf` together to the same static site root. Keep the Worker API routed on that same hostname under `/api/*`.

## Testing checklist
1. Use dummy information only.
2. Fill in operator name and incident date; confirm they populate every repeated field.
3. Complete multiple page-1 checklist rows independently and export.
4. Inspect text alignment on every page in the exported PDF, especially long fields and the two diagram pages.
5. Add several test photos; confirm they appear in the PDF appendix and are uploaded as original photo objects.
6. Click **Save & submit online** and confirm the online report appears in Review & Export.
7. Open the app in a second authorized browser/device and download the same PDF.
8. Test interrupted uploads and confirm incomplete reports do not appear in the completed list.

## Known limitations
- This is a deployment-ready implementation package, not a deployed service. Cloudflare resource creation, bindings, Access policy, DNS/route and company approval must be completed in the Cloudflare account.
- The field map contains 569 field placements and inferred labels. The coordinate adjustment is based on the sample exported PDF showing text sitting low in its boxes. A page-by-page print review is still required; do not assume every field is certified correct.
- The PDF export uses Helvetica and may require shorter text in narrow boxes.
- Online report metadata is visible to all users admitted by the configured Cloudflare Access policy. Restrict that policy to the intended group.
- Local draft saving remains device/browser-specific. Online submission stores a completed PDF and original photos; it is not a shared in-progress draft editor.
- Photo uploads are sent one at a time to avoid large combined request bodies. Cloudflare plan request-size limits still apply to individual files.
- The application and storage design need Transdev IT/security approval before production use.
