# Jyothi Kirana – Flutter starter

This is the first UI prototype for the Jyothi Kirana Android app. It includes a home screen, category tiles, a search field, and navigation placeholders for cart, billing, and account. Product data, checkout, authentication, cloud sync, and payment integration are not connected yet.

## Prepare and run the Android app
1. Install the Flutter SDK and Android Studio on a computer.
2. Extract this folder and open a terminal inside `jyothi_kirana`.
3. Run `flutter create --platforms=android .` to generate the Android project files.
4. Run `flutter pub get`.
5. Connect your Android phone with USB debugging enabled, or start an Android emulator.
6. Run `flutter run`.

## Build an APK
Run `flutter build apk --release`. The APK will be created at `build/app/outputs/flutter-apk/app-release.apk`.

## Next development step
Add product data and owner-only product management, then persist products locally. Add cloud sync and online ordering after the core shop workflow is tested.
