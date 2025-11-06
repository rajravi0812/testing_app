# Recovery App - React Native

A simple static page React Native app built with Expo.

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (will be installed globally)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Install Expo CLI globally (if not already installed):
```bash
npm install -g expo-cli
```

## Running the App

### Start the development server:
```bash
npm start
```

This will open Expo DevTools in your browser. You can then:
- Press `a` to open on Android emulator
- Press `i` to open on iOS simulator
- Scan QR code with Expo Go app on your physical device

### Or run directly on a platform:
```bash
npm run android  # For Android
npm run ios      # For iOS
npm run web      # For Web
```

## Using Expo Go App

1. Install **Expo Go** app on your phone:
   - [iOS App Store](https://apps.apple.com/app/expo-go/id982107779)
   - [Google Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)

2. Make sure your phone and computer are on the same WiFi network

3. Scan the QR code shown in the terminal or browser

## Project Structure

```
recovery_app/
├── App.js          # Main app component
├── app.json        # Expo configuration
├── package.json    # Dependencies
└── README.md       # This file
```

## Features

- Simple static page design
- Modern UI with cards and shadows
- Responsive layout
- Cross-platform (iOS, Android, Web)

## Building APK

### Prerequisites for Building

1. Install EAS CLI globally:
```bash
npm install -g eas-cli
```

2. Login to your Expo account (create one at [expo.dev](https://expo.dev) if needed):
```bash
eas login
```

### Build APK

#### Option 1: Preview Build (Recommended for testing)
```bash
npm run build:android
```
or
```bash
eas build --platform android --profile preview
```

#### Option 2: Production Build
```bash
npm run build:android:prod
```
or
```bash
eas build --platform android --profile production
```

### Build Process

1. The build will start on Expo's servers (cloud build)
2. You'll get a URL to track the build progress
3. Once complete, you can download the APK from the Expo dashboard or use:
```bash
eas build:list
```

### Local Build (Alternative)

If you prefer building locally, you need Android Studio and Android SDK installed:
```bash
eas build --platform android --local
```

### Notes

- The first build may take 10-20 minutes
- You need an Expo account (free tier works for APK builds)
- The APK will be downloadable from your Expo dashboard
- Change the `package` name in `app.json` if needed (currently: `com.recoveryapp.app`)

## Next Steps

- Add navigation for multiple screens
- Integrate state management (Redux, Context API)
- Add API integration
- Implement user authentication
- Add more interactive components

