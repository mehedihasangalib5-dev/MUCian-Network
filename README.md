# MUCIAN Network - Notice Portal

## Setup
1. Firebase Console: enable Firestore, and Authentication (Email/Password + Google).
2. Firestore > Rules: paste firestore.rules and Publish.
3. Create your account (Sign up / Google login on the secret admin link). It will show your UID.
4. Firestore > Data > Start collection `admins` > Document ID = your UID (add any field, e.g. role = "admin").
5. Login again - you are now the admin. No email is hard-coded anywhere.
6. Deploy: `firebase deploy` or upload public/index.html to Vercel. Add your domain under Authentication > Settings > Authorized domains.

Admin panel (secret): yoursite.com/#/mn-ctrl-7q4x  (change ADMIN_ROUTE in index.html)
