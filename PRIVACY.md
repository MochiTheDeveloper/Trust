# Trust – Privacy Policy

_Last updated: 28 November 2026_

**The short version:** Trust has no accounts, no analytics and no servers of its own. What you do in Trust stays on your PC. I (MochiTheDev) never receive your history, passwords, bookmarks or anything else you do in Trust.

## 1. What Trust stores – on your computer only
Everything is saved in `%LocalAppData%\Trust` on your PC:
- profiles, settings, tabs, history, bookmarks, favorites and your start page
- Trust AI chats
- your password vault
- website data (cookies, logins, cache) – separately for each space

How it's protected:
- **Passwords** are encrypted with your master password (Argon2id) and Windows' data protection (DPAPI). Without the master password they can't be read. If you set up Windows Hello, it can unlock the vault on this PC.
- **Spaces** keep their cookies and logins apart from each other.
- **Private tabs** don't save anything to disk.
- **Tor mode** doesn't save the addresses you visit.
- The installer can remove broad access rules from the Trust folder (so other Windows accounts on the PC can't read it) and keeps it out of Windows Search.

## 2. What Trust never does
- No account, no sign-in, no tracking.
- No analytics, usage statistics, telemetry or crash reports are sent anywhere.
- No ads, and your data is never sold or shared.
- **Typing and click sounds** only notice *that* a key or mouse button was pressed while Trust is in front. Trust never reads, saves or sends what you type.
- **Bookmark import** reads your other browsers' bookmark files on your own PC. Nothing is uploaded. Trust never reads other browsers' passwords.

## 3. When Trust connects to other services
Apart from the websites you visit, Trust only connects to these services, and only for the feature named:

| Feature | Service | What's sent |
|---|---|---|
| Installing | GitHub | A normal download request for Trust.exe |
| Trust Guard | Phishing Army, URLhaus (abuse.ch), Scam Blocklist (GitHub) | Once a day, a request to download their public lists. The sites you visit are checked on your PC and never sent anywhere. |
| Password checkup | Have I Been Pwned | Only the first 5 characters of a password's SHA-1 hash. The password itself never leaves your PC. |
| Trust AI | Pollinations | The messages in the chat you're asking about |
| VPN | Cloudflare WARP or the Tor network | Your browsing traffic, while the VPN is on. The VPN tools are downloaded from their official sources. |
| Check my IP | Cloudflare or the Tor Project | A request to see which IP address sites see |
| Extensions | Google (Chrome Web Store) | A request to download the extension you chose |
| SmartScreen (can be turned off) | Microsoft | Addresses and downloads, checked for harm |
| Site icons | The website itself | A request for its icon (not while the VPN is on) |

Each of these services has its own privacy policy.

## 4. The web engine
Trust shows web pages with **Microsoft Edge WebView2**, which is part of Windows and kept up to date by Microsoft. Trust turns on tracking prevention and turns off Chromium's own password saving, but WebView2 itself is made by Microsoft.

## 5. Websites and extensions
Websites you visit, and extensions you install, can collect data under their own rules. Trust blocks many trackers and ads, but can't control what a site or an extension does with what you give it.

## 6. Children
Trust doesn't knowingly collect any data from anyone – there is nothing to collect. Parents should still supervise how children use the internet.

## 7. Deleting your data
- Uninstall Trust (Settings → Apps → Trust) and choose **Also delete my data**, or
- delete the folder `%LocalAppData%\Trust` yourself.

Inside Trust you can also clear your history in Settings → Privacy, and delete single profiles.

## 8. Changes
If this policy changes, the new version is posted here with a new date at the top.

## 9. Contact
Questions? Open an issue on the [Trust GitHub page](https://github.com/MochiTheDeveloper/Trust/issues).
