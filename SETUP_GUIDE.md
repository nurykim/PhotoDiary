# Family Photo Diary — Setup Guide

Complete setup from scratch. Takes about 20–30 minutes the first time.  
After this the app runs entirely in your browser — no server, no monthly cost.

---

## What you will do

1. Set up Google APIs (one-time, ~15 minutes)
2. Create your Spreadsheet and Drive folder (~5 minutes)
3. Fill in the config block in the HTML file (~2 minutes)
4. Put the file online with Netlify (~5 minutes)
5. Share the link with members

---

## Part 1 — Google Cloud Setup (one-time)

### Step 1 — Create a Google Cloud Project

1. Go to **https://console.cloud.google.com**
2. Sign in with the Google account that will **own** the diary
3. Click the **project dropdown** at the very top of the page → **New Project**
4. Give it a name like `Family Photo Diary` → **Create**
5. After it's created, click the project dropdown again and **select your new project** — make sure it shows in the top bar before continuing

---

### Step 2 — Enable APIs

1. In the left sidebar, click **☰ (hamburger menu)** → **APIs & Services** → **Library**  
   *(If you don't see it, click **View all products** and scroll down to find the APIs & Services section)*
2. Search for and **Enable** each of these — one at a time:
   - **Google Photos Picker API** ← must be the *Picker* API, not the old Library API
   - **Google Sheets API**
   - **Google Drive API**

   For each: type the name in the search box → click the correct result → click **Enable** → use the back button to go back to Library for the next one.

> ⚠️ Do **not** enable "Google Photos Library API" — that API was shut down in March 2025.

---

### Step 3 — Set Up the Google Auth Platform

Google renamed the old "OAuth consent screen" to **Google Auth Platform** in 2025. It now has separate tabs for Branding, Audience, and Data Access.

1. In the left sidebar: **☰ → APIs & Services → OAuth consent screen**  
   This redirects you to the **Google Auth Platform** page.

2. If you see **"Google Auth Platform not configured yet"** → click **Get Started** and fill in the wizard:

   - **App name**: `Family Photo Diary`
   - **User support email**: your Gmail address
   - Click **Next**
   - **Audience**: select **External** → click **Next**
   - **Contact email**: your Gmail address → click **Next**
   - Check the box to agree to the Google API Services User Data Policy → **Continue** → **Create**

3. You are now inside the Google Auth Platform. In the **left sidebar** you'll see: **Branding**, **Audience**, **Data Access**, **Clients**.

4. Click **Audience** in the left sidebar:
   - Your app status shows **Testing** — leave it as Testing
   - Scroll down to **Test users** → click **Add users**
   - Add your own Gmail address
   - Add every family member's Gmail who will view the diary
   - Click **Add**

> **"This app isn't verified"** — everyone sees this warning when signing in. It is completely normal for private apps that haven't gone through Google's public review process. Click **Advanced → Go to Family Photo Diary (unsafe)**. It is safe.

> **Adding members later:** Cloud Console → Google Auth Platform → **Audience** → Test users → Add users.

---

### Step 4 — Create the OAuth Client ID

1. In the Google Auth Platform left sidebar, click **Clients**
2. Click **+ Create client**
3. **Application type**: Web application
4. **Name**: `Photo Diary Web`
5. Leave **Authorised JavaScript origins** empty for now — you'll add your URL after deploying
6. Click **Create**
7. Copy your **Client ID** from the popup — it looks like:
   ```
   123456789012-abcdefghijklmnop.apps.googleusercontent.com
   ```

---

## Part 2 — Create Your Spreadsheet and Drive Folder

### Step 5 — Create the Google Spreadsheet

1. Go to **https://sheets.google.com** → click **+** for a blank spreadsheet
2. Name it `Photo Diary Data`

It needs two tabs:

**Tab 1 — Members**
- Right-click the default tab at the bottom → **Rename** → type `Members`
- In column A, add one Gmail address per row (no header):
  ```
  grandma@gmail.com
  cousin@gmail.com
  ```
- This controls who can view the diary. Add or remove rows to manage access.

**Tab 2 — Posts**
- Click **+** at the bottom → rename it `Posts`
- In row 1, add these column headers:
  ```
  Date    Title    Caption    Media1    Media2    Media3
  ```
- The app manages this tab automatically. Don't edit it manually.

**Get your Spreadsheet ID** from the URL:
```
https://docs.google.com/spreadsheets/d/  1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms  /edit
                                          ↑ this is your Spreadsheet ID ↑
```

**Share the spreadsheet — required for members to sign in:**
1. Click **Share** (top right corner of the spreadsheet)
2. Under **General access**, change **Restricted** to **Anyone with the link**
3. Make sure the role is **Viewer** (not Editor)
4. Click **Done**

> Members use their own Google login to read the member list when signing in. If the spreadsheet is private (Restricted), the app cannot read the list at all and every member gets "Access denied" — even if their Gmail is correctly added. Setting it to "Anyone with the link — Viewer" fixes this. The spreadsheet link is never shared publicly; it is only used internally by the app.

---

### Step 6 — Create the Drive Folder

Photos picked from Google Photos get copied here. Your original Google Photos are never modified.

1. Go to **https://drive.google.com** → **+ New → New folder**
2. Name it `diary-photos`
3. Open the folder and get your **Folder ID** from the URL:
   ```
   https://drive.google.com/drive/folders/  1A2B3CexampleFolderIDhere
                                             ↑ this is your Folder ID ↑
   ```

---

## Part 3 — Configure the HTML File

### Step 7 — Fill in the Config Block

Open `photodiary.html` in any text editor (Notepad, TextEdit, VS Code, etc.)

Near the very top, find this block:

```javascript
const DIARY_CONFIG = {
  diaryName:   "Our Family Diary",
  clientId:    "YOUR_CLIENT_ID.apps.googleusercontent.com",
  sheetId:     "YOUR_SPREADSHEET_ID",
  folderId:    "YOUR_DRIVE_FOLDER_ID",
  ownerEmail:  "you@gmail.com",
};
```

Replace each placeholder:

| Field | What to put |
|-------|-------------|
| `diaryName` | Name shown in the app header, e.g. `"Kim Family Diary"` |
| `clientId` | Your Client ID from Step 4 |
| `sheetId` | Your Spreadsheet ID from Step 5 |
| `folderId` | Your Drive Folder ID from Step 6 |
| `ownerEmail` | Your Gmail address, lowercase, exactly as typed |

Keep the quotes. Save the file.

---

## Part 4 — Deploy with Netlify

### Step 8 — Create a Private GitHub Repository

1. Go to **https://github.com** — create a free account if needed
2. Click **+** (top right) → **New repository**
3. Name it `family-diary`, set to **Private** → **Create repository**
4. On the next screen, click **uploading an existing file**
5. Drag `photodiary.html` into the upload area → click **Commit changes**

---

### Step 9 — Deploy on Netlify

1. Go to **https://app.netlify.com** — sign up or log in  
   *(Choose **Sign up with GitHub** for the easiest setup)*
2. On your dashboard, click **Add new project**  
   *(On some accounts this still says "Add new site" — same thing)*
3. Click **Import an existing project**
4. Click **GitHub** (or **Deploy with GitHub**)
5. Authorize Netlify to access your GitHub if prompted
6. Find and select your `family-diary` repository
7. Leave all settings as default — no build command needed for a plain HTML file
8. Click **Deploy site**
9. Wait about 30 seconds — Netlify gives you a URL like:
   ```
   https://random-name-abc123.netlify.app
   ```

---

### Step 10 — Set a Memorable URL (Optional)

1. In Netlify, go to your site and click **Site settings** in the left sidebar
2. Under **Site information**, click **Change site name**
3. Type something memorable like `kim-family-diary`
4. Click **Save** → your URL becomes `https://kim-family-diary.netlify.app`

---

### Step 11 — Add Your URL to Google Cloud

Required for sign-in to work.

1. **Cloud Console → ☰ → APIs & Services → Credentials**
2. Click your **OAuth 2.0 Client ID** to open it
3. Under **Authorised JavaScript origins** → click **+ Add URI**
4. Enter your Netlify domain:
   ```
   https://kim-family-diary.netlify.app
   ```
   (just the domain — no `/photodiary.html`, no trailing slash)
5. Click **Save**

> Changes here can take a few minutes to take effect. If sign-in fails right after saving, wait 5 minutes and try again.

---

### Step 12 — Updating the App Later

When you get a new version of `photodiary.html`:

1. Go to your GitHub repository → click `photodiary.html`
2. Click the **pencil icon** (Edit file) → then drag or paste the new file content → **Commit changes**
3. Netlify re-deploys automatically within ~30 seconds
4. Hard-refresh your browser: **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac)

