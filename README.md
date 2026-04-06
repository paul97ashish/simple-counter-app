# Simple Counter App

A simple React Native counter application built for Android. This app demonstrates basic React Native concepts including state management, styling, and user interactions.

## Features

- **Increment**: Tap "+ 1" to increase the counter
- **Decrement**: Tap "- 1" to decrease the counter
- **Reset**: Tap "Reset" to set the counter back to zero
- **Material Design inspired UI** with a purple theme
- **Responsive layout** that adapts to different screen sizes

## Screenshots

The app displays:
- A purple header with "Simple Counter App" title
- A large counter value in the center
- Three action buttons below the counter

## Tech Stack

- **React Native** 0.84.1
- **TypeScript**
- **React Hooks** (useState)
- **Android SDK** (API 36)

## Prerequisites

Before running this project, ensure you have:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Java Development Kit** (JDK 17 or higher)
- **Android SDK** with Android Studio
- **Android Emulator** or physical device

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start Metro Bundler

```bash
npm start
```

### 3. Run on Android

```bash
npm run android
```

Or run directly:

```bash
npx react-native run-android
```

## Running on Android Studio

1. Open Android Studio
2. Select "Open an existing project"
3. Navigate to the `android` folder inside this project
4. Wait for Gradle sync to complete
5. Click "Run" or press Shift+F10

## Project Structure

```
SimpleApp/
├── App.tsx           # Main application component
├── android/          # Android native code
├── index.js          # App entry point
├── package.json      # Project dependencies
└── tsconfig.json     # TypeScript configuration
```

## App.tsx Overview

The main app component uses React's `useState` hook to manage the counter state:

```tsx
const [count, setCount] = useState(0);
```

Three functions handle user interactions:
- `increment()` - increases count by 1
- `decrement()` - decreases count by 1
- `reset()` - resets count to 0

## Development Tips

- **Fast Refresh**: Changes to `App.tsx` are reflected instantly
- **Reload**: Press `R` twice on Android to force reload
- **Dev Menu**: Press `Ctrl + M` to open the developer menu

## Troubleshooting

### Build fails with "SDK location not found"

Create `android/local.properties` with:

```
sdk.dir=C:\\Users\\<your-username>\\AppData\\Local\\Android\\Sdk
```

### Gradle requires JVM 17+

Set JAVA_HOME to point to JDK 17 or higher (Android Studio's bundled JDK works):

```bash
export JAVA_HOME="/path/to/android-studio/jbr"
```

### Metro bundler port conflict

If port 8081 is in use, specify a different port:

```bash
npx react-native run-android --port 8083
```

## License

MIT
