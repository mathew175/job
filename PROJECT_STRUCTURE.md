# 📁 Project Structure - Premium Pet Store

## Complete File Structure

```
premium_pet_store/
│
├── android/                          # Android native code
│   ├── app/
│   │   └── src/
│   │       └── main/
│   │           └── AndroidManifest.xml
│   └── build.gradle
│
├── ios/                              # iOS native code
│   ├── Runner/
│   │   ├── Info.plist
│   │   └── AppDelegate.swift
│   └── Podfile
│
├── lib/                              # Flutter application code
│   ├── main.dart                     # App entry point
│   │
│   ├── models/                       # Data models
│   │   ├── user.dart                 # User model
│   │   ├── product.dart              # Product model
│   │   ├── cart_item.dart            # Cart item model
│   │   └── order.dart                # Order model
│   │
│   ├── providers/                    # State management
│   │   ├── auth_provider.dart        # Authentication state
│   │   ├── cart_provider.dart        # Shopping cart state
│   │   ├── wishlist_provider.dart    # Wishlist state
│   │   └── theme_provider.dart       # Theme state
│   │
│   ├── screens/                      # Application screens
│   │   ├── splash_screen.dart        # Splash screen
│   │   │
│   │   ├── auth/                     # Authentication screens
│   │   │   ├── login_screen.dart
│   │   │   ├── register_screen.dart
│   │   │   └── forgot_password_screen.dart
│   │   │
│   │   ├── location/                 # Location screens
│   │   │   └── location_permission_screen.dart
│   │   │
│   │   ├── home/                     # Home screens
│   │   │   ├── home_screen.dart
│   │   │   └── widgets/
│   │   │       ├── home_tab.dart
│   │   │       ├── categories_tab.dart
│   │   │       └── search_tab.dart
│   │   │
│   │   ├── product/                  # Product screens
│   │   │   └── product_detail_screen.dart
│   │   │
│   │   ├── cart/                     # Shopping cart screens
│   │   │   ├── cart_screen.dart
│   │   │   ├── checkout_screen.dart
│   │   │   └── order_success_screen.dart
│   │   │
│   │   ├── wishlist/                 # Wishlist screens
│   │   │   └── wishlist_screen.dart
│   │   │
│   │   ├── profile/                  # Profile screens
│   │   │   └── profile_screen.dart
│   │   │
│   │   └── notifications/            # Notification screens
│   │       └── notifications_screen.dart
│   │
│   ├── widgets/                      # Reusable widgets
│   │   ├── product_card.dart         # Product card widget
│   │   └── premium_button.dart       # Custom button widget
│   │
│   ├── utils/                        # Utilities
│   │   ├── app_theme.dart            # App theme & colors
│   │   └── constants.dart            # App constants
│   │
│   └── data/                         # Data & API
│       └── mock_data.dart            # Sample data
│
├── assets/                           # Static assets
│   ├── images/                       # Product images
│   ├── icons/                        # Custom icons
│   ├── animations/                   # Lottie animations
│   └── illustrations/                # Empty state illustrations
│
├── test/                             # Unit tests
│
├── pubspec.yaml                      # Dependencies
├── pubspec.lock                      # Locked dependencies
│
├── README.md                         # Main documentation (English)
├── INSTALLATION_AR.md                # Installation guide (Arabic)
├── FEATURES_AR.md                    # Features list (Arabic)
├── DEPLOYMENT.md                     # Deployment guide
├── QUICKSTART.md                     # Quick start guide
├── TODO.md                           # TODO list
├── PROJECT_STRUCTURE.md              # This file
│
└── .gitignore                        # Git ignore rules
```

## 📦 Key Directories

### `/lib` - Main Application Code
All Flutter/Dart code lives here. This is where you'll spend most of your time.

### `/lib/models` - Data Models
Contains all data structures used in the app:
- User information
- Product details
- Cart items
- Orders

### `/lib/providers` - State Management
Uses Provider pattern for state management:
- Authentication state
- Shopping cart state
- Wishlist state
- Theme preferences

### `/lib/screens` - UI Screens
All app screens organized by feature:
- Authentication flows
- Home and navigation
- Product browsing and details
- Shopping cart and checkout
- User profile
- Notifications

