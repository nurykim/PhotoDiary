# Family Photo Diary

A private, read-only photo diary you host yourself — no subscription, no ads, no social feed.
Share curated memories with family using nothing but a single HTML file, Google Photos, and a spreadsheet.

---

## What it is

Family Photo Diary is a lightweight web app that lets you post photo diary entries from your Google Photos library and share them privately with specific people — grandparents, cousins, close friends — who can view but never edit, comment, or interact beyond reading.

Think of it as a personal Instagram with no public feed, no algorithm, and no strangers.

---

## How it works

- The app is a **single HTML file** you host for free on GitHub Pages or Netlify
- Photos live in your **Google Photos** library and a designated **Google Drive** folder — nothing is uploaded to any third-party server
- Diary entries (date, title, caption, photo list) are stored in a **Google Sheet** you own
- Access is controlled by a member list — a simple column of Gmail addresses in the same spreadsheet
- Everything runs in the browser — no backend, no database, no monthly cost

---

## Features

- 📷 Monthly tile grid — photos grouped by month, clean and minimal
- 🔍 Fullscreen viewer — tap any entry to see all its photos, swipe or use arrow keys to navigate
- ✍️ Diary text — each entry has a title and a caption with no character limit
- 📱 Mobile-first — works on any phone, tablet, or desktop browser
- 🌙 Dark / light mode — owner sets the theme, members see the same
- 🔒 Google sign-in — members authenticate with their Google account, verified against your list
- 👁️ Read-only for members — no like, comment, edit, or share controls exist for members
- ♾️ Any image source — pick from your camera roll, or paste any public URL including GIFs
- 🔄 Lazy loading — first 100 entries load immediately, older ones load on demand

---

## Who can access what

| | Owner | Member | Stranger |
|---|---|---|---|
| View diary | ✅ | ✅ | ❌ |
| Add / edit / delete entries | ✅ | ❌ | ❌ |
| Access Google Photos library | ✅ | ❌ | ❌ |
| Access Drive folder | ✅ | ❌ | ❌ |
| Access Google Sheet | ✅ | ❌ | ❌ |

Members sign in with Google. The app verifies their Gmail against your member list. If their address is not in the list, they are denied — no exceptions.

---

## Multiple diaries

Each diary is a separate HTML file with its own config block, spreadsheet, and Drive folder.
One Google Cloud project covers all of them.

```
photodiary.html        → kids diary, shared with grandparents
travel-diary.html      → travel memories, shared with friends
```

---

## Tech stack

- Vanilla HTML / CSS / JavaScript — no frameworks, no build step
- Google Identity Services — OAuth 2.0 sign-in
- Google Photos Library API — camera roll picker
- Google Sheets API — diary entry storage and member list
- Google Drive API — diary photo folder
- GitHub Pages or Netlify — static file hosting

---

## Setup overview

Full instructions are in `SETUP_GUIDE.md`. The short version:

1. Create a Google Cloud project and enable three APIs (Photos, Sheets, Drive)
2. Set up OAuth and add your members to the Test Users list
3. Create a Google Spreadsheet with two tabs: `Members` and `Posts`
4. Create a dedicated Google Drive folder for diary photos
5. Fill in the config block at the top of `photodiary.html`
6. Upload to GitHub Pages (public, free) or Netlify (private repo, free)
7. Share the URL with your members

---

## Config block

Open `photodiary.html` in any text editor. Near the top you will find:

```javascript
const DIARY_CONFIG = {
  diaryName:   "Our Family Diary",
  clientId:    "YOUR_CLIENT_ID.apps.googleusercontent.com",
  sheetId:     "YOUR_SPREADSHEET_ID",
  folderId:    "YOUR_DRIVE_FOLDER_ID",
  ownerEmail:  "you@gmail.com",
};
```

Fill in your values, save, and upload. That is the entire configuration.

---

## Managing members

Open your Google Sheet → **Members** tab.
One Gmail address per row. No header needed.

```
grandma@gmail.com
cousin.jenny@gmail.com
uncle.tom@gmail.com
```

Add a row to invite someone. Delete a row to revoke access.
Changes take effect on the member's next sign-in.

---

## Security model

- Members authenticate via Google — their identity is verified by Google, not by the app
- No passwords are stored anywhere
- Photos in the diary folder are served through the owner's session token — members never receive a token or a reusable URL
- The only risk: a member could copy a temporary image URL during their session, which expires within one hour
- Strangers who find the app URL see only a sign-in screen and are blocked by Google if they try

---

## Requirements

- A Google account (the owner's account — where your Google Photos live)
- Members need a Google account (any Gmail address)
- A free GitHub or Netlify account for hosting
- A modern browser (Chrome, Safari, Firefox, Edge)
- No coding knowledge required beyond filling in the config block

---

## Files

```
photodiary.html    — the app (edit the config block at the top before uploading)
SETUP_GUIDE.md     — step-by-step setup instructions
README.md          — this file
```

---

## License

Personal use. No warranty. Build something nice for your family.
