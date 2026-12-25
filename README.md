# wifi-qr

Printable QR cards for the office Wi-Fi networks.

- Live page: https://sahly-web.github.io/wifi-qr/
- The page is locked. It asks for a passphrase before it shows anything; without it the backend returns nothing at all. Ask the site owner for the phrase.

## How it works

- The network list lives in a private spreadsheet owned by the site owner. It is not in this repo and it is not linked from it.
- A small Google Apps Script web app, owned by the same account, reads the sheet and serves the data as JSON. It only ever returns the fields the page needs: the network name, the password, the band, and the router's name, model, location, coverage and LAN address. Router admin logins and every other field in the sheet never leave the script.
- This repo holds one static page. It calls the script, and draws one card per network: the QR code, the network name and the password, plus a short block of router details on screen. The downloaded PNG is just the QR, the name and the password.

Editing a network in the spreadsheet changes its card the next time the page loads. Nothing in this repo needs to change.

Only rows marked active are served, so a network can be taken out of the page without deleting it. Networks with no password are skipped.

## Passphrase

The passphrase is a Script Property of the Apps Script project, not a file in this repo. Deleting that property turns the lock off; changing it locks out everyone holding the old phrase.
