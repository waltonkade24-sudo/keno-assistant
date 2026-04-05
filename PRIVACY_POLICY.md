# Privacy Policy — Keno Assistant

**Last updated: April 5, 2026**

## Overview
Keno Assistant is a Chrome Extension that operates exclusively on Rainbet.com to help users track Keno game results, automate demo spins, and analyze number frequency. Your privacy is important to us.

## Data Collection
Keno Assistant does **not** collect, store, transmit, or share any personal data. We do not have access to your Rainbet account, balance, or credentials.

## Local Storage Only
The extension uses `chrome.storage.local` solely to save your current session progress (round count, frequency data, P&L totals) locally on your device. This data never leaves your browser and is never sent to any external server.

## Permissions Used
- **activeTab** — to read the Rainbet Keno game page DOM after each spin
- **scripting** — to inject the tracking script into the Rainbet Keno page
- **storage** — to save session state locally on your device
- **tabs** — to detect when you are on the Rainbet Keno page
- **sidePanel** — to display the persistent side panel UI
- **alarms** — to keep the background service worker alive during auto-play sessions
- **host permission (rainbet.com)** — the extension only operates on this domain

## No Third Parties
Keno Assistant does not use any analytics, advertising, or third-party tracking services.

## Contact
For questions, contact: waltonkade24@gmail.com
