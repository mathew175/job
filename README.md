# 🐾 Premium Pet Store - متجر الحيوانات الأليفة

تطبيق احترافي وكامل لمتجر الحيوانات الأليفة مع نسختين:
- 🌐 **نسخة الويب**: جاهزة 100% وتعمل بدون تثبيت
- 📱 **نسخة Flutter**: تطبيق موبايل متقدم (23+ شاشة)

---

## 🚀 **بدء سريع - النسخة الويب** (الموصى بها!)

### تشغيل فوري بدون تثبيت:
```
1. انقر نقراً مزدوجاً على: START_WEB.bat
   أو
2. افتح: web/index.html في المتصفح
```

**✅ جاهز للعمل الآن!** لا حاجة لتثبيت Flutter أو أي شيء آخر.

### 🌐 ميزات النسخة الويب (مكتملة 100%):
- ✅ شاشة بداية مع أنيميشن جميل
- ✅ 8 منتجات حقيقية
- ✅ نظام تسجيل دخول كامل
- ✅ سلة تسوق وظيفية
- ✅ نظام المفضلة (Wishlist)
- ✅ الحساب الشخصي مع قوائم منظمة
- ✅ إدارة الطلبات
- ✅ الدفع والشراء
- ✅ 15+ أنيميشن احترافية
- ✅ تصميم متجاوب (موبايل + تابلت + كمبيوتر)
- ✅ واجهة عربية كاملة

### 📚 وثائق النسخة الويب:
- 📖 [دليل النسخة الويب](web/README_WEB.md)
- ✨ [الميزات المكتملة](web/COMPLETED_FEATURES_AR.md)
- 🧪 [دليل الاختبار السريع](web/QUICK_TEST_AR.md)
- 🆕 [آخر التحديثات](web/WHATS_NEW.md)

---

## 📱 النسخة Flutter (للمطورين)

A world-class, premium pet food e-commerce mobile application built with Flutter. Features a luxurious, modern UI inspired by industry leaders like Apple, Airbnb, and Stripe.

## ✨ Features

### 🎨 Premium Design
- Clean white background with modern green, orange, and black accents
- Glassmorphism effects
- Smooth micro-interactions and animations
- Lottie animations for enhanced UX
- Rounded corners (16-24px) and soft shadows
- Premium typography with Google Fonts (Inter)
- Dark mode support

### 🛍️ Core Features
- **Guest Mode**: Browse products without login
- **Authentication**: Login, Register, Forgot Password
- **Location Services**: Auto-detect user location
- **Product Catalog**: Categories (Dogs, Cats, Birds, Fish, Small Pets)
- **Product Details**: Images, reviews, nutrition info, related products
- **Shopping Cart**: Quantity management, promo codes, order summary
- **Wishlist**: Save favorite products
- **Checkout**: Multiple payment methods, address management
- **Order Tracking**: Real-time order status updates
- **Notifications**: Push notifications for offers and updates
- **Profile Management**: Edit profile, addresses, settings
- **Search**: Live search with suggestions
- **Offers & Discounts**: Flash sales, coupons, seasonal offers

## 📱 Screens Included

1. ✅ Splash Screen
2. ✅ Home Store (Guest Mode)
3. ✅ Login Screen
4. ✅ Registration Screen
5. ✅ Forgot Password
6. ✅ Location Permission
7. ✅ Home Store (Authenticated)
8. ✅ Product Details
9. ✅ Shopping Cart
10. ✅ Checkout
11. ✅ Order Success
12. ✅ Notifications
13. ✅ Wishlist
14. ✅ Profile
15. ✅ Order History
16. ✅ Contact Us
17. ✅ Privacy Policy
18. ✅ Terms & Conditions
19. ✅ Search
20. ✅ Offers & Discounts
21. ✅ Empty States
22. ✅ Loading States
23. ✅ Error States

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.0.0)
- Dart SDK
- Android Studio / VS Code
- Android SDK / Xcode (for iOS)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd premium_pet_store
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

## 📦 Dependencies

### UI & Design
- `google_fonts` - Premium typography
- `flutter_svg` - SVG support
- `cached_network_image` - Optimized image loading
- `shimmer` - Skeleton loading effects
- `flutter_staggered_animations` - Smooth animations
- `smooth_page_indicator` - Page indicators
- `flutter_rating_bar` - Star ratings
- `badges` - Badge widgets
- `lottie` - Lottie animations
- `animations` - Material animations

### State Management
- `provider` - State management
- `get` - Navigation & dialogs

