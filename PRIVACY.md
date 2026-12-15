# Faber privacy policy

Effective: December 15, 2026
Developer: Yashwanth Reddy Katipally
Contact: yashwanthreddykatipally@gmail.com

This policy covers Faber for Mac and Faber ADE, the iPhone app that shows and steers the coding agents running on your own Mac. Sections about the iPhone app say so; the Faber for Mac section near the end covers the Mac app.

## The short version

Faber keeps no personal information. It collects anonymous app analytics only, to improve features and to find bugs and crashes. The data is never sold and never used for ads.

- No account, no advertising and no tracking across other companies' apps or websites.
- Usage analytics: opt-in on iPhone (off until you say yes) and on by default on the Mac, where you can turn them off in Settings, Privacy & Sync. If you say yes (iPhone) or leave them on (Mac), the app sends counts and fixed labels about which features you use to the developer's own server. Never your chats, code, files or terminals.
- We cannot see your chats, code, files or terminals. They never go to our server.
- Update checks on the Mac contact GitHub. The iPhone app checks the App Store for a newer version by asking Apple's iTunes lookup service for this app's listing and your two-letter storefront region. This request goes to Apple, not to the developer. Crash reports are sent only when you press Send.
- Chats, terminals and approvals between your iPhone and your Mac are end-to-end encrypted.
- Alerts are a short summary of what the agent needs, delivered by Apple through your own private iCloud.
- Browser page images and files you share travel only over the encrypted link between your iPhone and your Mac.
- The Mac's built-in browser keeps your logins, passwords, addresses and cards on your Mac. Ad blocking, autofill and page translation run on your Mac. The few things that reach the network are listed under Built-in browser below.

## What the app handles, and where it goes

- Your work (chat messages, approvals, answers, terminal text, file changes, photos you pick, text and pictures you paste, dictated text): sent only to your own Mac, encrypted so that only your iPhone and your Mac can read it. Some of it is cached on your iPhone so screens open quickly. Deleting the app removes the cache.
- Pairing keys: a key pair that identifies your iPhone, and your Mac's public key, are stored in the iPhone Keychain on this device.
- Your iCloud: to find your Mac and open a direct link, the app and Faber for Mac exchange small records in your own private iCloud (CloudKit) database. They hold device names, device types and public keys, short-lived connection offers, and your iPhone's notification token. Fields that describe your work are encrypted. Alerts are saved there too, as a short summary of what the agent needs (for example "Run npm test?") with secret patterns masked and the length capped, so Apple can show them on your iPhone. They expire after a short time and are deleted when you answer. This database belongs to you and is stored by Apple. We have no access to it.
- Quick Commands: your saved Quick Commands are kept on your iPhone. When iCloud is available and Sync with iCloud is on in the Quick Commands screen (it is on by default), they are kept in step with your Macs through the same private iCloud database described above, in an encrypted field. That database belongs to you and is stored by Apple, and the developer never receives your Quick Commands. Turning sync off stops the iPhone reading and writing them; what is already in iCloud stays until you delete it.
- Direct connection from anywhere: to find a network path, the iPhone and the Mac each ask public STUN servers run by Google and Cloudflare for their public IP address. Those servers see your IP address and nothing else.
- Notifications (optional): by default your Mac saves each alert in your own private iCloud database and Apple delivers it to your iPhone. If you add your own key to Faber for Mac, your Mac sends alerts through the Apple Push Notification service instead, using a push token your iPhone gives Apple. Either way we do not send, receive or store alerts, and an alert is a short redacted summary of what the agent needs. Your Allow, Deny or Reply answer goes back over the direct encrypted link or as an encrypted record in your iCloud. Apple handles delivery under its own privacy policy.
- Camera (optional): to scan a pairing code or take a picture to send to your agent. Photos you choose come from the system photo picker, and only the ones you pick are used.
- Microphone (optional): to dictate a message. Speech becomes text on your iPhone using Apple's on-device speech feature. Audio is not recorded, stored or sent.
- Local Network: to find your Mac on your Wi-Fi.

## Optional usage analytics

Faber ADE can send anonymous usage analytics so the developer knows which screens and features get used. It is off until you turn it on. This section describes the iPhone app. The Mac app differs in the ways listed under Faber for Mac.

