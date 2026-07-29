# CINI Malnutrition Tracking — সবসময় চালু রাখার সেটআপ (বাংলা গাইড)

এই কোডে দুটো জিনিস যোগ করা হয়েছে:

1. **GitHub Pages এ auto-deploy** — অ্যাপটি একবার সেট করলে সবসময় নিজের একটা লিংকে চালু থাকবে, Google AI Studio বন্ধ থাকলেও কোনো সমস্যা হবে না।
2. **Google Drive Backup বাটন** — Header-এ "Connect Google Drive" বাটন। এতে ক্লিক করে নিজের Gmail দিয়ে সাইন-ইন করলে, সব child record ও staff list স্বয়ংক্রিয়ভাবে আপনার Google Drive-এর একটা লুকানো (hidden) ফোল্ডারে সেভ হতে থাকবে — যেকোনো ব্রাউজার/ডিভাইস থেকে সাইন-ইন করলে একই ডেটা দেখা যাবে।

> গুরুত্বপূর্ণ: ডেটা এখনো ব্রাউজারের `localStorage`-এও সেভ থাকে (তাই ইন্টারনেট ছাড়াও কাজ করবে)। Drive শুধু ব্যাকআপ/সিঙ্কের জন্য — চাইলে বাদও দিতে পারেন।

---

## ধাপ ১: GitHub-এ কোড আপলোড করুন

1. https://github.com এ একটা ফ্রি অ্যাকাউন্ট খুলুন (না থাকলে)।
2. একটা নতুন **Repository** তৈরি করুন (Public), যেমন নাম দিন `cini-malnutrition-tracker`।
3. এই ফোল্ডারের সব ফাইল আপলোড করুন। সহজ উপায়:
   - Repository পেজে "Add file" → "Upload files" এ ক্লিক করে সব ফাইল/ফোল্ডার টেনে আনুন (drag & drop), তারপর "Commit changes"।
   - অথবা কম্পিউটারে git থাকলে:
     ```
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin https://github.com/<আপনার-ইউজারনেম>/cini-malnutrition-tracker.git
     git push -u origin main
     ```

## ধাপ ২: GitHub Pages চালু করুন

1. আপনার repository-তে **Settings** → বাম পাশে **Pages** এ যান।
2. "Build and deployment" → **Source**-এ **GitHub Actions** সিলেক্ট করুন।
3. এখন Repository-এর **Actions** ট্যাবে যান — `Deploy to GitHub Pages` workflow (এই কোডেই `.github/workflows/deploy.yml`-এ দেওয়া আছে) নিজে থেকেই চলা শুরু করবে এবং ২-৩ মিনিটে বিল্ড শেষ করবে।
4. শেষ হলে Settings → Pages-এর ওপরে একটা লিংক দেখাবে, যেমন:
   `https://<আপনার-ইউজারনেম>.github.io/cini-malnutrition-tracker/`
5. এই লিংকটাই এখন থেকে আপনার অ্যাপের স্থায়ী ঠিকানা — এটা সবসময় চালু থাকবে, ব্রাউজার/ডিভাইস যেকোনো জায়গা থেকে খোলা যাবে, এবং AI Studio বন্ধ থাকলেও কোনো প্রভাব পড়বে না।

এরপর থেকে, কোডে কোনো পরিবর্তন করে GitHub-এ পুশ করলেই (main ব্রাঞ্চে) সাইট নিজে থেকেই আপডেট হয়ে যাবে।

---

## ধাপ ৩ (ঐচ্ছিক): Google Drive Backup চালু করা

এটা না করলেও অ্যাপ পুরোপুরি কাজ করবে (localStorage দিয়ে) — শুধু "Connect Google Drive" বাটনটা "not set up" দেখাবে। Drive-এ ব্যাকআপ চালু করতে চাইলে:

### ৩.১ Google Cloud Console-এ প্রজেক্ট তৈরি

1. https://console.cloud.google.com এ যান, Google অ্যাকাউন্ট দিয়ে লগ-ইন করুন।
2. উপরে থেকে একটা নতুন প্রজেক্ট তৈরি করুন (যেমন নাম: `CINI Nutrition Tracker`)।
3. বাম মেনু থেকে **APIs & Services → Library**-তে গিয়ে **Google Drive API** সার্চ করে **Enable** করুন।

### ৩.২ OAuth Consent Screen সেটআপ

1. **APIs & Services → OAuth consent screen**-এ যান।
2. User Type: **External** সিলেক্ট করুন → Create।
3. App name, support email ইত্যাদি দিয়ে Save করুন (Scopes ধাপ ফাঁকা রেখে এগিয়ে যেতে পারেন)।
4. **Test users** ধাপে, যে Gmail(গুলো) দিয়ে এই অ্যাপ ব্যবহার করবেন (আপনার নিজের/স্টাফদের Gmail), সেগুলো যোগ করুন। (Testing মোডে সর্বোচ্চ ১০০ জন ব্যবহারকারী যোগ করা যায়, personal/team ব্যবহারের জন্য যথেষ্ট।)

### ৩.৩ OAuth Client ID তৈরি

1. **APIs & Services → Credentials → Create Credentials → OAuth client ID**।
2. Application type: **Web application**।
3. **Authorized JavaScript origins**-এ যোগ করুন:
   - `https://<আপনার-ইউজারনেম>.github.io` (ধাপ ২ থেকে পাওয়া ঠিকানার শুরুর অংশ, শেষে `/repo-name` ছাড়া)
   - `http://localhost:3000` (লোকাল টেস্টের জন্য, ঐচ্ছিক)
4. Create করলে একটা **Client ID** পাবেন (দেখতে অনেকটা `123456-abc.apps.googleusercontent.com`)।

### ৩.৪ Client ID কোডে যোগ করা

1. GitHub repository-তে **Settings → Secrets and variables → Actions → Variables** ট্যাবে যান।
2. **New repository variable** ক্লিক করুন:
   - Name: `VITE_GOOGLE_CLIENT_ID`
   - Value: (৩.৩ থেকে পাওয়া Client ID পেস্ট করুন)
3. Save করার পর, **Actions** ট্যাবে গিয়ে `Deploy to GitHub Pages` workflow-টা আবার চালান (Run workflow বাটনে ক্লিক করে), যাতে নতুন Client ID দিয়ে সাইট আবার বিল্ড হয়।

এবার সাইট রিফ্রেশ করলে Header-এ "Connect Google Drive" বাটন কাজ করবে। ক্লিক করলে Google সাইন-ইন পপ-আপ আসবে, অনুমতি দিলে ডেটা Google Drive-এর একটা লুকানো অ্যাপ-ফোল্ডারে সেভ হওয়া শুরু হবে (এই ফোল্ডার সাধারণ Drive-এ দেখা যায় না, এবং এই অ্যাপ আপনার অন্য কোনো Drive ফাইল দেখতে বা ছুঁতে পারবে না — শুধু নিজের ডেটার জন্য একটা আলাদা জায়গা)।

---

## সংক্ষেপে

| কী | কোথায় |
|---|---|
| অ্যাপের স্থায়ী লিংক | GitHub Pages (ধাপ ২ শেষে) |
| ডেটা রোজকার সেভ | ব্রাউজারের localStorage (auto) |
| ডেটা ব্যাকআপ/সিঙ্ক | Google Drive hidden app folder (ধাপ ৩ সেট করলে) |
| কোড আপডেট করলে সাইট আপডেট | নিজে থেকেই (GitHub Actions) |
