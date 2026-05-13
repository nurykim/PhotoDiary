# Family Photo Diary — Setup Guide

Complete setup from scratch. Takes about 20–30 minutes the first time.
After this the app runs entirely in your browser with no server and no monthly cost.

---

## Overview of what you will do

1. Set up Google APIs (one-time, ~15 minutes)
2. Create your Spreadsheet and Drive folder (~5 minutes)
3. Fill in the config block in the HTML file (~2 minutes)
4. Put the file online — GitHub Pages or Netlify (~5 minutes)
5. Share the link with members

For multiple diaries (kids, travel, etc.) — repeat steps 2–4 with a new copy of the file.

---

## Part 1 — Google Cloud Setup (one-time)

### Step 1 — Create a Google Cloud Project

1. Go to **https://console.cloud.google.com**
2. Sign in with the Google account that **owns** the diary
   (the same account your Google Photos are stored in)
3. Click the project dropdown at the very top of the page → **New Project**
4. Name it `Family Photo Diary` → **Create**
5. Make sure the new project is selected in the top dropdown before continuing

---

### Step 2 — Enable Three APIs

1. In the left sidebar: **APIs & Services → Library**
2. Search for and **Enable** each of these, one at a time:
   - **Google Photos Library API**
   - **Google Sheets API**
   - **Google Drive API**

Each one: click the result → click **Enable** → go back to Library for the next.

---

### Step 3 — Set Up the OAuth Consent Screen

This controls who can sign in to your app.

1. Left sidebar: **APIs & Services → OAuth consent screen**
2. Choose **External** → **Create**
3. Fill in these fields:
   - **App name**: `Family Photo Diary` (members will see this name)
   - **User support email**: your Gmail address
   - **Developer contact email**: your Gmail address
4. Click **Save and Continue**
5. On the **Scopes** step — click **Save and Continue** (no changes needed)
6. On the **Test users** step:
   - Click **Add Users**
   - Add your own Gmail address
   - Add the Gmail address of every member who will view the diary
   - Click **Add** → **Save and Continue**
7. Click **Back to Dashboard**

> **About the "verified app" warning:** When anyone signs in, Google shows a screen saying
> "This app isn't verified." This is normal for any private app that hasn't gone through
> Google's verification process. Click **Advanced → Go to Family Photo Diary (unsafe)**
> to proceed. It is completely safe — "unsafe" just means Google hasn't reviewed the app,
> not that anything harmful will happen.

> **Adding members later:** Come back to this screen any time →
> Test users → Add Users. Remove access by deleting someone from the list.

---

### Step 4 — Create the OAuth Client ID

This is the key that lets the app talk to Google.

1. Left sidebar: **APIs & Services → Credentials**
2. Click **+ Create Credentials → OAuth 2.0 Client ID**
3. Application type: **Web application**
4. Name: `Photo Diary Web` (anything is fine)
5. Under **Authorised JavaScript origins** — you will add your app's URL here.
   Skip this for now and come back after Step 8 when you know your URL.
6. Click **Create**
7. A popup shows your **Client ID** — copy it now. It looks like:
   ```
   123456789012-abcdefghijklmnop.apps.googleusercontent.com
   ```
   Keep this somewhere safe. You will paste it into the HTML file.

---

## Part 2 — Create Your Spreadsheet and Drive Folder

### Step 5 — Create the Google Spreadsheet

1. Go to **https://sheets.google.com**
2. Click **+** to create a blank spreadsheet
3. Name it something like `Photo Diary Data`

The spreadsheet needs two tabs:

**Tab 1 — Members list**
- Right-click the default tab at the bottom → **Rename** → type `Members`
- In column A, add one Gmail address per row — no header needed:
  ```
  grandma@gmail.com
  cousin.jiho@gmail.com
  uncle.park@gmail.com
  ```
- To add a member later: add their Gmail in a new row
- To remove a member: delete their row
- This is your complete access control list — no other steps needed

**Tab 2 — Diary entries**
- Click **+** at the bottom to add a new tab
- Right-click it → **Rename** → type `Posts`
- In row 1, add these column headers:
  ```
  Date | Title | Caption | Media1 | Media2 | Media3
  ```
- The app writes all entries here automatically. You never need to touch this tab manually.

**Get your Spreadsheet ID:**
Look at the URL of your sheet:
```
https://docs.google.com/spreadsheets/d/  1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms  /edit
                                          ↑ this long string is your Spreadsheet ID ↑
```
Copy it.

---

### Step 6 — Create the Drive Folder

This folder stores copies of photos you add to diary entries.
Your original Google Photos are never touched.

