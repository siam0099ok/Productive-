PRODUCTIVE ANDROID APP - BUILD GUIDE

এই ফোল্ডারটি Android Studio/AndroidIDE-তে খোলার জন্য Android project।
এটি নিজে APK নয়; Android SDK/Gradle দিয়ে build করলে APK তৈরি হবে।

সহজ উপায় (GitHub Actions):
1. GitHub-এ একটি নতুন repository তৈরি করুন।
2. এই ZIP extract করে ভেতরের সব ফাইল repository-তে upload করুন।
3. Commit/push করুন।
4. Repository > Actions > "Build Productive APK" খুলুন।
5. Build শেষ হলে Artifacts থেকে "Productive-debug-APK" download করুন।
6. ZIP extract করে app-debug.apk ফোনে Install করুন।

লোকাল build:
- JDK 17 এবং Android SDK Platform 35 লাগবে।
- Project root-এ `gradle assembleDebug` চালান।
- APK: app/build/outputs/apk/debug/app-debug.apk

নোট:
- App-এর Mood, post ও habit data ফোনের app storage/browser WebView storage-এ থাকে।
- এটি debug APK; ব্যক্তিগত ব্যবহারের জন্য install করা যায়। Play Store release-এর জন্য আলাদা signing প্রয়োজন।
