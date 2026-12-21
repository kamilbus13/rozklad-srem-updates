# Rozkład Śrem — aktualizacje

To publiczne repozytorium służy wyłącznie do dystrybucji aktualizacji aplikacji Android.

## Publikowanie aktualizacji

1. Zbuduj APK w Android Studio.
2. Otwórz zakładkę **Releases** i wybierz **Create a new release**.
3. Ustaw tag zgodny z wersją aplikacji, np. `v1.6` lub `v1.7`.
4. Dodaj plik APK jako asset wydania.
5. Opublikuj Release jako najnowsze wydanie.

Aplikacja sprawdza endpoint GitHub Releases (latest) i szuka w assetach pliku kończącego się na `.apk`.

## Ważne

- Kolejne APK muszą mieć ten sam `applicationId` i być podpisane tym samym kluczem co zainstalowana aplikacja.
- Zwiększaj `versionCode` i `versionName` w `app/build.gradle` przy każdej aktualizacji.
- Android zawsze wymaga potwierdzenia instalacji przez użytkownika.
- Nie publikuj tutaj pliku keystore ani haseł do podpisywania.
