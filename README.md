# Apurba AI — সহজ গাইড (PWA → APK), key সরাসরি ফাইলে

## এই ফোল্ডারে কী আছে
- `index.html` — তোমার অ্যাপ (API key এর মধ্যেই বসানো আছে)
- `manifest.json` — PWA manifest
- `service-worker.js` — অফলাইন ক্যাশিং
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — অ্যাপ আইকন

(আগের `worker.js` ফাইলটা এখন লাগবে না — কারণ key সরাসরি `index.html`-এ আছে)

---

## ধাপ ১: ফাইলগুলো হোস্ট করো (Cloudflare Pages, ফোনেই হয়)

1. ব্রাউজারে যাও **dash.cloudflare.com**, ফ্রি অ্যাকাউন্ট খোলো (না থাকলে)
2. **Workers & Pages** → **Create** → **Pages** ট্যাব → **Upload assets**
3. একটা প্রজেক্ট নাম দাও, যেমন `apurba-ai`
4. **Select from computer/device** ট্যাপ করে এই ৫টা ফাইল বেছে নাও:
   - `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
5. **Deploy site** চাপো
6. একটা লাইভ লিংক পাবে, যেমন `https://apurba-ai.pages.dev`
7. লিংকে গিয়ে একটা মেসেজ পাঠিয়ে টেস্ট করো — রিপ্লাই আসছে কিনা দেখো

---

## ধাপ ২: PWA Builder দিয়ে APK বানাও

1. যাও **pwabuilder.com**
2. উপরের লাইভ লিংকটা পেস্ট করো → **Start**
3. **Package For Stores** → **Android** সিলেক্ট করো
4. ডিফল্ট সেটিংস রেখে **Generate/Download** চাপো
5. ZIP-এর ভেতরে `.apk` ফাইল পাবে

---

## নিরাপত্তা নোট (গুরুত্বপূর্ণ)
- এই `index.html`-এ তোমার আসল API key লেখা আছে — এই ফাইল বা APK **পাবলিকলি শেয়ার করো না**, শুধু নিজের ফোনে ব্যবহার করো
- key যদি কখনো অন্য কারো হাতে চলে যায় মনে হয়, তাহলে **console.anthropic.com**-এ গিয়ে key revoke করে নতুন একটা বানাও
