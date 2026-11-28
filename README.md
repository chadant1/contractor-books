# Contractor Books

A small bookkeeping organizer for a 1099 contractor. Import Chase CSV downloads from business and personal accounts, then sort every transaction as Business, Personal or Transfer, with categories, payees, tags, splits, receipts, rules and flags for the accountant. Recurring payments (weekly, monthly, quarterly, yearly) are detected automatically. Reports include Profit & Loss, By month, Clients & vendors, By tag, Flagged items, Recurring payments, Accountant items and Personal spending, with CSV export and print.

**Your data never leaves your computer.** This repository only holds the app's code. Your books are saved as files in a folder you choose on your own computer (`books.json`, a `receipts` folder and a dated `backups` folder). Chrome keeps only a pointer to that folder. The page carries a Content-Security-Policy with `connect-src 'none'`, so it cannot send anything over the network, and anyone else who opens this link gets their own empty app. Never commit your books folder to this repository.

## Install as a desktop app (Chrome)

1. Open the GitHub Pages address for this repository in Chrome.
2. Click the install icon at the right end of the address bar, or open the ⋮ menu and choose **Cast, save and share → Install page as app**.
3. Contractor Books then opens in its own window from the Start menu or desktop, and works offline.

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: what makes it installable and offline-capable
