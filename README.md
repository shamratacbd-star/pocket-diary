# পকেট ডায়েরি – ইনস্টল ও OneDrive সিঙ্ক গাইড

এই ফোল্ডারে যা আছে: `index.html` (পুরো অ্যাপ), `manifest.webmanifest`, `sw.js` (অফলাইনে চালানোর জন্য), `icons/` (সবুজ ডায়েরির আইকন)। আপনার কোনো ডেটা এই ফাইলগুলোতে নেই – ডেটা থাকে শুধু ফোনে আর আপনার OneDrive-এ।

---

## ধাপ ১ – GitHub Pages-এ অ্যাপ রাখা (একবার, ল্যাপটপে ১০ মিনিট)

1. https://github.com এ গিয়ে অ্যাকাউন্ট খুলুন (থাকলে সাইন-ইন করুন)। ইউজারনেমটা মনে রাখুন – ধরুন `shamrat`।
2. উপরে ডানে **+ › New repository**। Repository name: `pocket-diary`। **Public** বাছুন (ফ্রি Pages-এর জন্য দরকার; কোড পাবলিক হলেও আপনার ডেটা এখানে থাকে না)। **Create repository**।
3. নতুন পাতায় **uploading an existing file** লিংকে চাপুন। এই ফোল্ডারের সব কিছু (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md` এবং পুরো `icons` ফোল্ডার) টেনে এনে ছেড়ে দিন। নিচে **Commit changes**।
4. রিপোজিটরির **Settings › Pages**। *Source*: **Deploy from a branch**, *Branch*: **main**, ফোল্ডার **/(root)** › **Save**।
5. ১–২ মিনিট পর একই পাতায় ঠিকানা দেখাবে: `https://shamrat.github.io/pocket-diary/` – এটাই আপনার অ্যাপের ঠিকানা।

## ধাপ ২ – Microsoft-এ অ্যাপ রেজিস্টার করা (OneDrive সিঙ্কের জন্য, একবার)

আপনার OneDrive অফিসের (CODEC Microsoft 365), তাই নিজের CODEC অ্যাকাউন্টে করবেন।

1. https://entra.microsoft.com (অথবা https://portal.azure.com) এ CODEC ইমেইল দিয়ে সাইন-ইন করুন।
2. **Identity › Applications › App registrations › New registration**।
3. Name: `Pocket Diary`।
   Supported account types: **Accounts in this organizational directory only**।
   Redirect URI: প্ল্যাটফর্ম **Single-page application (SPA)**, ঠিকানা: `https://shamrat.github.io/pocket-diary/` (ধাপ ১-এর ঠিকানা হুবহু, শেষের `/` সহ)।
   **Register**।
4. Overview পাতা থেকে দুটো জিনিস কপি করে রাখুন: **Application (client) ID** আর **Directory (tenant) ID**।
5. বাম মেনু **API permissions › Add a permission › Microsoft Graph › Delegated permissions** – `Files.ReadWrite` আর `offline_access` টিক দিয়ে **Add permissions**।

**যদি "New registration" বাটন না থাকে বা পরে "Need admin approval" দেখায়:** CODEC-এর আইটি অ্যাডমিনকে বলুন – "Pocket Diary নামে একটা ব্যক্তিগত অ্যাপ রেজিস্টার করেছি / করতে চাই, শুধু আমার OneDrive-এ নিজের ফাইল লিখবে (Files.ReadWrite, delegated)। অনুমতি দিন।" অ্যাডমিন **Grant admin consent** চাপলেই হবে।

## ধাপ ৩ – ফোনে ইনস্টল

1. ফোনের **Chrome**-এ অ্যাপের ঠিকানা খুলুন।
2. উপরের **⋮** মেনু › **Install app** (অথবা **Add to Home screen** › Install)।
3. হোম স্ক্রিনে সবুজ ডায়েরির আইকন আসবে – এখন থেকে এখান থেকেই খুলবেন। ইন্টারনেট ছাড়াও চলবে।
4. প্রথমবার নাম, PIN দিন; রিকভারি কোড নিজের ইমেইলে পাঠিয়ে রাখুন।
5. (ঐচ্ছিক) Play Store-এর মতো APK ফাইল চাইলে https://www.pwabuilder.com এ অ্যাপের ঠিকানা দিয়ে Android প্যাকেজ বানানো যায়।

## ধাপ ৪ – OneDrive সংযুক্ত করা

1. অ্যাপে **সেটআপ › OneDrive – স্বয়ংক্রিয় সিঙ্ক**।
2. Client ID আর Tenant ID বসান। "শুধু ওয়াই-ফাইতে সিঙ্ক" চালু থাকলে মোবাইল ডেটায় সিঙ্ক হবে না।
3. **OneDrive সংযুক্ত করুন** › CODEC অ্যাকাউন্টে সাইন-ইন › অনুমতি দিন। অ্যাপে ফিরে এলে হোমের উপরে মেঘের চিহ্নে সবুজ বিন্দু দেখাবে।

এরপর যা হয়:
- প্রতিটি এন্ট্রির কয়েক সেকেন্ড পর, ওয়াই-ফাই থাকলে, OneDrive-এ যায়। অফলাইনে থাকলে জমে থাকে, নেট পেলে নিজে থেকে যায়।
- OneDrive-এ ফোল্ডার: `PocketDiary/pocket-diary-live.json` (সব ডেটা), `PocketDiary/photos/` (ডায়েরির ছবি), `PocketDiary/Archive/PocketDiary-FY2026-27.json` (অর্থবছর শেষ হলে সেই বছরের ডেটা আলাদা ফাইলে)।
- মেঘের বিন্দু: সবুজ = সিঙ্ক হয়েছে, হলুদ = হচ্ছে, ধূসর = ওয়াই-ফাই/নেটের অপেক্ষায়, লাল = আবার সাইন-ইন দরকার (চাপলেই সাইন-ইন হবে)।
- অফিসের অ্যাকাউন্টে নিরাপত্তার কারণে সংযোগ ২৪ ঘণ্টা পর নবায়ন লাগে। অ্যাপ খুললে নিজে থেকে চুপচাপ নবায়ন করার চেষ্টা করে; না পারলে লাল বিন্দু – একবার চাপলেই হবে। ডেটা ততক্ষণ ফোনে জমা থাকে, কিছু হারায় না।

## ফোন বদলালে

নতুন ফোনে ধাপ ৩ ও ৪ করুন › **সেটআপ › OneDrive থেকে ফেরত আনুন**। সব লেনদেন, সঞ্চয়, ডায়েরি আর ছবি ফিরে আসবে। (লক স্ক্রিনের নিজের ভিডিও/ছবি OneDrive-এ যায় না – আবার বাছাই করবেন।)

## আগের ফাইলের ডেটা আনতে

আগের `pocket-diary.html`-এ ডেটা থাকলে: সেখানে **সেটআপ › ব্যাকআপ ফাইল** › নতুন অ্যাপে **ফাইল থেকে ফেরত**।

## আপডেট

আমি নতুন সংস্করণ দিলে GitHub-এ শুধু `index.html` আবার আপলোড করবেন (Add file › Upload files › Commit)। পরের বার অ্যাপ খুললেই নতুনটা চলবে; ডেটা যেমন ছিল থাকবে।
