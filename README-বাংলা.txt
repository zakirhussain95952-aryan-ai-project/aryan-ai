ARYAN AI — Starter v0.1

এটি ARYAN AI-এর প্রথম ধাপ: মোবাইল-ফ্রেন্ডলি PWA UI Demo।

এখন কাজ করে:
- বাংলা Chat interface
- নমুনা Demo উত্তর
- মোবাইল স্ক্রিনে ব্যবহারযোগ্য নকশা
- PWA manifest ও service worker

এখনো কাজ করে না:
- আসল AI model/API
- Internet search, PDF reader, voice
- Image/video generation, automation

Android ফোন থেকে বিনামূল্যে প্রকাশ:
1. ZIP Extract করুন।
2. GitHub-এ Public repository তৈরি করুন, নাম দিন aryan-ai।
3. এই ZIP-এর ভেতরের index.html, manifest.webmanifest, sw.js, icon.svg ফাইল repository-র root-এ upload করুন।
4. Repository Settings → Pages খুলুন।
5. Deploy from a branch নির্বাচন করুন।
6. Branch: main এবং folder: /(root) নির্বাচন করে Save করুন।
7. প্রকাশিত HTTPS link Chrome-এ খুলুন। Chrome menu থেকে Add to Home screen / Install app চাপুন।

সতর্কতা:
OpenAI/API key কখনো index.html বা Android app-এ রাখবেন না। আসল AI যুক্ত করতে Backend server লাগবে। API ব্যবহার করলে আলাদা খরচ হতে পারে।

পরের ধাপ:
প্রথমে এই UI চালু করে দেখুন। এরপর নিরাপদ Backend ও AI connection তৈরি করব।
