# Deployment guide — Version 5

## Architecture change
This version uses Apps Script HTML Service and `google.script.run` for browser-to-server calls. Do not deploy this frontend on GitHub Pages for the current setup. GitHub may be used as a source backup only. The Apps Script `/exec` URL is the website URL. This removes the browser `fetch()` cross-origin path that produced the previous Failed to fetch issue.

## 1. Prepare Google resources
- Use the existing institutional Google Sheet; copy its ID from the URL.
- Use the existing private Drive upload folder; copy its folder ID.
- Do not make the spreadsheet or upload folder public.

## 2. Google OAuth
- Open https://console.cloud.google.com/auth/clients and select the correct project.
- Create/reuse OAuth Client ID of type Web application.
- For OAuth Audience, choose External for testing with a Gmail account. While status is Testing, add the exact test Gmail account under Test users.
- Complete Branding fields Google requires.
- Copy the Client ID only. Never place Client Secret in source code.
- When testing GIS from the Apps Script web app, if Google reports an origin error, use the exact origin shown in the error/actual deployed page. Do not assume GitHub Pages origin applies to this architecture.

## 3. Apps Script project
Create a new Apps Script project at https://script.google.com. Add files:
- Code.gs (paste apps-script/Code.gs)
- HTML file named Index (paste apps-script/Index.html)
- HTML file named Styles (paste apps-script/Styles.html)
- HTML file named Client (paste apps-script/Client.html)

In Project Settings → Script Properties, add:
- SPREADSHEET_ID = your Google Sheets ID
- UPLOAD_FOLDER_ID = your private Drive folder ID
- GOOGLE_CLIENT_ID = your OAuth Client ID

Save. Select `setupDatabase` in the function dropdown and Run; authorize the script. Confirm success. Then edit `seedInitialAdmin()` in Code.gs, replace `REPLACE_WITH_ADMIN_EMAIL` with the exact administrator Google account, save, and run it once only.

## 4. Provision records
- Verify Users has one active SYSTEM_ADMIN row for the intended admin email.
- Add Dean and coordinators to Users. Coordinator roles must have matching program_id BSIT or BSCS.
- Add Faculty advisers to both Users (FACULTY_ADVISER) and Faculty; program_id must be BSIT or BSCS.
- Add students to both Users (STUDENT) and Students with matching email and program.
- Add Companies and Supervisors as needed.
- Do not let users self-register or select their own roles.

## 5. Deploy
Deploy → New deployment → Web app. Execute as: Me. Choose the narrowest access compatible with the institution's policy and users. If external Google accounts must reach it, Anyone may be required; obtain LSPU ICT approval. The backend still validates Google ID tokens and checks Users, but public endpoint exposure needs institutional security review. Deploy and open the `/exec` URL.

## 6. Test with non-production data
Test admin login, unregistered-account denial, student profile matching, questionnaire, PDF upload, time-in/out, weekly reports, coordinator document review, adviser assignment, adviser scope, and Dean read-only access. Review execution logs and Apps Script permissions.

## 7. Before production
Replace the draft privacy notice identifier `LSPU-OJT-PRIVACY-REVIEW-REQUIRED` with the approved notice version. Confirm official required OJT hours. Define retention, backups, account deactivation, incident response, and data access procedures. Have LSPU ICT and privacy personnel review the system. This is a development starter, not an audited production system.
