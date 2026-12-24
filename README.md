# 🪙 CoinWatcher

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Riverpod](https://img.shields.io/badge/Riverpod-45C3F0?style=for-the-badge&logo=dart&logoColor=white)](https://riverpod.dev)

A Flutter app for tracking cryptocurrency prices. Sign in, build a watchlist and get daily updates on the coins you care about.


## 🚀 Features

- **Live market data** from the CoinGecko API
- **Personal watchlist** saved to your account with Cloud Firestore
- **Daily notifications** on price changes for watchlisted coins
- **Coin details** including market cap rank, total volume and price stats
- **Email sign-up and login** with Firebase Authentication

## 🛠️ Tech Stack

- **Framework:** Flutter (Dart)
- **State management:** Riverpod
- **Backend:** Firebase Authentication and Cloud Firestore
- **API:** [CoinGecko](https://www.coingecko.com/en/api)
- **Notifications:** [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications)

## 📦 Getting Started

You need the Flutter SDK and a Firebase project.

1. Clone the repository:

   ```bash
   git clone https://github.com/FaruqX-Dev/coinWatcher.git
   cd coinWatcher
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```

3. Connect your own Firebase project, then enable Authentication and Cloud Firestore in the Firebase console:

   ```bash
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

4. Run the app:

   ```bash
   flutter run
   ```

## 🧪 Platform Status

Built with Android in mind. Not yet tested on iOS.
