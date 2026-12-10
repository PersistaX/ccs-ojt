# LSPU CCS OJT Monitoring System — Version 5

Version 5 changes the deployment architecture to Google Apps Script HTML Service. The frontend and backend are served by the same Apps Script web app and communicate through `google.script.run`; the browser no longer uses cross-origin `fetch()` to Apps Script. This is intended to avoid the previous CORS/redirect `Failed to fetch` issue.

## Files
- `apps-script/Code.gs` — backend, token verification, RBAC, database setup, questionnaire, PDF upload, attendance, weekly reports, adviser assignment, monitoring, evaluation, audit log.
- `apps-script/Index.html` — user interface.
- `apps-script/Styles.html` — LSPU CCS theme (blue, maroon, orange).
- `apps-script/Client.html` — browser-side logic.
- `docs/DEPLOYMENT_GUIDE.md` — setup and deployment instructions.
- `docs/DATABASE_SCHEMA.md` — worksheets and roles.
- `docs/TEST_PLAN.md` — acceptance checklist.

## Required Script Properties
`SPREADSHEET_ID`, `UPLOAD_FOLDER_ID`, `GOOGLE_CLIENT_ID`.

## Important
This is a development starter, not an audited production system. Test with dummy data first. Have LSPU ICT/privacy personnel review access settings, privacy notice, Drive permissions, retention, backups, and security before real student data. Do not put OAuth Client Secret in source code. GitHub can retain the source backup, but the deployed app URL is the Apps Script `/exec` URL.


## Two-interface deployment (GitHub Pages + Apps Script)

This package now contains two intentionally separate interfaces:

1. **GitHub Pages public landing page** — `index.html` at the repository root. It introduces the OJT platform and routes authorized users to the Apps Script application.
2. **Apps Script application interface** — `apps-script/Index.html`, with its styling in `apps-script/Styles.html` and client logic in `apps-script/Client.html`. This is the authenticated workspace and must be deployed as a Google Apps Script Web App.

### Publish the GitHub Pages landing page
- Copy the root `index.html` and the `assets/` folder into the root of the GitHub repository.
- Open `assets/js/config.js`.
- Replace `PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE` with the deployed Apps Script Web App URL ending in `/exec`.
- Commit and push the files.
- In GitHub repository Settings → Pages, publish from the `main` branch and `/ (root)`.
- The landing page will be available at `https://persistax.github.io/ccs-ojt/`.

### Deploy the Apps Script application
- In the Apps Script project, replace `Index.html` and `Styles.html` with the versions in `apps-script/`.
- Keep `Code.gs` and `Client.html` from this package in the same Apps Script project.
- Confirm Script Properties are configured as described in `docs/DEPLOYMENT_GUIDE.md`.
- Deploy → New deployment → Web app. Select **Execute as: Me**. Choose the access setting permitted by your institution; account allowlisting and server-side token checks remain required.
- Copy the resulting `/exec` URL into `assets/js/config.js`, then republish GitHub Pages.

**Important:** The GitHub Pages landing page is public. Do not place secrets, OAuth client secrets, spreadsheet IDs, or private student data in its files. Only the public OAuth Client ID may be used by the authenticated Apps Script frontend. The landing page's `APP_URL` is a navigation destination, not an authentication control.