---

## Part 5 — First Sign-in

1. Open your app URL in a browser
2. Click **Owner** tab → **Continue with Google**
3. Sign in with the Gmail address you set as `ownerEmail`
4. If Google shows **"This app isn't verified"** → click **Advanced** → **Go to Family Photo Diary (unsafe)**
5. The app opens with demo entries. You are ready.

---

## How to Use the App

### Adding an Entry (Owner only)

1. Tap **+** in the bottom-right corner
2. Set a date, title, and diary text
3. Add photos:
   - **↑ Pick from Google Photos** — a Google Photos window opens in a popup. Select photos and click **Done** in that window. The app detects your selection automatically and copies each photo to your Drive folder — you'll see the progress count update. When it says "X photos ready", click **Add to Entry**.
   - **+ Paste URL** — paste any public image or video URL
4. Tap **Save Entry**

> The Google Photos popup cannot be closed automatically by the app due to browser security rules. Close it yourself after clicking Done — the app will still detect your selection.

### Editing or Deleting an Entry (Owner only)

1. Tap any entry tile to open the viewer
2. Tap the **⋮ three-dots button** in the top-right of the viewer (next to the × close button)
3. Choose **Edit** or **Delete**

### Viewing Entries (All members)

- Tap any tile to open the full viewer
- Use **‹ ›** arrows to browse multiple photos in one entry
- Members see read-only mode — no + button, no ⋮ menu

