# Chrome Web Store listing

Everything the developer dashboard asks for, ready to paste. The images are in this folder.

Live at https://chromewebstore.google.com/detail/jddpjhapemcipogcfoiknibmaenfelij

## Package

Run `npm run package` and upload the `extension.zip` it makes. Bump `version` in `static/manifest.json` before uploading an update.

## Store listing

- **Name:** Christian's Gmail Enhancements (read from the manifest)
- **Summary:** Small fixes for Gmail. Links in emails go straight where they point, and answered invites and reported phishing go to Bin. (read from the manifest)
- **Category:** Productivity > Communication
- **Language:** English (United Kingdom)
- **Store icon:** `icon-128.png`
- **Screenshots:** `screenshot-1280x800.png`, then `screenshot-2-1280x800.png`, then `screenshot-3-1280x800.png`
- **Small promo tile:** `promo-440x280.png`
- **Homepage URL:** https://github.com/christianjbrown/chrome-extension-gmail-enhancements
- **Support URL:** https://github.com/christianjbrown/chrome-extension-gmail-enhancements/issues

**Description**

```text
Small fixes for the bits of Gmail that get in the way. No settings, no toolbar button: it just quietly makes Gmail nicer, and more fixes will join these over time.

Links go straight where they point
• Click a link in an email and you go straight to it, instead of through Google's redirect and its "Redirect Notice" page.
• Hover a link and you see its real address. "Copy link address" copies the real one too.
• Works on messages as they load, not just the first ones on the page.
• Only web addresses are unwrapped. Anything else is left exactly as Gmail made it.

Answered invites tidy themselves away
• Reply Yes, Maybe or No to a meeting invite and the email goes to Bin, the way Outlook does it. Your answer is in your calendar anyway.
• It waits until Gmail shows your reply as your answer. If the reply fails, the email stays put.
• It uses Gmail's own Delete, so you get Gmail's usual Undo, and the invite sits in Bin for 30 days if you want it back.
• A conversation with anything more than the invite in it is never binned.

Phishing you report goes to Bin
• Report an email as phishing, from the message menu or Gmail's yellow warning box, and it goes to Bin as well, instead of sitting in Spam for another 30 days.
• It only acts once you confirm the report, and only after Gmail shows the report went through.
• You'll see the email open again for a moment while it checks, then it's binned with Gmail's usual Undo.

Good to know: the invite and phishing fixes read Gmail's English button names, so they work when Gmail is in English. Links pointing straight at their targets also means Gmail's "this link may be unsafe" page no longer appears, so take the usual care with dodgy emails.

No tracking, no accounts, no permissions to grant, and nothing sent anywhere. It only runs on mail.google.com.
```

## Privacy practices

**Single purpose**

```text
Small usability fixes for Gmail: links in emails go straight to their real address, and emails you have dealt with (meeting invites you have answered, and emails you have reported as phishing) are moved to Bin.
```

**Permission justifications**

The manifest asks for no permissions. If the dashboard asks about host access for the content script on mail.google.com:

```text
The content script runs only on mail.google.com. There it points links in emails at their real address instead of Google's redirect, and after you answer a meeting invite or report an email as phishing, it presses Gmail's own Delete button to move that email to Bin. It reads only link addresses and Gmail's own buttons and menus, keeps nothing, and sends nothing anywhere.
```

**Remote code:** No, I am not using remote code.

**Data usage:** tick none of the data types, then tick all three certifications.

**Privacy policy URL:** https://github.com/christianjbrown/chrome-extension-gmail-enhancements/blob/main/PRIVACY.md

## Distribution

Free, public, all regions.
