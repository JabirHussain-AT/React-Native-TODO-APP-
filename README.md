# React Native Todo Application

A beautiful and functional todo application built with React Native and Expo.

## Features

- ✅ Add new todo items
- ✅ Mark todos as complete/incomplete
- ✅ Delete todos with confirmation
- ✅ Persistent storage using AsyncStorage
- ✅ Beautiful modern UI with Material Design colors
- ✅ Progress tracking (completed/total todos)
- ✅ Empty state handling

## Prerequisites

Before running this application, make sure you have:

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (will be installed automatically)
- Expo Go app on your mobile device (for testing on physical device)
  - iOS: [Download from App Store](https://apps.apple.com/app/expo-go/id982107779)
  - Android: [Download from Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent)

## Installation

1. Install dependencies:
```bash
npm install
```

or

```bash
yarn install
```

## Running the Application

### Start the Expo development server:
```bash
npm start
```

or

```bash
yarn start
```

### Run on specific platform:

**Android:**
```bash
npm run android
```

**iOS (macOS only):**
```bash
npm run ios
```

**Web:**
```bash
npm run web
```

### Using Expo Go App:

1. Start the development server with `npm start`
2. Scan the QR code with:
   - **iOS**: Camera app
   - **Android**: Expo Go app
3. The app will load on your device

## Project Structure

```
react-native-todo/
├── App.js              # Main application component
├── package.json        # Dependencies and scripts
├── babel.config.js     # Babel configuration
├── app.json           # Expo configuration
└── README.md          # This file
```

## Technologies Used

- React Native
- Expo
- AsyncStorage (for data persistence)
- React Hooks (useState, useEffect)

## License

MIT

