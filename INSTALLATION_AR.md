# دليل التثبيت - تطبيق متجر الحيوانات الأليفة المتميز

## 📱 نظرة عامة
تطبيق تجارة إلكترونية احترافي لبيع أغذية الحيوانات الأليفة مبني باستخدام Flutter مع تصميم عالمي فاخر.

## ✨ المميزات الرئيسية

### 🎨 التصميم المتميز
- خلفية بيضاء نظيفة مع ألوان حديثة (أخضر، برتقالي، أسود)
- تأثيرات Glassmorphism
- رسوم متحركة سلسة وتفاعلات دقيقة
- رسوم متحركة Lottie لتجربة مستخدم محسّنة
- زوايا مستديرة (16-24px) وظلال ناعمة
- خطوط متميزة باستخدام Google Fonts (Inter)
- دعم الوضع الداكن

### 🛍️ الميزات الأساسية
- **وضع الضيف**: تصفح المنتجات بدون تسجيل دخول
- **المصادقة**: تسجيل الدخول، إنشاء حساب، استعادة كلمة المرور
- **خدمات الموقع**: اكتشاف موقع المستخدم تلقائيًا
- **كتالوج المنتجات**: فئات (كلاب، قطط، طيور، أسماك، حيوانات صغيرة)
- **تفاصيل المنتج**: صور، مراجعات، معلومات تغذوية، منتجات ذات صلة
- **سلة التسوق**: إدارة الكمية، أكواد الخصم، ملخص الطلب
- **المفضلة**: حفظ المنتجات المفضلة
- **الدفع**: طرق دفع متعددة، إدارة العناوين
- **تتبع الطلبات**: تحديثات حالة الطلب في الوقت الفعلي
- **الإشعارات**: إشعارات فورية للعروض والتحديثات
- **إدارة الملف الشخصي**: تحرير الملف الشخصي، العناوين، الإعدادات
- **البحث**: بحث مباشر مع اقتراحات
- **العروض والخصومات**: تخفيضات سريعة، كوبونات، عروض موسمية

## 🚀 البدء

### المتطلبات الأساسية
```
- Flutter SDK (>=3.0.0)
- Dart SDK
- Android Studio أو VS Code
- Android SDK / Xcode (لنظام iOS)
```

### خطوات التثبيت

#### 1. استنساخ المستودع
```bash
git clone <repository-url>
cd premium_pet_store
```

#### 2. تثبيت الحزم
```bash
flutter pub get
```

#### 3. تشغيل التطبيق
```bash
flutter run
```

### إعداد Android

#### AndroidManifest.xml
أضف الأذونات التالية في `android/app/src/main/AndroidManifest.xml`:

```xml
<manifest>
    <!-- الأذونات -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    
    <application>
        <!-- Google Maps API Key -->
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="YOUR_GOOGLE_MAPS_API_KEY"/>
    </application>
</manifest>
```

### إعداد iOS

#### Info.plist
أضف المفاتيح التالية في `ios/Runner/Info.plist`:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>نحتاج إلى موقعك لتقديم خدمة توصيل دقيقة</string>

<key>NSLocationAlwaysUsageDescription</key>
<string>نحتاج إلى موقعك لتقديم خدمة توصيل دقيقة</string>
```

#### AppDelegate.swift
أضف Google Maps API Key في `ios/Runner/AppDelegate.swift`:

```swift
import GoogleMaps