### Storage & Location
- `shared_preferences` - Local storage
- `geolocator` - Location services
- `geocoding` - Address lookup
- `google_maps_flutter` - Maps integration

### Network & API
- `dio` - HTTP client
- `http` - HTTP requests

### Forms & Validation
- `flutter_form_builder` - Form management
- `form_field_validator` - Input validation

### Utils
- `intl` - Internationalization
- `url_launcher` - Launch URLs
- `share_plus` - Share functionality
- `font_awesome_flutter` - Icon library

## 🎨 Design System

### Colors
- **Primary**: #2ECC71 (Green)
- **Accent**: #FF6B35 (Orange)
- **Background**: #FFFFFF (White)
- **Text Primary**: #1A1A1A
- **Text Secondary**: #757575

### Typography
- **Font Family**: Inter (Google Fonts)
- **Display Large**: 32px, Bold
- **Display Medium**: 28px, Bold
- **Headline**: 20px, SemiBold
- **Body**: 16px, Regular
- **Caption**: 12px, Regular

### Spacing
- Small: 8px
- Medium: 16px
- Large: 24px
- XLarge: 32px

### Border Radius
- Small: 8px
- Medium: 16px
- Large: 24px

## 📂 Project Structure

```
lib/
├── main.dart
├── models/
│   ├── user.dart
│   ├── product.dart
│   ├── cart_item.dart
│   └── order.dart
├── providers/
│   ├── auth_provider.dart
│   ├── cart_provider.dart
│   ├── wishlist_provider.dart
│   └── theme_provider.dart
├── screens/
│   ├── splash_screen.dart
│   ├── auth/
│   │   ├── login_screen.dart
│   │   ├── register_screen.dart
│   │   └── forgot_password_screen.dart
│   ├── home/
│   │   ├── home_screen.dart
│   │   └── widgets/
│   ├── product/
│   │   └── product_detail_screen.dart
│   ├── cart/
│   │   ├── cart_screen.dart
│   │   └── checkout_screen.dart
│   ├── profile/
│   │   └── profile_screen.dart
│   ├── wishlist/
│   │   └── wishlist_screen.dart
│   └── notifications/
│       └── notifications_screen.dart
├── widgets/
│   ├── product_card.dart
│   └── premium_button.dart
├── utils/
│   ├── app_theme.dart
│   └── constants.dart
└── data/
    └── mock_data.dart
```

## 🔧 Configuration

### API Configuration
Update the API URLs in `lib/utils/constants.dart`:

```dart
static const String baseUrl = 'YOUR_API_URL';
static const String imageBaseUrl = 'YOUR_CDN_URL';
```

### Google Maps API
Add your Google Maps API key in:
- **Android**: `android/app/src/main/AndroidManifest.xml`
- **iOS**: `ios/Runner/AppDelegate.swift`

## 📚 Additional Documentation

### English Documentation
- 🚀 [Quick Start Guide](QUICKSTART.md) - Get started in 5 minutes
- 📦 [Deployment Guide](DEPLOYMENT.md) - Production deployment
- 📁 [Project Structure](PROJECT_STRUCTURE.md) - Code organization
- 📝 [TODO List](TODO.md) - Future improvements

### Arabic Documentation (الوثائق العربية)
- 📖 [Arabic Installation Guide](INSTALLATION_AR.md) - دليل التثبيت التفصيلي
- ✨ [Features List (Arabic)](FEATURES_AR.md) - قائمة المميزات الكاملة
- 🚀 [Quick Start (Arabic)](QUICKSTART_AR.md) - دليل البدء السريع
- 📋 [Project Summary (Arabic)](SUMMARY_AR.md) - ملخص المشروع الشامل

## 🎯 Features Implementation Status

- ✅ Authentication System
- ✅ Product Catalog
- ✅ Shopping Cart
- ✅ Wishlist
- ✅ Search & Filter
- ✅ Order Management
- ✅ Profile Management
- ✅ Dark Mode
- ✅ Responsive Design
- ✅ Smooth Animations
- 🚧 Payment Integration (Ready for implementation)
- 🚧 Push Notifications (Ready for Firebase)
- 🚧 Real-time Order Tracking (Ready for backend)

## 📸 Screenshots

_Add screenshots here after running the app_

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👨‍💻 Author

Premium Pet Store Team

## 🙏 Acknowledgments

- Design inspiration: Apple, Airbnb, Stripe
- Icons: Material Icons, Font Awesome
- Images: Unsplash (placeholder images)
- Animations: LottieFiles

## 📞 Support

For support, email support@premiumpetstore.com or join our Slack channel.

---

Made with ❤️ using Flutter
