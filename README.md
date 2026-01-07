# PUBG Auction Mobile App

This is a mobile application for PUBG Auction built with Expo and React Native.

## Features

- WebView-based app that loads https://pubgauction.click/
- Works on both iOS and Android
- Dark theme optimized for PUBG aesthetic
- Full support for all website features

## Installation

```bash
npm install
```

## Running the App

### Development

```bash
npm start
```

### Android

```bash
npm run android
```

### iOS

```bash
npm run ios
```

### Web

```bash
npm run web
```

## Building for Production

### Android APK

```bash
eas build --platform android --type apk
```

### iOS IPA

```bash
eas build --platform ios --type simulator
```

## Project Structure

- `App.tsx` - Main app component with WebView
- `app.json` - Expo configuration
- `package.json` - Dependencies and scripts
- `assets/` - App icons and splash screens

## Notes

- The app requires internet connection to load the website
- All website functionality is available within the app
- The app uses dark theme to match PUBG aesthetic

## Support

For issues or questions, contact the development team.
