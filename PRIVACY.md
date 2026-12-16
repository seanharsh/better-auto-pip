# Privacy Policy — Better Auto PiP

**Last updated:** December 16, 2026

Better Auto PiP ("the extension") does not collect, store, transmit, or sell any personal data, browsing history, or video content.

## What the extension does

Better Auto PiP automatically triggers your browser's built-in Picture-in-Picture mode for a playing video when you switch tabs or collapse a Vivaldi browser panel. It runs entirely inside your browser.

## Data collection

We do not collect any of the following, now or in the future:

- Personally identifiable information
- Health information
- Financial or payment information
- Authentication information (passwords, credentials, PINs)
- Personal communications
- Location data
- Web browsing history
- User activity (clicks, keystrokes, mouse movement, network monitoring)
- Website content (video, audio, text, or images)

The extension has no servers, no analytics, and no third-party trackers of any kind.

## Local settings storage

Your preferences (which sites are enabled, timing delays, panel thresholds, custom sites you've added, and similar options) are saved using Chrome's built-in `storage` API (`chrome.storage.sync`). This data:

- Stays within Chrome's own sync infrastructure, tied to your Google account if you have Chrome Sync turned on — the same mechanism Chrome uses to sync your bookmarks or other extension settings.
- Is never sent to us or to any server we operate. We have no backend and no way to access it.
- Can be cleared at any time by removing the extension or clearing its data in `chrome://extensions`.

## Permissions

- **storage** — to save your settings as described above.
- **tabs** — to detect when you switch tabs, which triggers Picture-in-Picture.
- **scripting** — to run the extension's logic on sites you explicitly add yourself (via Options > Custom Sites, or the optional "Allow on all sites" switch).
- **Host permissions** (YouTube, Netflix, Plex, Twitch, Hulu, Google Meet, Microsoft Teams, ESPN, Vimeo, Dailymotion, Crunchyroll) — to detect video elements and request Picture-in-Picture on these supported sites. The extension's content script only interacts with `<video>` elements on the page; it does not read, modify, or transmit page content.
- **Optional host permissions (all sites)** — only requested, and only active, if you explicitly turn on "Allow on all sites" in Options. You can revoke this at any time from the same page.

## Open source

Better Auto PiP's full source code is public and auditable on GitHub: https://github.com/seanharsh/Better-Auto-PiP

## Changes to this policy

If this policy changes, the update will be reflected here with a new "Last updated" date.

## Contact

Questions about this policy can be filed as an issue at: https://github.com/seanharsh/Better-Auto-PiP/issues
