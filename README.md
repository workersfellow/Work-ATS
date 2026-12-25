# Work! ATS — GitHub Pages edition

A static website with the original Work! logo, Google Sheets source screening, and the previous local ATS dashboard. No build step, database, API keys or candidate data are included. The primary page performs screening inside the browser and keeps live spreadsheet candidate records in memory only. The separate ATS workspace stores its own manually added data in local browser storage and is not synchronized with the sheet.

## Publish
1. Create a new GitHub repository (for example, `work-ats`).
2. Upload all the extracted files, preserving the directory structure. Commit to `main`. Do not upload spreadsheets, candidate CVs or secrets.
3. Repository Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Open the Pages URL returned by GitHub.

## Connect a private Google Sheet (one-time Google setup)
1. In Google Cloud Console create/select a project. Enable Google Sheets API.
2. Set up Google Auth Platform consent. Choose the appropriate audience. For testing an external app add the intended Google accounts as test users if required; public use may require Google's verification.
3. Create an OAuth client of type **Web application**. In Authorized JavaScript origins enter the exact Pages origin (e.g. `https://nithanuraini.github.io`, without the repo path). For a local test add `http://localhost:8000`.
4. Copy the OAuth Client ID (ends in `.apps.googleusercontent.com`) into **Google connection settings**. Do NOT provide a client secret.
5. In the site paste a Sheets URL, enter the tab name, click Connect & load candidates and sign in using a Google account that has permission to the spreadsheet. The website requests the read-only Sheets scope and retrieves only recognized recruiting columns. The Google token and source data are never saved in localStorage or sent to GitHub.
6. For Work! Talent Pool (Responses), use the existing Talent Pool tab. The original bilingual form headers are recognized. The repository deliberately does not contain the private spreadsheet's URL.

If OAuth is not configured, try the fictional demo or import a CSV downloaded directly from your own Google Sheets. Do not publish the source sheet to the web.

## Screening
Enter a vacancy title and one qualification per line. Each line is required unless prefixed with Optional:. Use pipe-separated aliases (any one is sufficient).
Example:
```
Skills: Microsoft Excel | Spreadsheet
Languages: Mandarin | Chinese
Experience: 1
Optional: Education: S1 | Bachelor
```
Supported prefixes: Skills, Tools, Languages, Education, Major, Experience, Work, Vacancy, CV. A line without a prefix searches the job-related profile and any CV Text column. Experience is a minimum in years and only explicit numeric durations are interpreted. CV: requires a sheet column named CV Text or Resume Text; linked PDFs/DOCX are not automatically parsed. If a candidate's consent is unclear the record is not matched. All matching is keyword-based and requires manual review, not automatic rejection.

After clicking Submit & start screening, inspect matching evidence and manually set review decisions. Export results as CSV for your records. Disconnect to clear the private session. Reloading or closing the screening page also clears it. The prior dashboard remains available via ATS workspace.

## Testing
Run `node tests.js` to check qualification parsing, matching, consent, CSV importing, and header handling. For a local HTTP preview run `python3 -m http.server 8000` from this directory.
Real OAuth was not exercised in the build environment; test with your own account and a small authorized test sheet first.
