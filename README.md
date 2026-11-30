# TruthScan — Science Fair starter

This is a starter project for a responsive Web App and an Android wrapper.

## Run the Web App locally
1. Install Node.js (LTS).
2. Open a terminal in this folder.
3. Run `npm install`
4. Run `npm start`
5. Open `http://localhost:3000`

The interface supports text, public URLs, age-group selection, and Arabic/English/French UI. The server can query the Google Fact Check Tools API when configured.

## Enable live fact-check lookup
1. Create/configure a Google Cloud project and enable the Fact Check Tools API.
2. Create an API key.
3. Set the environment variable `GOOGLE_FACTCHECK_API_KEY` before running the server.

Do not publish the API key in frontend code or commit it to a public repository.

## Important accuracy limits
- This starter intentionally does **not** invent a percentage.
- Search results are evidence to inspect, not automatic proof that a claim is true or false.
- A trustworthy scoring/classification system needs a documented rubric, source-quality checks, handling of conflicting reviews, and testing against a labelled dataset.
- URL extraction from social platforms is restricted on many sites. This starter asks users to paste the claim when a URL cannot be read.
- Image OCR and video speech-to-text are not yet connected. The interface accepts a file, but automatic file analysis needs OCR/transcription services before it can make claims about the content.
- Age selection changes the intended explanation style; do not collect a child's exact birth date or personal details.

## Android build
This project is designed to be wrapped with Capacitor after the web app is deployed:
1. Replace `https://YOUR-WEB-APP-URL` in `capacitor.config.json` with your deployed HTTPS URL.
2. Run `npm install @capacitor/core @capacitor/cli @capacitor/android`
3. Run `npx cap add android`
4. Run `npx cap sync android`
5. Run `npx cap open android`
6. In Android Studio, build an APK for testing.

For a final Science Fair demo, deploy the Web App first, then point the Android wrapper at that same HTTPS app.

## Temporary name
"TruthScan" is a placeholder. The app name, colors, and icon can be changed later.
