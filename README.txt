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
- Link ya app ka koi hissa badalna ho to www/index.html badal kar dobara commit karein, nayi APK ban jayegi.
- Entries internet na ho to phone mein save hoti hain, internet aane par Sheet mein chali jati hain.
- Bill image aur voucher PDF "Save / Share" menu se save ya WhatsApp par bheji jati hain.
