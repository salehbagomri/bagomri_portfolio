# مسودات مقالات المرحلة 2 - بانتظار مراجعة صالح

هذه خمسة مقالات عربية أصلية كتبت كمسودات لمراجعة صالح وتحريره قبل أي نشر.
المقالات الحية في الموقع تأتي من مجموعة `articles` في Firestore، وهذه الملفات
ليست منشورة ولا تصل إلى الموقع: مجلد `content/` مستثنى من نشر Firebase Hosting
في `firebase.json`.

## الملفات

- `mikrotik-hotspot-management-yemen.json` - إدارة شبكة هوت سبوت MikroTik في اليمن
- `starlink-hadhramaut-practical-experience.json` - Starlink في حضرموت
- `flutter-to-react-native-yemeni-developer.json` - من Flutter إلى React Native
- `blood-bank-app-free-backend.json` - بناء تطبيق بنك دم بلا خادم مدفوع
- `google-play-individual-developer-yemen.json` - النشر على Google Play كمطور فردي من اليمن

كل ملف يطابق حقول مستند المقال في Firestore: slug وtitleAr وtitleEn
وexcerptAr وexcerptEn وcontentAr وcontentEn وcategory وcategoryLabelAr
وcategoryLabelEn وreadTime وauthor وcoverImage وpublished.
قيمة `published` هي false، و`contentEn` فارغة لأن المقالات عربية أولاً،
والموقع يعرض النص العربي عند غياب الإنجليزي. `coverImage` فارغة وتحتاج
صورة غلاف قبل النشر إن أردت.

## طريقة الإدخال بعد المراجعة

الخيار الأول - لوحة الإدارة: افتح `/admin` في الموقع، وأنشئ مقالاً جديداً،
والصق الحقول من ملف JSON: العنوانان، الرابط slug، التصنيف ووسماه، وقت
القراءة، المقتطفان، والمحتوى العربي في حقل المحتوى. اتركه مسودة أولاً،
راجعه في المعاينة، ثم فعّل النشر.

الخيار الثاني - إدخال مباشر في Firestore: أنشئ مستنداً في مجموعة
`articles` بالحقول نفسها، وأضف `publishedAt` و`updatedAt` كطوابع زمنية،
واجعل `published` بقيمة true عند الجاهزية فقط.

بعد نشر أي مقال، أعد نشر الموقع أو شغّل `node generate-sitemap.js` ليدخل
رابطه في sitemap.xml، ثم أرسل sitemap المحدث في Search Console.

## ملاحظات

- لا تنشر المقالات الخمسة دفعة واحدة إن أردت تدرجاً طبيعياً؛ مقال أو
  مقالان أسبوعياً أفضل للفهرسة ولمراجعة AdSense.
- راجع كل مقال بصوتك قبل النشر: هذه مسودات مبنية على خبرتك الموثقة،
  لكن اللمسة الأخيرة والتحقق من كل ادعاء مسؤوليتك.
- مواضع الإعلان ما زالت بقيمة AUTO وتحتاج معرّفات وحدات AdSense حقيقية
  قبل طلب المراجعة.
