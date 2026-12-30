# 🚕 TaxiCab – On-Demand Taxi Android Application

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-Primary-orange?logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Interoperable-7F52FF?logo=kotlin&logoColor=white)
![Min SDK](https://img.shields.io/badge/Min%20SDK-21-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-MVC%20%7C%20Repository-blue)
![Firebase](https://img.shields.io/badge/Firebase-Integrated-FFCA28?logo=firebase&logoColor=black)

**TaxiCab** is a feature-rich, on-demand ride-hailing Android application developed using **Java and Kotlin**. The application provides dedicated experiences for passengers and drivers, covering the complete ride-booking lifecycle, from location selection and vehicle category selection to trip management and payment processing.

The application integrates Google Maps, REST APIs, Firebase Cloud Messaging, and multiple payment solutions to deliver a comprehensive ride-booking experience.

---

## 🚀 Key Features

### 👤 1. Customer Application

**Location & Maps Integration**
- Google Maps SDK integration.
- Interactive map with custom location selection.
- Pickup and destination location management.
- Route rendering and direction handling.
- Google Places API integration for location search.

**Ride Booking & Scheduling**
- Instant ride booking.
- Scheduled ride booking for future dates and times.
- Interactive booking flow using BottomSheet components.
- Vehicle category selection.
- Ride fare and pricing information.
- Booking confirmation and trip status management.

**Trip Management**
- Active ride tracking.
- Ride details and trip status updates.
- Completed ride history.
- Favorite locations and ride management.
- Driver and vehicle information.

**Wallet & Transactions**
- Digital wallet management.
- Wallet balance information.
- Transaction history.
- Payment method management.

### 🚗 2. Driver Application

**Driver Dashboard**
- Driver dashboard with trip overview.
- Ride activity and booking information.
- Driver profile management.

**Ride Request Management**
- Receive incoming ride requests.
- Accept or reject ride bookings.
- Manage confirmed ride requests.
- Track ongoing trips.
- Handle ride status updates.

**Driver Verification**
- Driving license document upload.
- National ID verification.
- Driver profile photo upload.
- Vehicle information submission.
- Driver document and credential management.

### 💳 3. Payment Integration & Security

**Multiple Payment Solutions**
- PayPal payment integration.
- Braintree Drop-in SDK.
- Credit card payment forms.
- Payment method selection.
- Wallet and transaction management.

**Application Security**
- Secure payment processing through integrated payment providers.
- Centralized application preferences.
- User session and authentication management.
- Network connectivity monitoring.

### 🔔 4. Push Notifications

- Firebase Cloud Messaging (FCM) integration.
- Push notification handling.
- Ride booking notifications.
- Driver and customer notification workflows.
- Firebase messaging service implementation.

---

## 🏗️ Architecture & Design Patterns

The application follows an **Activity and Fragment-based MVC architecture**, supported by repository-style data handling and centralized application controllers.

### 1. Presentation Layer
- Android Activities for application navigation and major workflows.
- Fragments for modular screen development.
- RecyclerView adapters for dynamic lists and content rendering.
- BottomSheet components for interactive ride-booking flows.
- Custom UI components and reusable view elements.

### 2. Data & Model Layer
- Java POJOs and Kotlin-compatible data models.
- Model classes for customers, drivers, vehicles, and rides.
- Repository-style data access and API communication.
- Centralized application data and preference management.

### 3. Networking Layer
- Retrofit for REST API integration.
- OkHttp for HTTP communication.
- Volley for request queue management.
- API response handling and data parsing.

### 4. Application & State Management
- Singleton application controller using `AppController`.
- Centralized preference management through `PrefManager`.
- Shared application constants using `AppConst`.
- Network connectivity monitoring.
- Centralized application-level utility management.

---

## 🛠️ Technology Stack & Libraries

### 💻 Languages & Android Platform

| Technology | Purpose |
|---|---|
| Java | Primary application development |
| Kotlin | Android development and Java interoperability |
| Android SDK | Native Android application development |
| AndroidX | Android support and compatibility |
| Minimum SDK 21 | Android 5.0 Lollipop |
| Compile SDK 29 | Android 10 platform APIs |

### 🌐 Networking & API Integration

| Library | Purpose |
|---|---|
| Retrofit 2 | REST API communication |
| OkHttp 3 | HTTP client and networking |
| Volley | Network request queue |
| Google Gson | JSON serialization and parsing |

### 📍 Maps & Location Services

- Google Maps SDK.
- Google Places API.
- Google Play Services Location.
- Google Maps Directions integration.
- Custom route parsing and direction helpers.
- Interactive location picker.

### 🔔 Firebase & Notifications

- Firebase Core.
- Firebase Cloud Messaging (FCM).
- Firebase Messaging Service.
- Push notification handling.

### 💳 Payment Gateways

- PayPal SDK 2.15.3.
- Braintree Drop-in SDK 3.x.
- CardForm.
- Credit card payment integration.

### 🎨 UI & Android Components

- Material Design Components.
- ConstraintLayout.
- RecyclerView.
- CardView.
- BottomSheetDialogFragment.
- Custom Horizontal Date Picker.
- Material Calendar View.
- Custom Circular ImageView.

### 🖼️ Image Loading

- Glide Image Loading Library.
- Image caching and rendering.
- Profile and vehicle image handling.

---

## 📂 Project Structure

The application is organized into feature-oriented packages, separating activities, fragments, adapters, models, controllers, and supporting utilities.

```text
com.heven.taxicabondemandtaxi/
│
├── activity/
│   ├── ChooseLicenceActivity.java
│   ├── ChooseNIActivity.java
│   ├── ChoosePhotoActivity.java
│   ├── CreditCard.java
│   ├── DriverVehicleActivity.java
│   ├── IntroActivity.java
│   ├── LoginActivity.java
│   ├── MainActivity.java
│   ├── SplashActivity.java
│   └── SubscribeActivity.java
│
├── adapter/
│   ├── CategoryVehicleAdapter.java
│   ├── DriverAdapter.java
│   ├── FavoriteRideAdapter.java
│   ├── LocationAdapter.java
│   ├── PaymentMethodAdapter.java
│   ├── RideAdapter.java
│   ├── RideBookAdapter.java
│   └── TransactionAdapter.java
│
├── fragment/
│   ├── FragmentMyWallet.java
│   ├── FragmentProfile.java
│   │
│   ├── customer/
│   │   ├── BottomSheetFragmentBooking.java
│   │   ├── BottomSheetFragmentLocation.java
│   │   ├── FragmentHome.java
│   │   ├── FragmentFavoriteRide.java
│   │   └── FragmentRideOnRide.java
│   │
│   └── driver/
│       ├── FragmentDashboard.java
│       ├── FragmentRideBookingNewDriver.java
│       └── FragmentRideOnRideDriver.java
│
├── model/
│   ├── DriverPojo.java
│   ├── M.java
│   ├── RidePojo.java
│   ├── User.java
│   └── VehiculePojo.java
│
├── firebase/
│   ├── MyFirebaseInstanceIdService.java
│   └── MyFirebaseMessagingService.java
│
├── directionhelpers/
│   ├── DataParser.java
│   ├── FetchURL.java
│   └── PointsParser.java
│
├── datepicker/
├── circleimage/
│
├── controller/
│   └── AppController.java
│
├── onclick/
│
└── settings/
    ├── AppConst.java
    ├── ConnectionDetector.java
    └── PrefManager.java
```

---

## ⚙️ Getting Started

### Prerequisites

- Android Studio.
- Android SDK Platform 29.
- Android SDK Build Tools compatible with the project.
- JDK compatible with the configured Gradle version.
- Google Maps API key.
- Firebase project configuration.

### Installation

**1. Clone the Repository**

```bash
git clone https://github.com/YOUR_USERNAME/TaxiCab.git
```

**2. Open the Project**

- Launch Android Studio.
- Select `Open an Existing Project`.
- Navigate to the cloned TaxiCab project directory.
- Allow Gradle synchronization to complete.

**3. Configure Google Maps API**

Add your Google Maps API key to the appropriate resource or AndroidManifest configuration.

Example:

```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_GOOGLE_MAPS_API_KEY" />
```

**4. Configure Firebase**

- Create or configure your Firebase project.
- Register the Android application.
- Place the `google-services.json` file inside the app module.
- Verify Firebase Cloud Messaging configuration.

**5. Configure Payment Gateways**

Configure the required credentials and environment settings for PayPal and Braintree.

Do not commit production payment credentials or private API keys to the repository.

**6. Build and Run**

- Synchronize Gradle.
- Connect an Android device or launch an emulator.
- Build and run the application.

---

## 🎯 Engineering Highlights

This project demonstrates practical Android application development across several important areas:

- Native Android development using Java and Kotlin.
- Customer and driver application workflows.
- Google Maps and location-based service integration.
- REST API integration using Retrofit, OkHttp, and Volley.
- Payment gateway integration using PayPal and Braintree.
- Firebase Cloud Messaging and push notifications.
- Activity and Fragment-based application development.
- RecyclerView adapters and custom UI components.
- Ride booking, scheduling, and trip management.
- Driver verification and document upload workflows.
- Wallet and transaction management.

---

## 📌 Project Information

| Category | Details |
|---|---|
| Project | TaxiCab |
| Application Type | On-Demand Ride-Hailing |
| Platform | Android |
| Languages | Java & Kotlin |
| Minimum SDK | 21 |
| Compile SDK | 29 |
| Architecture | MVC / Repository Pattern |
| Networking | Retrofit / OkHttp / Volley |
| Maps | Google Maps / Places API |
| Notifications | Firebase Cloud Messaging |
| Payments | PayPal / Braintree |
| Image Loading | Glide |

---

## 📄 License

This project is licensed under the terms specified in the repository.