- Off by default. The app asks once, after you pair a Mac or try the demo. Anything other than Share counts as no. Change it any time in Settings, Privacy.
- Where it goes: the developer's own self-hosted OpenPanel server at https://telemetry.openlive.dev. It is not sold, not used for ads, and not shared with other companies. It does not track you across other companies' apps or websites, and the app does not use App Tracking Transparency.
- What is sent: fixed event names with short fixed labels. An app opened (first time, and once per day of use), a screen was opened, a pairing attempt ended (route and outcome), the notification permission answer, an approval was answered (allow, deny or always, and where from), a chat message was sent (never its text), a connection to your Mac failed (a short error code), a setting changed (which one, never its value), an agent turn finished or failed, an agent or tool was used (its name), a preview was opened, a pane was split, a Settings pane was opened, and one last event when you turn sharing off. Every event also carries the app, its version, system version, device type, language and days since first open. Settings, Privacy, What's sent lists all of it.
- What is never sent: prompts and replies, code and file contents, file paths and file names, project, folder and branch names, messages, error text, your name or email, and your IP address or location. The app puts neither in the data it sends.
- Your ID: an anonymous ID links the events from your devices. It is a one way SHA-256 hash of your iCloud user record ID, so your iPhone and your Mac show up as one profile without a login. If iCloud is unavailable, a random ID is used instead. We do not use your name, email, advertising identifier (IDFA), vendor identifier (IDFV) or any hardware identifier.
- No location: the app sends the placeholder address 127.0.0.1 instead of your IP address, and the developer's proxy removes the forwarded-IP headers before the analytics software sees the request, so no IP address or place is stored with your events. Like any internet request, yours passes through Cloudflare, which relays traffic to the server and sees your IP address under Cloudflare's own privacy policy.
- Turn it off: the events waiting on your iPhone and the ID are deleted at once. If you are online, one last event says sharing was turned off. Settings, Privacy also has Reset ID, which starts a new anonymous ID.
- Retention: events are kept on the server for 12 months, then deleted. Backups of the server are kept for 30 days, so a deleted event can remain in a backup until then.
- Deletion: copy your Analytics ID from Settings > Privacy and email it to yashwanthreddykatipally@gmail.com. The developer deletes the events and profile filed under that ID from the analytics database by hand, within 30 days. Data that was sent under an ID you already reset can only be found if you send that old ID too.

## Demo mode

The built-in demo uses sample data inside the app. It does not contact your Mac or your iCloud. It sends nothing to any server except the usage analytics above, if you chose to share.

## What we do not do

We do not sell your data, we do not build advertising profiles, we do not use advertising identifiers, and we do not track you across other companies' apps or websites.

## Your choices and deletion

- Unpair a Mac in Settings, then remove the iPhone in Faber on your Mac.
- Turn off notifications in iOS Settings or in the app.
- Turn usage analytics off in Settings, Privacy, and ask for deletion of what was sent (see above).
- To delete the records in your iCloud, remove the iPhone in Faber on your Mac, or manage iCloud data in iOS Settings. Deleting the app removes keys and cache from the iPhone.

## Children

The app is not directed to children. Usage analytics are off by default and carry no name, email or contact details.

## Faber for Mac

Faber for Mac is a separate app with its own settings. It runs agents and tools on your Mac, and your code, prompts and files stay there.

- Usage analytics: the same kind, sent to the same server and on the same terms as in "Optional usage analytics" above, with these differences. They are on by default, and the first-run setup and Home tell you so. Turn them off in Settings, Privacy & Sync, where What's sent and Reset (the Analytics ID) are too. Turning them off deletes the queued events and the anonymous ID and, if you are online, sends one last anonymous "sharing turned off" event. Nothing is sent after that. You can also set `FABER_TELEMETRY=off` or `DO_NOT_TRACK=1` in the environment Faber starts in, which keeps analytics off from launch; an unrecognized value counts as off. Analytics never include page content, cookies, storage, files or which permissions you allow or deny.
- Update checks: Faber uses Sparkle to look for updates once an hour, except in Low Power Mode. This reads the update feed at https://raw.githubusercontent.com/katipally/faber-ADE/main/appcast.xml and, when you accept an update, downloads it from the Releases page of https://github.com/katipally/faber-ADE. GitHub sees your IP address and the request, as with any web request, under GitHub's own privacy statement. Faber sends no system profile with the check. Turn off Check automatically in Settings, Advanced to stop the hourly check; Check Now still contacts GitHub when you press it. Update checks are separate from analytics and are not controlled by the analytics switch.
- Crash reports: after a crash, the next launch shows you the redacted report. Nothing is sent unless you press Send. Your home folder, account name and email addresses are removed first and the text is cut to a size limit. Send posts the report over HTTPS, with a random install ID that is not linked to your account, to a function on Supabase run by the developer, which emails it to the developer through Resend. The function does not store the report; it exists only as that email. To limit abuse, the function keeps a per-day count of reports per install ID for 7 days, never the report text. If sending fails, Faber opens a Mail draft to the developer instead. The last ten reports you sent are kept on your Mac in telemetry/crashes.jsonl. You can stop the offer with Don't ask about crashes in the report sheet; Settings, Advanced, Reset confirmations turns it back on.
- Your agents: the agents you run (for example Claude Code, Codex or Gemini CLI) talk to their own providers under their own terms and privacy policies. Faber does not see or proxy that traffic. Faber Code, the agent built into Faber, sends your prompts and the files it reads straight from your Mac to the model provider you set up in Settings, Faber Code, with the key you saved in your Keychain. Nothing goes through the developer's server.
- Catalogs and downloads: a few lookups need no account and carry nothing about your work. The other side sees your IP address and the request, as with any web request.
  - Model catalog: Faber Code reads the public catalog at https://models.dev/api.json, at most once a day, for model sizes and prices. The request has no key and nothing about you.
  - Agent registry: the list of agents you can add comes from https://cdn.agentclientprotocol.com. An agent you choose to install is downloaded from the address its entry names, and checked against its published checksum when it has one.
  - Agent updates: to show that an installed agent has a newer version, Faber asks the npm registry or the GitHub API for that agent's latest release, at most once an hour. It is skipped in Low Power Mode. The request names only the package or repository and the app name Faber.
  - MCP registry: searching or browsing MCP servers in Settings sends your search words to https://registry.modelcontextprotocol.io.
  - Chrome Web Store: adding a Chrome extension downloads it from Google (clients2.google.com), with the extension's ID and a Chrome version number in the request.
