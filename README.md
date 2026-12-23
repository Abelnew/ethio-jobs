# Ethio Jobs — Flutter starter

This is a starter Android app for the Ethio Jobs project.

## Included
- English / Amharic language switch
- Government and private job filters
- Search by job, company, or city
- Job detail screens
- Saved jobs stored locally
- AdMob integration dependency and placeholder banner area

## Important
The two job listings in `lib/main.dart` are DEMO DATA only. They are not real vacancies and must be replaced with current, verified listings and original source links before public release.

## Requirements
- Flutter SDK (stable)
- Android Studio / Android SDK
- A Google Play developer account
- AdMob account and approved ad unit IDs for advertising

## Run
1. Install Flutter and Android Studio.
2. Create a new Flutter project or use this folder as the project root.
3. Run `flutter pub get`.
4. Run `flutter run`.

## AdMob setup
This starter initializes the Google Mobile Ads SDK but does not request live ads yet.
Before release:
1. Create an AdMob app and banner ad unit.
2. Add the official Android AdMob App ID to `android/app/src/main/AndroidManifest.xml` as a `com.google.android.gms.ads.APPLICATION_ID` meta-data value.
3. Replace `AdPlaceholder` with a `BannerAd` widget and use your real banner ad unit ID.
4. Use Google's test ad IDs during development. Never click your own live ads.

## Before Google Play submission
- Add a privacy policy URL and in-app privacy disclosures.
- Complete Data safety and content rating forms accurately.
- Add app icon, screenshots, feature graphic, and store description.
- Remove demo listings and populate the app with verified vacancies.
- Test on real Android devices.
- Build the release bundle with `flutter build appbundle`.

## Production architecture still needed
This starter currently stores only saved job IDs on the device and includes hard-coded demo listings. A production app needs a secure admin portal/backend or trusted content pipeline for posting, reviewing, updating, and expiring jobs, plus source URLs and timestamps.
