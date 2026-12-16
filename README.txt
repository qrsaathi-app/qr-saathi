QR Saathi – Original HTML + Permanent QR ID Workflow (Prototype)

WHAT WAS ADDED TO THE ORIGINAL ROLE-BASED HTML
- Admin can generate a batch of unique QR sticker IDs.
- Admin can print all generated QR stickers or reprint one selected QR ID.
- Each QR encodes this app's URL with its QR ID; scanning opens the app and pre-fills the ID.
- Customer enters mobile number and verifies the demo OTP, then can link an unused QR ID to their profile and vehicle details.
- Later scans of that QR ID show the profile linked to that ID.
- Existing Customer / Rider / Admin sections, rider records, emergency helplines and nearby Petrol/CNG Maps links are retained.

HOW TO USE THE DEMO
1. Host all files in this folder on an HTTPS website.
2. Open the site and select Admin. Demo Admin PIN: 9838.
3. Generate QR IDs, then print the stickers. QR images require internet access to load the QRCodeJS library.
4. Scan a sticker using the phone camera. The hosted app URL opens with the QR ID prefilled.
5. Enter a mobile number. Demo OTP is 123456 (no SMS is sent).
6. Complete the profile form to link that QR ID. Scan it again to view the linked profile.
7. If a sticker is damaged, use “इसी QR को दोबारा प्रिंट करें” for that same ID.

IMPORTANT LIMITATIONS – NOT PRODUCTION READY
- This is still a browser-local prototype. QR registry and rider profiles are stored in localStorage on the current browser/device only.
- Data does not synchronize between phones, computers, or separate Admin users. Clearing browser data can erase it.
- OTP 123456 is a demo only; no SMS is sent. Admin PIN 9838 is public demo authentication, not secure.
- The “permanent” QR association is only local to this browser. It is NOT centrally permanent or protected against duplicate claims across devices.
- Before real public use, add a central backend/database, secure Admin authentication, real SMS OTP, server-side one-time QR claiming, access controls, consent/privacy policy, audit logs, and QR revoke/replace workflow.
- Do not put real customer or emergency-contact data into this demo until a secure backend is deployed.

PWA INSTALL
This folder also contains PWA manifest, service worker and icons. After HTTPS hosting, open in Android Chrome and choose Install app / Add to Home screen.
This is not a signed Android APK.
