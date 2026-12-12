# MUCIAN Network - Notice Portal (no login)

Files in public/:
- index.html : public notice submission form
- admin.html : admin panel (view notices, edit, download PDF/PNG). Rename it to something secret, e.g. mn-7q4x-panel.html

Setup
1. Firebase Console > Firestore Database: create it.
2. Firestore > Rules: paste firestore.rules and Publish.
3. Deploy (`firebase deploy` or upload public/ to Vercel).

WARNING: there is no login. Anyone who knows the admin page URL, or calls the Firestore API directly
with the public config, can read and delete notices. Keep the admin file name secret.