### `/lib/widgets` - Reusable Components
Custom widgets used across the app:
- Product cards
- Buttons
- Form fields
- Loading indicators

### `/lib/utils` - Utilities
Helper functions and constants:
- App theme and colors
- Constants (URLs, settings)
- Formatters and validators

### `/lib/data` - Data Layer
API integration and mock data:
- Mock products
- API services (to be implemented)

### `/assets` - Static Files
Images, icons, and animations:
- Product images
- App icons
- Lottie animations
- Illustrations

## 🎯 Screen Flow

```
Splash Screen
    ↓
Home Screen (Guest Mode)
    ↓
[User tries to add to cart]
    ↓
Login/Register
    ↓
Location Permission
    ↓
Home Screen (Authenticated)
    ↓
Product Details
    ↓
Shopping Cart
    ↓
Checkout
    ↓
Order Success
```

## 🔄 Navigation Structure

```
Bottom Navigation Bar (5 tabs):
├── Home
│   ├── Banner Slider
│   ├── Quick Offers
│   ├── Categories
│   ├── Best Sellers
│   └── New Arrivals
│
├── Categories
│   └── Products by Category
│
├── Search
│   ├── Search Bar
│   ├── Recent Searches
│   └── Search Results
│
├── Wishlist
│   └── Favorite Products
│
└── Profile
    ├── User Info
    ├── Settings
    ├── Orders
    ├── Addresses
    └── Support
```

## 🎨 Design System

### Color Palette
- **Primary**: #2ECC71 (Green)
- **Accent**: #FF6B35 (Orange)
- **Background**: #FFFFFF
- **Surface**: #FAFAFA
- **Text Primary**: #1A1A1A
- **Text Secondary**: #757575

### Typography
- **Font**: Inter (Google Fonts)
- **Display**: 32px, Bold
- **Headline**: 20px, SemiBold
- **Body**: 16px, Regular
- **Caption**: 12px, Regular

### Spacing
- XS: 4px
- S: 8px
- M: 16px
- L: 24px
- XL: 32px

### Border Radius
- Small: 8px
- Medium: 16px
- Large: 24px

## 📱 State Management Flow

```
User Action
    ↓
Widget calls Provider
    ↓
Provider updates State
    ↓
notifyListeners()
    ↓
UI Rebuilds
```

## 🔐 Authentication Flow

```
User enters credentials
    ↓
AuthProvider.login()
    ↓
API Call (simulated)
    ↓
Store token in SharedPreferences
    ↓
Update user state
    ↓
Navigate to LocationPermission
    ↓
Navigate to Home
```

## 🛒 Shopping Cart Flow

```
User adds product
    ↓
Check if authenticated
    ↓
CartProvider.addToCart()
    ↓
Update cart items
    ↓
Calculate totals
    ↓
Show success message
```

## 📊 Data Flow

```
API/Mock Data
    ↓
Models
    ↓
Providers
    ↓
Widgets
    ↓
UI Display
```

## 🔧 Configuration Files

- **pubspec.yaml**: Dependencies and assets
- **AndroidManifest.xml**: Android permissions
- **Info.plist**: iOS permissions
- **.gitignore**: Files to ignore in git

## 📝 Documentation Files

- **README.md**: Main documentation
- **INSTALLATION_AR.md**: Arabic installation guide
- **FEATURES_AR.md**: Arabic features list
- **DEPLOYMENT.md**: Deployment instructions
- **QUICKSTART.md**: Quick start guide
- **TODO.md**: Future improvements
- **PROJECT_STRUCTURE.md**: This file

## 🎯 Best Practices

### File Naming
- Use snake_case for files: `product_card.dart`
- Use PascalCase for classes: `ProductCard`
- Use camelCase for variables: `productName`

### Code Organization
- Keep files under 500 lines
- One widget per file (generally)
- Group related functionality
- Use meaningful names

### State Management
- Use Provider for global state
- Use StatefulWidget for local state
- Minimize rebuilds with Consumer
- Use const constructors

### Performance
- Use const constructors
- Implement lazy loading
- Cache images
- Optimize animations

---

This structure ensures scalability, maintainability, and clean code organization! 🚀