1. Go to **https://drive.google.com**
2. Click **+ New → New folder**
3. Name it `diary-photos` (or anything you like)
4. Open the folder. Look at the URL:
   ```
   https://drive.google.com/drive/folders/  1A2B3CexampleFolderIDhere
                                             ↑ this is your Folder ID ↑
   ```
   Copy it.

> Do not share this folder with anyone. Only the owner's signed-in session accesses it.

---

## Part 3 — Configure the HTML File

### Step 7 — Fill in the Config Block

Open `photodiary.html` in any text editor (Notepad, TextEdit, VS Code, etc.)

Near the very top of the file, you will see this section:

```javascript
const DIARY_CONFIG = {
  diaryName:   "Our Family Diary",
  clientId:    "YOUR_CLIENT_ID.apps.googleusercontent.com",
  sheetId:     "YOUR_SPREADSHEET_ID",
  folderId:    "YOUR_DRIVE_FOLDER_ID",
  ownerEmail:  "you@gmail.com",
};
```

Replace each value:

| Field | What to put |
|-------|-------------|
| `diaryName` | The name shown in the app header, e.g. `"Kim Family Diary"` |
| `clientId` | Your Client ID from Step 4 |
| `sheetId` | Your Spreadsheet ID from Step 5 |
| `folderId` | Your Drive Folder ID from Step 6 |
| `ownerEmail` | Your Gmail address exactly, lowercase |

Keep the quotes. Example of a filled-in block:
```javascript
const DIARY_CONFIG = {
  diaryName:   "Kim Family Diary",
  clientId:    "123456789012-abc.apps.googleusercontent.com",
  sheetId:     "1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms",
  folderId:    "1A2B3C4D5EexampleFolderID",
  ownerEmail:  "dad@gmail.com",
};
```

Save the file.

---

## Part 4A — Put the App Online with GitHub Pages (Free, Public Repo)

Anyone can see the HTML file and its config values, but cannot access the diary content without a Google account on your member list.

### Step 8A — Create a GitHub Repository

1. Go to **https://github.com** and create a free account if you don't have one
2. Click **+** (top right) → **New repository**
3. Repository name: anything, e.g. `family-diary`
4. Leave it set to **Public**
5. Click **Create repository**

### Step 9A — Upload the HTML File

1. On your new repository page, click **uploading an existing file**
2. Drag `photodiary.html` into the upload area
3. Scroll down → click **Commit changes**

### Step 10A — Turn On GitHub Pages

1. In your repository, click **Settings** (top tab)
2. In the left sidebar, click **Pages**
3. Under **Source**: select **Deploy from a branch**
4. Under **Branch**: select **main** and **/ (root)**
5. Click **Save**
6. Wait about 2 minutes. Refresh the page.
7. A green banner appears with your app URL:
   ```
   https://yourusername.github.io/family-diary/photodiary.html
   ```
   This is the link you share with members.

### Step 11A — Add Your URL to Google Cloud

1. Go back to **Google Cloud Console → APIs & Services → Credentials**
2. Click your OAuth 2.0 Client ID to edit it
3. Under **Authorised JavaScript origins**, click **+ Add URI**
4. Add: `https://yourusername.github.io`
   (just the domain, no path, no trailing slash)
5. Click **Save**

### Step 12A — Updating the App Later

When you want to make changes to the HTML file (new diary, config update, etc.):
1. Edit the file on your computer
2. Go to your GitHub repository
3. Click on `photodiary.html`
4. Click the pencil icon (Edit) — or drag the new file to upload and replace it
5. Commit the change
6. GitHub Pages updates automatically within a minute or two

---

## Part 4B — Put the App Online with Netlify (Free, Private Repo)

The repo stays private so the HTML file is not publicly readable,
but the app URL is still accessible to anyone you share it with.

### Step 8B — Create a Private GitHub Repository

1. Go to **https://github.com** → **+** → **New repository**
2. Name it anything, e.g. `family-diary`
3. Set it to **Private**
4. Click **Create repository**
5. Upload `photodiary.html` (click **uploading an existing file** → drag file → Commit)

### Step 9B — Create a Netlify Account

1. Go to **https://netlify.com**
2. Click **Sign up** → choose **Sign up with GitHub** (easiest — links your accounts)

### Step 10B — Deploy from GitHub

1. In Netlify, click **Add new site → Import an existing project**
2. Click **Deploy with GitHub**
3. Authorize Netlify to access your GitHub account
4. Find and select your `family-diary` repository
5. Leave all settings as default — Netlify detects it's a static site
6. Click **Deploy site**
7. After about 30 seconds, Netlify gives you a URL like:
   ```
   https://random-name-abc123.netlify.app
   ```

### Step 11B — Set a Custom Subdomain (Optional)

