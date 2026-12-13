MESS MANAGEMENT - ANDROID APK BANANE KE STEPS (GitHub khud APK banata he)

1. github.com par NAYI repository banayein (naam: mess-apk). Private ya public, dono theek.
2. Is zip ko khol kar andar ki SAB files aur folders (www, res-overlay, .github, package.json,
   capacitor.config.json) repository mein upload karein (Add file > Upload files, folders drag karein).
   Agar ".github" folder upload na ho to: Add file > Create new file, naam mein likhein
   .github/workflows/build-apk.yml aur build-apk.yml ka text paste karein.
3. Upload/Commit ke baad repository ke "Actions" tab mein "Build Android APK" khud chalega
   (agar na chale to us par click karke "Run workflow" dabayen). 4-6 minute lagte hain.
4. Hara tick aane par us run par click karein. Neeche "Artifacts" mein "Mess-Management-APK" hoga.
   Usay download karein (zip), kholen to andar app-debug.apk milegi.
5. APK phone mein bhejein (WhatsApp/Drive/USB), kholen aur Install karein.
   Phone "unknown source" poochay to us app (Files/Chrome) ko Allow karein.
   "Play Protect" ka warning aaye to "Install anyway" dabayen.

Notes
- App mein aap ka Apps Script /exec link pehle se laga hua he (www/index.html mein API_URL).
- AUTO UPDATE: APK ab aap ki GitHub Pages website ko live kholti he. Isliye GitHub par index.html badalte hi app mein update aa jati he, nayi APK banane ki zarurat nahi (sirf APK ke andar naye plugin/permission aayen tab).
- Zaroori: agar Pages ka link https://USERNAME.github.io/REPO/ he aur ye mess-apk repository ka naam REPO se alag he, to pages_url.txt mein apna Pages link likh dein (pehle wali line mita kar). Warna APK ghalat link kholegi.
- Agar Pages mein index.html badalne ke baad app mein neeche 'Nayi update aa gayi he' ka button aaye to dabayen.
- Entries internet na ho to phone mein save hoti hain, internet aane par Sheet mein chali jati hain.
- Bill image aur voucher PDF "Save / Share" menu se save ya WhatsApp par bheji jati hain.

- PDF/Image: 'PDF Kholein' phone ke PDF viewer mein khulti he (viewer na ho to share menu). WhatsApp seedha WhatsApp app mein khulta he.
