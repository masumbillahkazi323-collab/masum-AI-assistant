Masum AI Assistant — Android project

এই অ্যাপটি একটি floating Chat Head। সবুজ AI বুদবুদে চাপ দিলে ফোনে ChatGPT অ্যাপ ইনস্টল থাকলে সেটি খুলবে; না থাকলে https://chatgpt.com/ ব্রাউজারে খুলবে।

গুরুত্বপূর্ণ:
- এটি OpenAI-এর অফিসিয়াল অ্যাপ নয়।
- এটি আলাদা AI মডেল চালায় না এবং নিজস্ব চ্যাট উইন্ডোতে API দিয়ে কথা বলে না।
- API Key প্রয়োজন নেই; তবে ChatGPT ব্যবহার করতে ইন্টারনেট ও আপনার ChatGPT অ্যাকাউন্ট/সেশন প্রয়োজন।
- Android 10 (API 29) বা পরবর্তী সংস্করণ লক্ষ্য করে তৈরি।
- প্রথমবার অ্যাপ চালিয়ে “Chat Head চালু করুন” চাপুন এবং “Display over other apps / অন্যান্য অ্যাপের ওপর প্রদর্শন” অনুমতি দিন।
- Android 13 বা পরবর্তী সংস্করণে নোটিফিকেশন অনুমতি/সেটিংসের প্রয়োজন হতে পারে।

APK তৈরি:
1. এই প্রজেক্টটি GitHub-এ নতুন repository হিসেবে আপলোড করুন।
2. Actions ট্যাবে “Build Android APK” workflow চালান (অথবা main branch-এ push করুন)।
3. Workflow শেষ হলে Artifacts থেকে “Masum-AI-Assistant-APK” ডাউনলোড করুন।
4. ZIP খুলে app-debug.apk ফোনে নিয়ে ইনস্টল করুন। অজানা উৎস থেকে ইনস্টলের অনুমতি দিতে হতে পারে।

Android Studio-তে খুলতে হলে project root ফোল্ডারটি Open করুন এবং Gradle sync/build করুন।
