# 🤝 Friends Connect

A simple, mobile-friendly form to **collect friends' contact details again**: name, mobile, WhatsApp, email, birthday and wedding day. You share it through a single link in a WhatsApp group.

**▶ Live form:** https://veera-gogasani.github.io/friends-connect/

🔒 **Private by design.** Details go only to the owner's private Google Sheet. They are never shown to others in the group, never sold and never used for advertising.

![Friends Connect: welcome screen, pre-filled form and Thank You screen](docs/screens.jpg)

---

## Why I built it

I lost many of my phone contacts. In a WhatsApp group, numbers without names don't tell you who is who. Instead of asking everyone one by one, I built a form that friends can finish in about **10 seconds**. Google fills in most of the details for them, and everything lands in one clean list I can save to my phone and use to wish people on their special days.

## Features

**For friends (the form)**
- ⚡ **One tap**: Continue with Google reads name, email, photo, mobile number and birthday. If nothing is missing, they are saved straight away, as the first screen says. If something is missing, the full form opens.
- ✍️ **Fill it in myself**: works without Google sign-in too.
- ✅ **WhatsApp tick**, country-code picker with flags, and an optional second mobile.
- 🎂 **Birthday is required**: the date they actually celebrate. Wedding day, pet name and address are optional.
- 📍 **Add my address** on the Thank-you screen finds the current location through OpenStreetMap, if the friend allows it. It can be edited and is saved only with **Save address**.
- 🖼️ **Photo**: Google photo, selfie or gallery, with drag, zoom and rotate before saving.
- 🙏 **Thank You screen** with a one-tap *Send this link to another friend* on WhatsApp.
- ✏️ **Change my details** at any time with the same Google account. The form recognises the friend's earlier entry.

**For the owner (admin page)**
- 🔐 Opens only for the owner's Google account.
- 📊 Summary: friends, with mobile, with email, with photo, birthdays in the next 30 days.
- 🔎 Search by name, mobile or email. Filter by birthday or wedding month. Sort by newest or by name.
- 🎉 **Birthdays and weddings** calendar for the next 12 months, with days to go and years.
- ⬇ **Download Excel, CSV or a phone contacts file (.vcf)** to import every friend into the phone in one go.
- ✏️ Edit or delete any entry. Duplicate mobile numbers are flagged.

![Admin page: contact list with search, filters and downloads](docs/admin.jpg)

![Admin page: upcoming birthdays and wedding days](docs/admin-birthdays.jpg)

## How to use

1. Share **https://veera-gogasani.github.io/friends-connect/** in your WhatsApp group.
2. Friends tap **Continue** and allow Google. Complete details are saved at once. Otherwise they fill in what is missing and tap **Review & Submit**.
3. Open `admin.html` with the owner's Google account to see the list, upcoming birthdays and the downloads.

## How it works

```
Friend's phone (static page on GitHub Pages)
 ├─ Google Identity Services ─► accounts.google.com     (sign-in, optional birthday / phone read)
 ├─ People API ───────────────► people.googleapis.com    (read once to pre-fill, never stored by the page)
 ├─ OpenStreetMap Nominatim ──► address from location    (position sent once, not saved)
 └─ Google Apps Script ───────► owner's Google Sheet + Drive (saves the entry and photo)
```

- **Front end:** `index.html` (form), `admin.html` (owner page), `privacy.html`. Plain HTML, CSS and JavaScript, no frameworks, no build step.
- **Back end:** a small Google Apps Script web app in the owner's Google account. It checks the Google sign-in token, saves entries to Google Sheets and photos to Drive, and serves the admin list only to the owner. The script is not part of this repository.

## Set up your own copy

1. Fork this repository and turn on **GitHub Pages**.
2. Create an OAuth client ID (Web) in Google Cloud and deploy your Apps Script as a web app.
3. Fill in the two values at the top of `index.html` and `admin.html`:

   ```js
   const CONFIG = {
     GOOGLE_CLIENT_ID: "…apps.googleusercontent.com",
     SAVE_URL: "https://script.google.com/macros/s/…/exec",
     OWNER: "Your name",
     PAGE_URL: "https://<you>.github.io/friends-connect/"
   };
   ```

Leave `GOOGLE_CLIENT_ID` and `SAVE_URL` empty to try the page as a **preview with sample details**. In preview, nothing is saved.

## Privacy

Only the details named on the first screen, and anything the friend adds, are collected. It is used only for the owner's own contact list, and friends can correct their details or ask for them to be deleted. Full notice: [privacy.html](https://veera-gogasani.github.io/friends-connect/privacy.html).

## Tech

HTML, CSS, JavaScript · Google Identity Services · Google People API · Google Apps Script, Sheets and Drive · OpenStreetMap Nominatim · GitHub Pages

---

Built by **[Veeranjaneyulu Gogasani](https://github.com/Veera-Gogasani)** · Finance & Accounting Manager · [Blog](https://veeranjaneyulugogasani.blogspot.com/)
