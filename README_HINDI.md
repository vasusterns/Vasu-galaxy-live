# VASU GALAXY LIVE — Earth Edition (v1.0)

यह original starter project एक interactive 3D Earth globe, city/country search, day/night texture और place coordinates देता है।

## जरूरी बातें
- 3D globe और imagery इंटरनेट से load होते हैं।
- Search के लिए OpenStreetMap Nominatim का उपयोग होता है। कृपया इसे responsibly use करें; बार-बार automated searches न करें।
- Satellite imagery को provider की availability और terms के अनुसार दिखाया जाता है। यह live camera/video नहीं है।
- यह starter app हर शहर का live street-level feed, हर satellite का tracking या पूरी पृथ्वी का real-time video नहीं देता।
- Map/geocoding providers की attribution और usage policies का पालन करें।

## सबसे आसान रास्ता: GitHub से APK बनाना (फोन से)
1. ZIP extract करें या GitHub पर नया repository बनाएं।
2. इस folder की सभी files repository में upload करें; `.github/workflows/build-apk.yml` भी शामिल हो।
3. GitHub repository खोलें → **Actions** tab → **Build VASU GALAXY LIVE APK** चुनें।
4. **Run workflow** दबाएं।
5. Workflow पूरा होने पर नीचे **Artifacts** में `VASU-GALAXY-LIVE-debug-APK` डाउनलोड करें।
6. ZIP artifact extract करें और `app-debug.apk` खोलें।
7. Android अगर अनुमति मांगे तो केवल इसी अपने build के लिए browser/files app को install permission दें। फिर Install दबाएं।

## GitHub upload notes
- GitHub app या browser में repository बनाएं।
- `Add file` → `Upload files` से project की files/folders upload करें।
- अगर mobile browser में folder upload काम न करे, GitHub Desktop/PC या GitHub web पर files अलग-अलग/folder-wise add करें।
- Workflow file का exact path `.github/workflows/build-apk.yml` होना जरूरी है।
- पहली build में कुछ मिनट लग सकते हैं।

## Local preview (PC)
```bash
npm install
npm run dev
```

## Android project local build (PC)
```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Android Studio में Gradle sync होने के बाद Build → Build Bundle(s) / APK(s) → Build APK(s).

## Version 1.0 features
- Interactive 3D Earth
- Search for a city or country
- Fly-to search result and marker
- Day/night Earth texture toggle
- Latitude and longitude display
- Android Capacitor wrapper and GitHub Actions APK workflow

## Future upgrades
- Country borders and country information
- Weather / cloud layers
- Better imagery provider integration
- Satellite tracking using a dedicated public data API
