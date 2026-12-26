# BScore

A React Native (Expo) prototype that walks a small-business owner through getting a **Business Stability Score**. It covers the full interface flow with sample data; there is no backend, and the score shown is not calculated from real records.

## Screens

| Screen | Purpose |
|---|---|
| Home | Wallet overview and quick actions |
| Business ID | Enter a digital ID or VÖEN (Azerbaijani tax ID) |
| Business type | Choose the type of business |
| Activity details | Daily sales, cash/POS ratio and monthly expenses |
| QR code | Scan-code layout, with options to upload an image or enter an ID |
| Calculating | Progress state |
| Result | Score arc, metrics and insights |

## Tech stack

React Native 0.72 · Expo 49 · React Navigation (stack) · React Native SVG · Poppins

## Getting started

```bash
git clone https://github.com/nurlancoder/BScore.git
cd BScore
npm install
npm start
```

Open the project in an emulator, or on a phone with a build that supports Expo SDK 49. `npm run android` and `npm run ios` create native builds.

## Project structure

```text
App.js          Font loading and navigation
screens/        One file per screen
components/     Shared SVG icon component
assets/         Images and icons
android/        Native Android project
```

## License

MIT. See [LICENSE](LICENSE).
