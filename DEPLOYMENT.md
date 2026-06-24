# Deployment Guide - Premium Pet Store App

## 📦 Building the App

### Android APK (Debug)
```bash
flutter build apk --debug
```

### Android APK (Release)
```bash
flutter build apk --release
```

### Android App Bundle (For Play Store)
```bash
flutter build appbundle --release
```

### iOS (Release)
```bash
flutter build ios --release
```

## 🔐 Code Signing

### Android

#### 1. Generate Keystore
```bash
keytool -genkey -v -keystore ~/premium-pet-store-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias premium-pet-store
```

#### 2. Create key.properties
Create `android/key.properties`:
```properties
storePassword=<your-store-password>
keyPassword=<your-key-password>
keyAlias=premium-pet-store
storeFile=<path-to-your-keystore>
```

#### 3. Configure build.gradle
In `android/app/build.gradle`:

```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}

android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

### iOS

Use Xcode for code signing:
1. Open `ios/Runner.xcworkspace` in Xcode
2. Select Runner in the project navigator
3. Go to Signing & Capabilities
4. Select your Team
5. Xcode will automatically generate certificates

## 📱 App Store Submission

### Google Play Store

#### 1. Prepare Assets
- App icon (512x512)
- Feature graphic (1024x500)
- Screenshots (various sizes)
- Privacy policy URL
- App description

#### 2. Create App Bundle
```bash
flutter build appbundle --release
```

#### 3. Upload to Play Console
1. Go to Google Play Console
2. Create new application
3. Fill in store listing
4. Upload app bundle
5. Complete content rating
6. Set pricing & distribution
7. Submit for review

### Apple App Store

#### 1. Prepare Assets
- App icon (1024x1024)
- Screenshots for all devices
- Privacy policy URL
- App description

#### 2. Build for iOS
```bash
flutter build ios --release
```

#### 3. Archive in Xcode
1. Open project in Xcode
2. Product > Archive
3. Wait for archive to complete

#### 4. Upload to App Store Connect
1. Open Organizer
2. Select archive
3. Click Distribute App
4. Follow the wizard

## 🔧 Environment Configuration

### Production API URLs
Update in `lib/utils/constants.dart`:
```dart
static const String baseUrl = 'https://api.premiumpetstore.com';
static const String imageBaseUrl = 'https://cdn.premiumpetstore.com';
```

### Firebase Configuration (Optional)
1. Create Firebase project
2. Add Android app
3. Download `google-services.json`
4. Place in `android/app/`
5. Add iOS app
6. Download `GoogleService-Info.plist`
7. Place in `ios/Runner/`

## 🧪 Pre-Deployment Checklist

- [ ] Remove all debug code
- [ ] Update app version in `pubspec.yaml`
- [ ] Test on multiple devices
- [ ] Test all payment flows
- [ ] Verify API endpoints
- [ ] Check app permissions
- [ ] Test deep links
- [ ] Verify push notifications
- [ ] Check analytics integration
- [ ] Review app store guidelines
- [ ] Prepare marketing materials
- [ ] Test crash reporting
- [ ] Verify data encryption
- [ ] Review privacy policy
- [ ] Test user authentication flows

## 📊 Analytics Setup (Optional)

### Firebase Analytics
```yaml
# pubspec.yaml
dependencies:
  firebase_analytics: ^latest_version
  firebase_core: ^latest_version
```

### Google Analytics
Configure in Firebase Console

## 🚨 Crash Reporting (Optional)

### Firebase Crashlytics
```yaml
# pubspec.yaml
dependencies:
  firebase_crashlytics: ^latest_version
```

## 🔔 Push Notifications (Optional)

### Firebase Cloud Messaging
```yaml
# pubspec.yaml
dependencies:
  firebase_messaging: ^latest_version
```

## 🌐 Backend Integration

### API Integration
1. Update base URLs
2. Add authentication tokens
3. Implement error handling
4. Add request interceptors
5. Implement retry logic

### Payment Gateway
1. Integrate Stripe/PayPal/etc
2. Add API keys
3. Test sandbox mode
4. Enable production mode

## 📈 Post-Deployment

### Monitoring
- Monitor crash reports
- Track user analytics
- Review user feedback
- Monitor API performance
- Track conversion rates

### Updates
- Plan regular updates
- Fix bugs promptly
- Add new features
- Improve performance
- Update dependencies

## 🔄 CI/CD (Optional)

### GitHub Actions
Create `.github/workflows/flutter.yml`:

```yaml
name: Flutter CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: subosito/flutter-action@v2
    - run: flutter pub get
    - run: flutter analyze
    - run: flutter test
    - run: flutter build apk
```

## 📞 Support

For deployment issues:
- Email: dev@premiumpetstore.com
- Documentation: Check README.md

---

Good luck with your deployment! 🚀