### Managing Members

- **Add someone**: add their Gmail to a new row in the `Members` tab of your spreadsheet, and add them to **Google Auth Platform → Audience → Test users** in Cloud Console
- **Remove someone**: delete their row from the Members tab, and remove them from Test users

---

## How Photo Storage Works

When you pick photos from Google Photos:

1. The Google Photos Picker opens in a popup
2. You select photos and click Done
3. The app detects your selection every 2 seconds automatically
4. Each photo is fetched using your login and uploaded to your Drive diary folder
5. The Drive file ID is saved in your Sheet — photos live in Drive permanently
6. Your original Google Photos are never touched

Photos display using Drive thumbnail URLs — they work on any device, don't expire, and don't require the viewer to log in to Google.

---

## Troubleshooting

**"This app isn't verified"**  
Normal. Click Advanced → Go to [app name] (unsafe). Safe to proceed.

**"Access blocked: authorisation error" on sign-in**  
The Gmail is not in Test users. Go to Cloud Console → Google Auth Platform → Audience → Test users → Add users.

**Member gets "Access denied" inside the app**  
Two possible causes:
- Their Gmail is not in the `Members` tab of the spreadsheet, or there's a spelling difference — the error message now shows which email was checked
- The spreadsheet is not shared publicly — go to Google Sheets → Share → General access → **Anyone with the link → Viewer**. Without this, the app cannot read the member list at all

**"redirect_uri_mismatch" error**  
Your app URL is not in Authorised JavaScript origins. Cloud Console → APIs & Services → Credentials → your Client ID → add your Netlify domain.

**Sign-in button does nothing / page title shows "Moments, preserved."**  
The `clientId` in the config block is still a placeholder (`YOUR_CLIENT_ID`). Open the HTML file in a text editor and fill in your real credentials.

**Google Photos popup opens but nothing happens after clicking Done**  
Wait up to 10 seconds — the app polls every 2 seconds. Don't close the diary dialog while waiting. If nothing happens after 30 seconds, close the picker dialog and try again.

**Photos going to Drive root instead of your diary folder**  
Check that `folderId` in the config block matches the ID in your Drive folder URL.

**Delete leaves ghost rows in the Sheet**  
Open the Sheet directly, select all rows below your last real entry, and delete them. This only happens with data written before the current app version.

**App not updating after Netlify deploy**  
Wait 30 seconds, then hard-refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac).

---

## Making Multiple Diaries

Each diary is a separate HTML file with its own config, Sheet, and Drive folder.

1. Copy `photodiary.html` → rename it e.g. `travel-diary.html`
2. Create a new Sheet and Drive folder (repeat Steps 5–6)
3. Fill in the new `DIARY_CONFIG` block at the top with the new IDs
4. Upload both files to the same GitHub repo → Netlify deploys both
5. URLs:
   - `https://yoursite.netlify.app/photodiary.html`
   - `https://yoursite.netlify.app/travel-diary.html`

One Google Cloud project covers all diaries. Add all member Gmails to Test users.

---

## Quick Reference

| What | Where |
|------|-------|
| OAuth Client ID | Cloud Console → APIs & Services → Credentials |
| Google Auth Platform | Cloud Console → APIs & Services → OAuth consent screen |
| Add test users | Google Auth Platform → Audience → Test users |
| Spreadsheet ID | Middle of the Google Sheet URL |
| Drive Folder ID | End of the Drive folder URL |
| Add/remove diary viewers | Google Sheet → Members tab |
| Change Netlify site name | Netlify → Site settings → Site information → Change site name |
| App URL | `https://yoursite.netlify.app/photodiary.html` |

---

*Setup Guide v4.1 — Family Photo Diary*  
*Updated May 2026 — Google Auth Platform UI, Google Photos Picker API, current Netlify project UI*
