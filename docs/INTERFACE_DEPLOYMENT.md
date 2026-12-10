# Dual-interface deployment checklist

## Interface map

| File | Purpose | Hosting |
|---|---|---|
| `/index.html` | Public introduction / landing page | GitHub Pages root |
| `/assets/css/landing.css` | Landing page styles | GitHub Pages |
| `/assets/js/config.js` | Apps Script Web App destination | GitHub Pages |
| `/apps-script/Index.html` | Authenticated application shell | Apps Script HTML Service |
| `/apps-script/Styles.html` | Application interface styling | Apps Script HTML Service |
| `/apps-script/Client.html` | Browser-side application logic | Apps Script HTML Service |
| `/apps-script/Code.gs` | Server-side application logic | Apps Script |

## Publish order

1. Deploy the Apps Script Web App first and copy its `/exec` URL.
2. Set `APP_URL` in `assets/js/config.js`.
3. Publish the repository root through GitHub Pages.
4. Open the GitHub Pages URL and test all three portal links.
5. Test sign-in with an authorized Google account and verify that an unregistered account is rejected.

## Brand asset

The circular LSPU/CCS mark in these templates is a typographic placeholder, not an official university seal. Replace it with an approved official LSPU/CCS logo if authorized. Keep the logo's proportions and do not distort it.

## Important scope note

This update designs the two interfaces and their navigation/visual presentation. It does not independently complete missing backend workflows or add server-side capabilities. Review `docs/TEST_PLAN.md` and test each role and action before operational use.
