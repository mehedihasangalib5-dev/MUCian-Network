# MUCIAN Network – Notice Portal

## Setup
1. public/index.html: set ADMIN_EMAIL (top of the script) to your admin email.
2. firestore.rules: replace YOUR_ADMIN_EMAIL with the same email.
3. Firebase Console: enable Firestore and Email/Password Auth, add one admin user.
4. Deploy: `firebase deploy` (needs firebase-tools), or upload public/index.html to Vercel.
5. Add your domain in Authentication > Settings > Authorized domains.

## Use
- Public form: yoursite.com/
- Admin panel (secret): yoursite.com/#/mn-ctrl-7q4x  (change ADMIN_ROUTE in index.html)
