# Doctor 1 Hub (Flutter starter)

বাংলা + English doctor appointment booking app starter for Android.

## Included
- Bilingual UI toggle (Bengali / English)
- Doctor directory with specialty filters and search
- Doctor profile summary, experience, rating and consultation fee (sample data)
- Appointment date/time selection
- Online or in-clinic appointment type selection
- Local demo appointment list and cancellation

## Important
This is a runnable **frontend demo/starter**, not a production medical booking service.
Doctor listings and fees are sample data. Bookings are stored only in app memory and disappear when the app restarts. There is no real doctor availability, patient authentication, backend database, payment gateway, video consultation, notifications, or admin/doctor portal yet. These require provider accounts, backend APIs, privacy/security review, and integration.

## Run
1. Install Flutter SDK and Android Studio.
2. Create the Android platform scaffold:
   ```bash
   flutter create --platforms=android doctor_1_hub
   ```
3. Replace the generated `pubspec.yaml` and `lib/main.dart` with the files in this package.
4. From the project folder:
   ```bash
   flutter pub get
   flutter run
   ```
5. Build APK:
   ```bash
   flutter build apk --release
   ```
   APK output: `build/app/outputs/flutter-apk/app-release.apk`

## Before production
- Replace sample doctors with verified doctors and real clinic addresses.
- Add Firebase/Supabase or a secure custom backend.
- Implement OTP login, role-based patient/doctor/admin accounts, appointment slot locking and cancellation rules.
- Add payment provider integration only after merchant onboarding.
- Add consent, privacy policy, data retention, audit logs and emergency-care disclaimer.
- For online consultation, integrate a compliant video provider and clinician workflow.
