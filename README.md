# Personal Hisab Pro — Android APK (GitHub Actions Build)

**Personal Hisab Pro** एक संपूर्ण Offline + Online एंड्रॉइड हिसाब-किताब ऐप है, जिसे आप बिना Android Studio इंस्टॉल किए सीधे **GitHub** की मदद से `.apk` में बदल सकते हैं।

## मुख्य सुविधाएँ (Features)
1. **अलग-अलग व्यक्तियों के मुख्य खाते (Master Accounts):** असीमित मुख्य खाते बनाएँ और बदलें।
2. **एक मुख्य खाते के नीचे 5, 10 या अधिक सदस्य:** एक-एक करके या एक साथ (Bulk Add) 5, 10, 50+ सदस्य जोड़ें।
3. **फिक्स और अलग-अलग मासिक रकम (Fixed & Variable Monthly Fee):** प्रत्येक सदस्य के लिए Fixed या हर महीने अलग-अलग राशि सेट करें।
4. **कितने महीने का बकाया और कितना भुगतान हुआ:** स्वतः मासिक गणना (कुल महीने, भरे गए महीने, बकाया महीने और बकाया महीनों के नाम)।
5. **किस्तों में भुगतान की एंट्री (Installment Entries):** आंशिक (Partial) या पूरी किस्त दर्ज करें (Auto FIFO या किसी विशेष महीने के लिए)।
6. **व्यक्तिगत और सामूहिक खर्च (Personal & Group Expenses):** सामूहिक खर्च (कुल फंड से घटता है व प्रति सदस्य हिस्सा दिखाता है) और व्यक्तिगत खर्च (अलग ट्रैक होता है)।
7. **कुल जमा, बकाया, खर्च और शेष राशि:** डैशबोर्ड पर लाइव सारांश।
8. **Cash, UPI और Bank विकल्प:** प्रत्येक माध्यम का अलग-अलग शेष (Cash शेष, UPI शेष, Bank शेष)।
9. **Excel और PDF रिपोर्ट:** 100% Offline `.xls` Excel फाइल और A4 प्रिंट/PDF रिपोर्ट।
10. **PIN लॉक और Google Drive बैकअप:** 4-अंकों का PIN लॉक, Google Drive ऑनलाइन सिंक और Offline JSON बैकअप/रीस्टोर।
11. **Offline और Online उपयोग:** बिना इंटरनेट के भी पूरी तरह काम करता है।

---

## GitHub से APK कैसे बनाएँ? (3 आसान स्टेप)

1. **GitHub पर नया Repository बनाएँ:**
   - [github.com](https://github.com) पर लॉगिन करें और **New Repository** (जैसे `personal-hisab-pro`) बनाएँ।
2. **इस ZIP की सभी फाइलें अपलोड करें:**
   - ZIP को Extract करें और अंदर की सभी फाइलें (`package.json`, `capacitor.config.json`, `www/` फोल्डर, और `.github/workflows/build-apk.yml`) अपने GitHub Repository में Upload/Push करें।
   - *(ध्यान दें: `.github/workflows/build-apk.yml` फाइल जरूर अपलोड होनी चाहिए।)*
3. **APK डाउनलोड करें:**
   - GitHub Repository के **Actions** टैब में जाएँ → **Build Personal Hisab Pro APK** वर्कफ़्लो पर क्लिक करें।
   - लगभग 3–4 मिनट में बिल्ड पूरा होने पर नीचे **Artifacts** सेक्शन में **`Personal-Hisab-Pro-APK`** पर क्लिक करके `.apk` डाउनलोड करें और अपने फ़ोन में इंस्टॉल करें!
