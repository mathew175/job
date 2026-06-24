# 📱 دليل تثبيت Flutter على Windows

## الخطوة 1: تحميل Flutter

1. اذهب إلى: https://docs.flutter.dev/get-started/install/windows
2. حمّل Flutter SDK
3. استخرج الملف إلى مجلد (مثال: `C:\flutter`)

## الخطوة 2: إضافة Flutter لمتغيرات البيئة

1. افتح **إعدادات النظام** → **خصائص النظام المتقدمة**
2. اضغط **متغيرات البيئة**
3. في قسم **متغيرات المستخدم**، اختر **Path** واضغط **تحرير**
4. اضغط **جديد** وأضف: `C:\flutter\bin`
5. اضغط **موافق**

## الخطوة 3: التحقق من التثبيت

افتح **Command Prompt** جديد واكتب:
```bash
flutter doctor
```

## الخطوة 4: تشغيل المشروع

```bash
# انتقل لمجلد المشروع
cd C:\Users\Workstation\Downloads\job2

# ثبت التبعيات
flutter pub get

# فعّل الويب
flutter config --enable-web

# شغل على Chrome
flutter run -d chrome
```

## ⏱️ الوقت المتوقع
- تحميل Flutter: 5-10 دقائق
- التثبيت والإعداد: 5 دقائق
- تشغيل المشروع: 2 دقيقة

## ✅ بعد التثبيت
المشروع سيعمل على: `http://localhost:XXXX`

---

## 🚀 طريقة سريعة بديلة

إذا كنت تريد رؤية التطبيق فقط بدون تثبيت:

### استخدم Android Studio
1. حمّل Android Studio: https://developer.android.com/studio
2. ثبت Flutter Plugin من الإضافات
3. افتح المشروع
4. اضغط Run

---

## 📞 تحتاج مساعدة؟

**الفيديوهات التعليمية:**
- تثبيت Flutter على Windows: https://www.youtube.com/watch?v=VFDbZk2xhO4
- تشغيل أول تطبيق Flutter: https://www.youtube.com/watch?v=1xipg02Wu8s

**الروابط المفيدة:**
- موقع Flutter الرسمي: https://flutter.dev
- دليل التثبيت: https://docs.flutter.dev/get-started/install