The random name is hard to remember. You can change it:
1. In Netlify → your site → **Site configuration → Change site name**
2. Type something memorable, e.g. `kim-family-diary`
3. Your URL becomes: `https://kim-family-diary.netlify.app`

### Step 12B — Add Your URL to Google Cloud

1. Go to **Google Cloud Console → APIs & Services → Credentials**
2. Click your OAuth 2.0 Client ID
3. Under **Authorised JavaScript origins**, click **+ Add URI**
4. Add: `https://kim-family-diary.netlify.app`
   (or whatever your Netlify URL is — just the domain, no path)
5. Click **Save**

### Step 13B — Updating the App Later

When you update the HTML file:
1. Go to your GitHub repository → click `photodiary.html` → edit or replace it → Commit
2. Netlify automatically detects the change and re-deploys within about 30 seconds
3. No action needed in Netlify — it watches your GitHub repo automatically

---

## Part 5 — First Sign-in

1. Open the app URL in your browser
2. Click **Owner** tab → **Continue with Google**
3. Sign in with your owner Gmail account
4. If Google shows the "This app isn't verified" warning → **Advanced → Go to app (unsafe)**
5. The app opens showing demo entries. You are ready.

---

## How to Add a Diary Entry

1. Sign in as Owner → tap **+** (bottom right corner)
2. Choose a date, write a title and diary text
3. Add photos two ways:
   - **↑ Pick from Google Photos** — your camera roll opens. Tap photos to select them (checkmark appears). Tap **Add Selected**. The app copies them to your diary Drive folder automatically.
   - **+ Paste URL** — paste any public image or video URL. Works for GIFs, memes, anything with a direct https:// address.
4. Tap **Save Entry**

The entry appears in the grid instantly and is saved to your Google Sheet.

---

## How Members Sign In

1. Open the app URL in any browser on any device
2. Click **Member** tab → **Sign in with Google**
3. Sign in with the Gmail address the owner added
4. Google may show the "This app isn't verified" warning → **Advanced → Go to app (unsafe)**
5. The diary opens in read-only mode — tap any tile to view the full entry with photos

Members stay signed in on their device. Next visit they just tap Sign in once.

---

## Making Multiple Diaries

Each diary is a separate HTML file with its own config block, Sheet, and Drive folder.

1. Make a copy of `photodiary.html` — name it e.g. `travel-diary.html`
2. Create a new Google Spreadsheet and Drive folder for this diary (Steps 5–6)
3. Fill in the new config block at the top of the new file
4. Upload both files to the same GitHub/Netlify site
5. The URLs are:
   - `https://yoursite/photodiary.html` — kids diary
   - `https://yoursite/travel-diary.html` — travel diary
6. Each diary has its own independent member list (Members tab in its own Sheet)

You only need **one Google Cloud project** for all diaries. Same Client ID everywhere.
Just make sure all member Gmail addresses are added to the Test Users list in Step 3.

---

## Troubleshooting

**"This app isn't verified"**
Normal. Click Advanced → Go to [app name] (unsafe). Safe to proceed.

**"Access blocked: authorisation error"**
The Gmail address is not in the Test Users list in Google Cloud Console → OAuth consent screen.
Add them there, then they can try again.

**Member gets "Access denied" in the app**
Their Gmail is not in the Members sheet tab, or they signed in with a different Google account.
Check the spelling in the Members tab of your spreadsheet.

**"redirect_uri_mismatch" error on sign-in**
The URL you are opening the app from is not in Authorised JavaScript origins.
Go to Cloud Console → Credentials → your Client ID → add the domain.

**Photos not loading**
Tap the **↻** refresh button in the header. Google Photos URLs expire after ~1 hour
and are refreshed automatically on next load.

**Picker shows no photos**
Google Photos Library API may not be enabled. Check Step 2.

**Sheet not updating after manual edits**
Tap the **↻** refresh button — this re-reads the latest data from the sheet.

**Changes to the HTML file not appearing**
GitHub Pages: wait 2 minutes and hard-refresh (Ctrl+Shift+R / Cmd+Shift+R).
Netlify: wait 30 seconds and hard-refresh.

---

## Quick Reference

| What | Where to find it |
|------|-----------------|
| OAuth Client ID | Cloud Console → APIs & Services → Credentials |
| Spreadsheet ID | Middle part of the Google Sheet URL |
| Drive Folder ID | End of the Drive folder URL |
| Add/remove members | Google Sheet → Members tab (one Gmail per row) |
| Add users for sign-in | Cloud Console → OAuth consent screen → Test users |
| App URL (GitHub) | `https://yourusername.github.io/reponame/photodiary.html` |
| App URL (Netlify) | `https://yoursite.netlify.app/photodiary.html` |

---

*Setup Guide v3.0 — Family Photo Diary*
