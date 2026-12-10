# Home Manager: Phase 0 + 1

```
home-manager/
  apps-script/Code.gs      JSON API (paste into the Sheet's Apps Script project)
  pwa/                     installable web app (host these 4 files)
    index.html, manifest.webmanifest, sw.js, icon.svg
```

## 1. Back end (about 5 minutes)
1. Create a new Google Sheet. Open Extensions > Apps Script.
2. Replace the default code with `Code.gs`.
3. Select `setup` in the function dropdown and click Run. Authorize when asked.
4. Open View > Logs (or Executions) and copy the **API key** it prints.
5. Deploy > New deployment > type **Web app**. Execute as **Me**, Who has access **Anyone**. Copy the **Web app URL**.

Setup creates all tabs for the full data model (Shopping, Expenses, Bills, Budgets, Recurring, People, Catalog). Phase 1 uses Shopping and Expenses.

## 2. Front end
Host the `pwa` folder on any static host that serves HTTPS:
- **GitHub Pages:** push the folder to a repo, enable Pages.
- **Netlify:** drag and drop the folder at app.netlify.com/drop.
- **Firebase Hosting:** `firebase init hosting`, then `firebase deploy`.

## 3. First run
Open the hosted URL on your phone. In Settings paste the Web app URL and API key, then Save.
Install it: Chrome > menu > Add to Home screen (iPhone: Share > Add to Home Screen).

## Notes
- The API key is the access control for now. Anyone who has both the URL and key can use the data, so share them only with family. Google sign-in with per-user roles comes in Phase 6.
- Changed `Code.gs` later? Deploy > Manage deployments > Edit > New version, so the same URL serves the update.
- Phone cache: the app stores a copy of your list so it opens instantly. Full offline editing is planned for Phase 7.
- Hindi/regional item names work fine. Amounts are in rupees; change `money()` in `index.html` for another currency.

## Phase 3: barcode scanning (update steps)
1. Replace the code in Apps Script with the new `Code.gs`, save, select `setup` and click **Run** once. Google will ask for a new permission (connect to an external service, for Open Food Facts). Approve it.
2. Deploy > Manage deployments > Edit > **New version** > Deploy.
3. On GitHub, upload the new `index.html` and `sw.js` (same names, replace the old ones), then commit.
4. Close the app fully and reopen it. Tap the camera button at the top.

Existing sheets are upgraded automatically (a Barcode column is added to Shopping; Catalog and PriceHistory are filled as you scan).

Modes: **Add to list** for scanning empty packs at home, **At the store** to log what you buy. Prices are never in barcodes, so the app uses your last paid price and asks you to confirm it.

## Phase 4: photo scanning of bills and price tags (free, using Google Gemini)
1. Go to aistudio.google.com/apikey, sign in with your Google account and click **Create API key**. The free tier needs no card.
2. In Apps Script: Project Settings (gear) > Script Properties > Add property. Name `GEMINI_KEY`, value = your key. Save. Never paste it into the code or the app.
3. Replace `Code.gs`, save, then Deploy > Manage deployments > Edit > **New version**.
4. Upload the new `index.html` and `sw.js` to GitHub, then close and reopen the app.
5. Tap the receipt button (top right), choose bill or price tag, and take a photo. Always review the table before saving.

Notes:
- On Google's free tier, the content you send may be used to improve Google products. Skip photos you would not want that for, or switch your Google project to the paid tier (then it is not used).
- Free tier has daily request limits. If you hit them, the app says so; try again later.
- If Google retires the default model, set a Script Property `GEMINI_MODEL` to the current Flash or Flash-Lite model name from ai.google.dev.
- Optional: set `ANTHROPIC_KEY` instead to use the paid Claude API. If both keys exist, Gemini is used.

## Saved bills (items by category, original photo)
Scanned bills and amounts you type in are now saved as a bill. In Expenses, a bill shows as one row; tap it to see every item grouped by category with subtotals.
To also keep the **photo** of a scanned bill (in a "Home Manager Receipts" folder in your Drive):
1. In Apps Script, open `appsscript.json` and make sure `oauthScopes` contains all three:
   `https://www.googleapis.com/auth/spreadsheets`, `https://www.googleapis.com/auth/script.external_request`, `https://www.googleapis.com/auth/drive.file`
2. Run `testDrive` once from the editor and approve the new permission.
3. Deploy > Manage deployments > Edit > **New version**.
Without step 1 to 3 the bill details are still saved, only the photo link is missing.

## Phase 2: bills, budgets and reminders
1. Replace `Code.gs`, save. In `appsscript.json` add two permissions to `oauthScopes` (keep the existing ones):
   `https://www.googleapis.com/auth/script.send_mail` and `https://www.googleapis.com/auth/script.scriptapp`
2. Run `authorizeReminders` once from the editor and approve the permissions.
3. Deploy > Manage deployments > Edit > **New version**.
4. Upload the new `index.html` and `sw.js` to GitHub.
5. In the app: Settings > **Turn on daily reminders**, then **Send a test email now**.

## Phase 2 (finished): repeating items and lending
- Planner tab > **Repeats**: items added to your shopping list automatically on their date (weekly, every 2 weeks, monthly or custom days). They are added when you open the app, and also by the daily 8 AM trigger if reminders are on.
- Planner tab > **Lending**: who owes you and whom you owe, with part payments.
- Replace `Code.gs` and deploy a **New version**; upload `index.html` and `sw.js` to GitHub.
