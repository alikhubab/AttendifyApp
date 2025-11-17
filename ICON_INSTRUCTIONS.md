# App Icon Setup Instructions

## How to Change the App Icon

### For Android:

You need to replace the icon files in these directories:
- `android/app/src/main/res/mipmap-mdpi/` (48x48px)
- `android/app/src/main/res/mipmap-hdpi/` (72x72px)
- `android/app/src/main/res/mipmap-xhdpi/` (96x96px)
- `android/app/src/main/res/mipmap-xxhdpi/` (144x144px)
- `android/app/src/main/res/mipmap-xxxhdpi/` (192x192px)

Replace these files:
- `ic_launcher.png` (square icon)
- `ic_launcher_round.png` (round icon)

### Easy Method - Use an Icon Generator Tool:

1. **Option 1: Online Tool**
   - Visit: https://icon.kitchen/ or https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html
   - Upload your icon image (1024x1024px recommended)
   - Download the generated icons
   - Replace the files in the mipmap directories

2. **Option 2: Use react-native-make**
   ```bash
   npm install -g react-native-make
   react-native set-icon --path /path/to/your/icon.png
   ```

3. **Option 3: Manual Replacement**
   - Create icons at the required sizes
   - Replace the `ic_launcher.png` and `ic_launcher_round.png` files in each mipmap folder

## Running the App

### Android:
```bash
cd /Users/khubaibali/Documents/personal/AttendifyApp
npx react-native run-android
```

Make sure you have:
- Android Studio installed
- An Android emulator running OR an Android device connected via USB with USB debugging enabled
- Android SDK configured

## What's Included

This app is a simple WebView that loads:
- URL: https://attendify.alhawaijtech.com/
- Full-screen WebView
- Loading indicator
- JavaScript enabled
- Local storage enabled

## Project Structure

- `App.tsx` - Main app component with WebView
- `android/` - Android-specific files
- `ios/` - iOS-specific files (requires Xcode 16.1+ for building)
