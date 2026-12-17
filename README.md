# My Routine v1

A first working PWA prototype for personal nutrition logging.

## Included
- Arabic / English interface
- Daily calories and protein totals
- Add and delete meal entries
- Editable daily calorie and protein targets
- Local persistent storage using IndexedDB
- Password-encrypted JSON backup and restore (AES-GCM, PBKDF2)
- PWA manifest and service worker

## Run locally
IndexedDB and Web Crypto require a secure context. Use HTTPS hosting or localhost.
For a quick local test with Python installed:
    python -m http.server 8000
Then open http://localhost:8000

## Important
- Data stays in this browser/device profile; clearing browser storage or uninstalling the browser can remove it.
- Export backups regularly and keep the password safe. The password cannot be recovered.
- This is a prototype, not yet a medical nutrition product. Food values are entered manually; a verified food database and shopping/inventory modules are planned next.
- For phone installation, deploy the folder to an HTTPS static host, then open it in Chrome and choose "Add to Home screen".
