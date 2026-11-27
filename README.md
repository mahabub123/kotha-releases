# কথা (Kotha)

macOS-এর মেনু বার অ্যাপ। এক ক্লিকে (বা ⌃⌥Space চেপে) কথা বলুন, Kotha সেটা বাংলা বা English লেখায় রূপান্তর করে ক্লিপবোর্ডে কপি করে দেয়। তারপর যেকোনো অ্যাপে ⌘V দিলেই লেখা বসে যায়।

## ডাউনলোড

👉 [**সর্বশেষ রিলিজ থেকে `Kotha-x.y.dmg` নামান**](../../releases/latest)

দরকার: macOS 13 (Ventura) বা নতুন, Apple Silicon বা Intel Mac, আর একটা Google Gemini বা OpenAI API key।

## ইনস্টল

1. DMG খুলুন, তারপর **Kotha** আইকন টেনে **Applications** ফোল্ডারে ছেড়ে দিন।
2. Applications থেকে Kotha খুলুন। প্রথমবার macOS বলবে অ্যাপটা "যাচাই করা যায়নি", কারণ এটা Apple Developer ID দিয়ে সাইন করা নয়। একবার অনুমতি দিন:
   - **macOS 15 বা নতুন:** "Done" চাপুন → System Settings → Privacy & Security → নিচে "Kotha was blocked…" → **Open Anyway**
   - **macOS 13 / 14:** Kotha-তে ডান-ক্লিক → **Open** → **Open**
   - অথবা Terminal-এ: `xattr -dr com.apple.quarantine /Applications/Kotha.app`
3. মেনু বারে মাইকের আইকন আসবে (Dock-এ নয়)। আইকন → **Settings** → API key দিন।
4. প্রথম রেকর্ডে মাইকের অনুমতি চাইলে **Allow** দিন।

## গোপনীয়তা

- API key থাকে শুধু আপনার Mac-এর Keychain-এ।
- অডিও সরাসরি আপনার বেছে নেওয়া প্রোভাইডারে (Google বা OpenAI) যায়; আমাদের কোনো সার্ভার নেই।
- রেকর্ড করা অডিও প্রসেস হওয়ার সাথে সাথে মুছে যায়।

---

*Kotha is a macOS menu bar voice-to-text app (Bangla/English). Download the DMG from [Releases](../../releases/latest), drag Kotha to Applications, and on first launch allow it via System Settings → Privacy & Security → Open Anyway.*