GMSServices.provideAPIKey("YOUR_GOOGLE_MAPS_API_KEY")
```

## 📦 الحزم المستخدمة

### واجهة المستخدم والتصميم
- `google_fonts` - خطوط متميزة
- `flutter_svg` - دعم SVG
- `cached_network_image` - تحميل صور محسّن
- `shimmer` - تأثيرات التحميل
- `flutter_staggered_animations` - رسوم متحركة سلسة
- `smooth_page_indicator` - مؤشرات الصفحات
- `flutter_rating_bar` - تقييمات النجوم
- `badges` - شارات
- `lottie` - رسوم متحركة Lottie
- `carousel_slider` - عرض الشرائح

### إدارة الحالة
- `provider` - إدارة الحالة
- `get` - التنقل والحوارات

### التخزين والموقع
- `shared_preferences` - تخزين محلي
- `geolocator` - خدمات الموقع
- `geocoding` - البحث عن العناوين
- `google_maps_flutter` - دمج الخرائط

### الشبكة والAPI
- `dio` - عميل HTTP
- `http` - طلبات HTTP

### النماذج والتحقق
- `flutter_form_builder` - إدارة النماذج
- `form_field_validator` - التحقق من الإدخال

### أدوات مساعدة
- `intl` - الدولية
- `url_launcher` - فتح الروابط
- `share_plus` - مشاركة المحتوى
- `font_awesome_flutter` - مكتبة الأيقونات

## 🎨 نظام التصميم

### الألوان
- **الأساسي**: #2ECC71 (أخضر)
- **المساعد**: #FF6B35 (برتقالي)
- **الخلفية**: #FFFFFF (أبيض)
- **النص الأساسي**: #1A1A1A
- **النص الثانوي**: #757575

### الخطوط
- **عائلة الخط**: Inter (Google Fonts)
- **عرض كبير**: 32px، غامق
- **عرض متوسط**: 28px، غامق
- **عنوان**: 20px، شبه غامق
- **نص**: 16px، عادي
- **تعليق**: 12px، عادي

### التباعد
- صغير: 8px
- متوسط: 16px
- كبير: 24px
- كبير جدًا: 32px

### نصف القطر الحدودي
- صغير: 8px
- متوسط: 16px
- كبير: 24px

## 📂 هيكل المشروع

```
lib/
├── main.dart
├── models/              # نماذج البيانات
│   ├── user.dart
│   ├── product.dart
│   ├── cart_item.dart
│   └── order.dart
├── providers/           # موفري الحالة
│   ├── auth_provider.dart
│   ├── cart_provider.dart
│   ├── wishlist_provider.dart
│   └── theme_provider.dart
├── screens/             # شاشات التطبيق
│   ├── splash_screen.dart
│   ├── auth/           # شاشات المصادقة
│   ├── home/           # الشاشة الرئيسية
│   ├── product/        # تفاصيل المنتج
│   ├── cart/           # السلة والدفع
│   ├── profile/        # الملف الشخصي
│   ├── wishlist/       # المفضلة
│   └── notifications/  # الإشعارات
├── widgets/             # عناصر واجهة قابلة لإعادة الاستخدام
│   ├── product_card.dart
│   └── premium_button.dart
├── utils/               # أدوات مساعدة
│   ├── app_theme.dart
│   └── constants.dart
└── data/                # بيانات وهمية
    └── mock_data.dart
```

## 🔧 التكوين

### تكوين API
قم بتحديث عناوين URL للAPI في `lib/utils/constants.dart`:

```dart
static const String baseUrl = 'YOUR_API_URL';
static const String imageBaseUrl = 'YOUR_CDN_URL';
```

### مفتاح Google Maps API
1. احصل على مفتاح API من [Google Cloud Console](https://console.cloud.google.com/)
2. قم بتفعيل Maps SDK for Android و iOS
3. أضف المفتاح في الملفات المذكورة أعلاه

## 📱 الشاشات المتضمنة

✅ 1. شاشة البداية (Splash)
✅ 2. المتجر الرئيسي (وضع الضيف)
✅ 3. تسجيل الدخول
✅ 4. إنشاء حساب
✅ 5. نسيت كلمة المرور
✅ 6. إذن الموقع
✅ 7. المتجر الرئيسي (مصادق)
✅ 8. تفاصيل المنتج
✅ 9. سلة التسوق
✅ 10. الدفع
✅ 11. نجاح الطلب
✅ 12. الإشعارات
✅ 13. المفضلة
✅ 14. الملف الشخصي
✅ 15. تاريخ الطلبات
✅ 16. اتصل بنا
✅ 17. سياسة الخصوصية
✅ 18. الشروط والأحكام
✅ 19. البحث
✅ 20. العروض والخصومات
✅ 21. حالات الفراغ
✅ 22. حالات التحميل
✅ 23. حالات الخطأ

## 🎯 حالة تنفيذ المميزات

- ✅ نظام المصادقة
- ✅ كتالوج المنتجات
- ✅ سلة التسوق
- ✅ المفضلة
- ✅ البحث والتصفية
- ✅ إدارة الطلبات
- ✅ إدارة الملف الشخصي
- ✅ الوضع الداكن
- ✅ تصميم متجاوب
- ✅ رسوم متحركة سلسة
- 🚧 تكامل الدفع (جاهز للتنفيذ)
- 🚧 إشعارات فورية (جاهز لـ Firebase)
- 🚧 تتبع الطلبات في الوقت الفعلي (جاهز للخادم)

## 🐛 استكشاف الأخطاء وإصلاحها

### خطأ في تثبيت الحزم
```bash
flutter clean
flutter pub get
```

### مشاكل الموقع
- تأكد من إضافة الأذونات في AndroidManifest.xml و Info.plist
- تحقق من تفعيل خدمات الموقع على الجهاز

### أخطاء البناء
```bash
cd android
./gradlew clean
cd ..
flutter build apk
```

## 📞 الدعم والمساعدة

للحصول على المساعدة:
- البريد الإلكتروني: support@premiumpetstore.com
- الوثائق: راجع ملف README.md الرئيسي

## 📄 الترخيص

هذا المشروع مرخص بموجب ترخيص MIT.

---

صُنع بـ ❤️ باستخدام Flutter
