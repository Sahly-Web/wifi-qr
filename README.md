# wifi-qr

QR cards for the Sprinto Wi-Fi networks.

- Live page: https://sahly-web.github.io/wifi-qr/
- Data: the Google Sheet "Sprinto - NETWORK & WIFI", tab **WIFI Current**, columns **G (SSID)** and **H (Password)**.
- Backend: the Apps Script web app "Sprinto WiFi QR" (runs as the sheet owner, access: anyone). It reads only columns G and H, so the router admin logins stored in the same rows are never sent to the page.

Editing a name or a password in the sheet changes the card on the next page load. Nothing in this repo needs to change.

Rows with no password are skipped, and a network that appears on more than one router gets one card. A row whose **Active?** column says `FALSE` is hidden behind the "وريني غير المفعّل" checkbox.

## Adding a passphrase

The page hands out Wi-Fi passwords to anyone who opens the link. To require a passphrase:

1. Open the Apps Script project (script.google.com, "Sprinto WiFi QR").
2. Project Settings -> Script Properties -> Add script property.
3. Property `PASSPHRASE`, value = the phrase you want, then Save.
4. Give that phrase to the people who should open the page. It is asked once per browser tab.

Delete the property to remove the gate.
