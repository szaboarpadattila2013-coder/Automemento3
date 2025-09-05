AutoMemento — PWA + Firebase backup (FREE setup)

Files:
- index.html — app UI + Firebase integration
- manifest.webmanifest — PWA manifest
- sw.js — service worker (offline caching)
- icon-192.png, icon-512.png — app icons
- retro-fundal.png — put your background image here (name must match)

How to run:
1) Create a Firebase project (console.firebase.google.com).
2) Enable Authentication > Email/Password (sign-in method).
3) Create Firestore database in test mode (or with rules below).
4) In Project settings > Your apps > Web app, copy the config and paste into index.html at firebaseConfig.
5) (Optional) Set Firestore rules:
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/cars/{doc} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
6) Place your background image at /retro-fundal.png (or rename index to match your file).
7) Serve locally (to allow service worker): use any static server, e.g.
   python3 -m http.server 8080
   then open http://localhost:8080/automemento_pwa/index.html
8) On your phone, open the URL and "Add to Home Screen" to install the PWA.

Notes:
- Browser notifications work while the app is open. For background push, integrate Firebase Cloud Messaging later.
- SMS/WhatsApp sending is not included (paid third-party). Email notifications can be added via Cloud Functions or a small server.