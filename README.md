# বাজার তালিকা — APK বানানোর নিয়ম (Capacitor)

## আগে যা লাগবে
- Node.js (সংস্করণ ১৮ বা তার উপরে)
- Android Studio (এর সাথে Android SDK ও JDK আসে)

## ধাপ
1. এই ফোল্ডারে টার্মিনাল খুলে চালান:
   npm install
2. অ্যান্ড্রয়েড প্রজেক্ট যোগ করুন (একবারই):
   npx cap add android
3. অ্যাপের ফাইল সিঙ্ক করুন:
   npx cap sync android
4. APK বানান — দুইভাবে করা যায়:
   - Android Studio দিয়ে: npx cap open android, তারপর Build > Build Bundle(s) / APK(s) > Build APK(s)
   - কমান্ড দিয়ে: cd android && ./gradlew assembleDebug (Windows এ gradlew.bat assembleDebug)
5. APK পাবেন এখানে:
   android/app/build/outputs/apk/debug/app-debug.apk
   এটা ফোনে পাঠিয়ে ইনস্টল করুন (Unknown sources চালু করতে হতে পারে)।

## অ্যাপ বদলাতে চাইলে
www/index.html ফাইল এডিট করুন, তারপর npx cap sync android চালিয়ে আবার APK বানান।

## নাম ও আইডি বদলানো
capacitor.config.json এ appId (যেমন com.tomar.bazar) ও appName বদলান। Play Store এ দিতে চাইলে appId আলাদা ও অনন্য রাখুন এবং Release (signed) APK/AAB বানান।

## আইকন
অ্যাপের আইকন বদলাতে: npm i -D @capacitor/assets, তারপর assets/icon.png (১০২৪x১০২৪) রেখে npx capacitor-assets generate --android চালান।

## মনে রাখবেন
- তালিকা ফোনের ভেতরেই (localStorage) সংরক্ষিত থাকে।
- ইন্টারনেট না থাকলে Google Fonts লোড হবে না, তখন ফোনের নিজস্ব বাংলা ফন্ট দেখাবে। অ্যাপ ঠিকই চলবে।
