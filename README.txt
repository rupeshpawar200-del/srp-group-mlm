SRP GROUP MLM - V3 PWA PACKAGE

WHAT THIS PACKAGE IS
- Updated installable-web-app package based on the supplied Prototype V2.
- Marathi / Hindi / English interface.
- Demo member registration, sponsor field, illustrative team view, reports placeholders and Admin demo screen.
- PWA manifest with 192px and 512px app icons.
- Updated service worker for offline app-shell caching.

IMPORTANT LIMITATIONS
This is still a FRONT-END DEMO. It is NOT a production MLM platform and is NOT a compiled Android APK.
Member records remain in the browser localStorage on the device. There is no shared online database, secure admin authentication, OTP, server-side authorization, KYC, payment gateway, audit log or real withdrawal feature.
Do not enter real personal, Aadhaar, PAN, bank or payment information.
Commission and payout calculations remain disabled. The supplied plan states 15 levels x 10% = 150% nominal payout on one sale amount. Do not activate payouts unless an Indian direct-selling/legal professional has reviewed a genuine product/service-based plan, eligible sales basis, funded commission pool, total payout cap, refunds and tax treatment. No commission should be paid for recruitment, joining fees or merely adding members.

PREVIEW
Extract this ZIP and open index.html in a modern browser. For PWA installation and service-worker support, publish it over HTTPS.

FREE STATIC HOSTING (GitHub Pages)
1. Create/sign in to a GitHub account.
2. Create a new public repository, for example: srp-group-mlm.
3. Upload the CONTENTS of the srp_mlm_app folder (index.html, manifest.json, sw.js, icons folder) to the repository root.
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish the HTTPS site URL.
6. Open that URL in Chrome on Android > menu (three dots) > Install app / Add to Home screen.

ANDROID APK
This package is PWA-installable; it is not yet a signed APK. After the HTTPS website is live, the site can be packaged using a Trusted Web Activity workflow (for example, PWABuilder / Bubblewrap). APK/AAB signing and Android package identity must be configured. The owner must control the domain and signing key. Do not publish an APK as a secure app until backend authentication and database are implemented.

ONLINE ADMIN PANEL / SHARED DATABASE
A public static website alone cannot provide secure shared member records. This requires a backend such as Firebase (free tier subject to quotas and terms) or Supabase, including authentication, database security rules, server-side role checks, backups and audit logs. Do not put service-role secrets in browser code. The company must create and control its own backend project and provide authorized setup access or perform the setup steps.