- Agents and your browser: agents that drive Faber's browser use your signed-in browser profile, so pages they open share your cookies and logins. Faber never shows an agent your saved passwords, addresses or cards. Secret fields are hidden in what an agent reads, painted black in the screenshots it receives, and secret parameters (tokens, codes, keys, sessions) are removed from the page addresses, network views and logs it sees. What an agent reads from a page then goes to that agent's own provider under its own terms, as it does for any tool result, and never to the developer. Private pages are hidden from agents that did not open them. Agents can also read and change this browser's data, within these limits:
  - Approvals: a page an agent opened itself is approved for it automatically, but not these actions, which always ask you: setting or clearing cookies, setting, removing or clearing storage, adding, removing or clearing route rules (which block, mock or delay a page's requests), reading cookies by naming an address with `--url`, and saving a PDF or HAR file outside the agent's worktree.
  - Always allow means Faber remembers your choice and does not ask again. For that agent it covers Drive browser, including the actions above, for 30 days, or 7 days without use. Allow until quit covers it until Faber quits. Setting Drive browser to Allow in Settings removes the card. A remembered Always allow is kept in your Keychain on this Mac, tied to the agent and its signed program. Settings lists remembered agents and revokes them.
  - Cookies and storage: limited to the page's own site. Setting or clearing them for another domain is refused. The value of an HttpOnly cookie, and of a cookie or storage key named like a credential, is hidden, and so is any storage value the page also holds in a password field or a cookie.
  - PDF: an agent can save a page as a PDF. Secret fields (password, one-time-code, card and credential-named fields) are masked in the PDF. If masking fails, the PDF is not saved. Your own Print and Save as PDF are unchanged.
  - HAR: an agent can save the page's network log as a HAR file. Secret-looking values are removed the same way as in the network view: query values named like tokens, keys, codes or sessions, headers named like keys, tokens, auth, session or cookie, and fields with such names in request and response bodies. Other text in those bodies, up to 50,000 characters each, is saved as the page sent it, so treat a HAR file like page content.
  - Where files go: PDF and HAR files save on your Mac, by default in your Downloads folder. A path outside the agent's worktree asks you first.
- macOS permissions (all optional): the first-run welcome offers four.
  - Notifications: a banner when an agent finishes or needs an answer.
  - Accessibility: lets agents click and type in other apps.
  - Screen Recording: lets agents see other apps' windows.
  - Full Disk Access: lets Faber search all your projects and import Safari bookmarks, history and sign-ins.
  - Any of them can be skipped and turned on later in System Settings, Privacy & Security. Faber tells you when a feature needs one. It asks for Notifications the first time it shows a banner, and explains Accessibility the first time an agent controls another app. Screen Recording and Full Disk Access apply after Faber restarts.
  - Nothing Faber gets through them is sent to the developer. What an agent sees through Accessibility or Screen Recording goes to that agent's own provider, as above.
- Control log: each call an agent or tool makes to Faber's control interface adds one line to the macOS unified log on your Mac (category control): who called, which method, whether it worked and how long it took. It never holds arguments, results, page content or error text. Nothing in it is sent anywhere.
- Built-in browser: pages you open load directly from their sites. Faber does not route them through the developer's server. What else it does, and where it goes:
  - Ad and tracker blocking: the built-in list is bundled in the app and compiled on your Mac. It makes no network request.
  - Custom filter lists (optional): if you add a list address, Faber downloads that address, over the network, from the site you named, when you add it and to refresh it. That site sees your IP address and the request, like any download. Your own rules and the last download are stored in `~/.faber`. A list address that carries a token or password stays on its Mac and never syncs.
  - Proxy (optional): if you set one (HTTP CONNECT or SOCKS5), your pages and Faber's own requests for icons, search suggestions and extension downloads go through the proxy you chose, which then sees them. Its login is kept in your Keychain. Faber does not run or recommend a proxy.
  - Search keywords and your own search engine: searches go to the engine you pick, under its own privacy policy. When you open an https page that declares its own site search (an OpenSearch description file), Faber reads that file from the same site, up to 64 KB, with no cookies. Never from a private or agent page. The result is kept switched off until you turn it on. Search suggestions, if on, send what you type to your search engine, never in private columns and never for addresses.
  - Wi-Fi sign-in check (optional, on by default): when the network changes or a page fails to load, Faber makes one plain request to Apple's captive.apple.com to see whether the Wi-Fi wants a sign-in. Apple sees your IP address. It is off in Settings, Browser, Network, and it never runs for private or agent pages.
  - Autofill: saved logins, addresses and cards stay on this Mac. Login passwords, addresses and cards are kept in your Keychain, and filling a card asks for Touch ID or your Mac password. A card's security code is never saved. Saved addresses and cards never sync and are not sent anywhere. Use My Card from Contacts is off until you turn it on, and only then does macOS ask for access to Contacts. Only your own card is read, it is held in memory and nothing of it is stored or sent.
  - Translation (optional): pages are translated on your Mac with Apple's Translation feature. Page text is not sent to the developer or to any server of ours. macOS may download a language model from Apple the first time you use a language, under Apple's terms.
  - Dark pages: whether a site needs it is worked out on your Mac from a picture of the page. Nothing is sent.
  - Email links (optional): if you choose a webmail (Gmail, Outlook, Fastmail, Proton Mail or iCloud Mail) for email links, clicking a mailto link opens that service's compose page in a new page with the address, subject and body filled in. That service then sees them, under its own privacy policy. The default, the Mail app, sends nothing through Faber.
  - Cleaning links: Copy Clean Link works on the text of the address. Nothing is looked up.
  - Site icons: to show the icon of a tab or an app, Faber reads the icon links and manifest of the page, or the site's usual icon addresses, and downloads the picture straight from that site. That site sees your IP address and the request, like any download. A few built-in apps name an icon on their own site or a content network such as gstatic.com. Icons are kept in `~/.faber`. The icon of a private page stays in memory and leaves nothing on disk. Clearing all history removes the saved tab icons.
- Sync across your Macs: when Sync with iCloud is on (it is on by default in the standard Faber folder when you are signed into iCloud and use a build that has iCloud), Faber copies Quick Commands and portable settings to your own private iCloud database, which belongs to you and which we cannot see. The Quick Commands also sync with the Faber ADE iPhone app through that same database. Browser settings that travel: the search engine, custom engine and keywords you added, suggestions, tracker and HTTPS options, Global Privacy Control, filter list addresses, reader look, dark pages, link and mail choices, sleep timing and the switches for autofill and translation. Stays on its Mac: the proxy, site zoom, hidden elements and tracker exceptions (they name sites you visited), keywords found on sites you visited, filter list addresses that carry a secret, logins, saved addresses and cards, text size, window layout and everything about your agents and keys. "Remove synced data from iCloud" in Settings deletes the copy.
- iPhone companion: Faber for Mac pairs with Faber ADE through your own iCloud and, if you add your own Apple push key in Settings, Devices, sends alerts to your iPhone through the Apple Push Notification service. The iPhone sections above describe this in full.
- Local files: settings, workspace state, schedules, logs, your own filter rules, downloaded filter lists and site icons are stored in `~/.faber` on your Mac. Saved login passwords, addresses and cards are in your Keychain. Nothing in these places is uploaded.

## International users

Faber is used worldwide. The analytics server is run by the developer in the United States, so the usage analytics you choose to share are processed and stored there, whatever country you are in, and pass through Cloudflare on the way. A crash report you press Send on is handled by Supabase and Resend, who run their own data centers. If you are in the European Economic Area, the United Kingdom or a similar region, you may ask for access to, a copy of, or deletion of the analytics data filed under your Analytics ID, and you may withdraw consent by turning analytics off in Settings, Privacy. Email yashwanthreddykatipally@gmail.com with your Analytics ID. You may also complain to your local data protection authority.

## Changes

If this policy changes, the date above changes and the release notes say what changed.

## Contact

Questions about privacy: yashwanthreddykatipally@gmail.com
