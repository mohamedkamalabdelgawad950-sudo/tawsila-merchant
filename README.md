# توصيلة | التاجر

Flutter Web merchant app for Tawsila. GitHub Actions builds and publishes the app to GitHub Pages.

The complete Flutter project is packaged in `merchant-source.b64` (a base64-encoded ZIP). To edit locally:

```sh
base64 -d merchant-source.b64 > merchant-source.zip
unzip merchant-source.zip -d merchant-source
cd merchant-source
flutter pub get --enforce-lockfile
flutter test
flutter run -d chrome
```

The app uses the project's public Supabase key. Auth and merchant data permissions are enforced by Supabase. This repository does not contain backend migrations.
