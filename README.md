# JPK Screen Mirror Play

Darmowy odbiornik obrazu z iPhone'a, iPada i Maca na Android TV / Google TV: lustrzane odbicie ekranu, dźwięk i wideo.
Bez reklam, bez konta, bez wysyłania danych – działa tylko w Twojej sieci domowej.

Free screen mirroring receiver for Android TV / Google TV: mirror the screen, audio and video of an iPhone, iPad or Mac.
No ads, no account, no data collection – it works only in your home network. [English below](#english).

## Pobieranie

Plik APK: zakładka [Releases](https://github.com/jkpltdct/jpk-screen-mirror-play/releases). Aplikacji nie ma w Sklepie Play.

## Instalacja na telewizorze

1. Na telewizorze: Ustawienia → Prywatność / Bezpieczeństwo → zezwól na instalowanie aplikacji z nieznanych źródeł
   (dla aplikacji, którą pobierasz plik, np. Downloader albo menedżer plików).
2. Pobierz plik APK z Releases (np. aplikacją Downloader) albo skopiuj go na pendrive i otwórz menedżerem plików.
3. Zainstaluj i raz otwórz aplikację – odbiornik startuje potem sam, także po włączeniu telewizora.

## Użycie

1. iPhone / iPad i telewizor w tej samej sieci Wi‑Fi.
2. Na iPhonie: Centrum sterowania → Klonowanie ekranu → **JPK Screen Mirror Play**.

## Licencja

GPL-3.0 (plik [LICENSE](LICENSE)). JPK Screen Mirror Play to zmodyfikowana wersja projektu
[jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server), opartego na
[UxPlay](https://github.com/FDH2/UxPlay). Lista zmian: [JKP-CHANGES.md](JKP-CHANGES.md); opis oryginału i podziękowania:
[README-upstream.md](README-upstream.md). Biblioteki: libplist (LGPL-2.1), OpenSSL (Apache-2.0), FFmpeg (LGPL-2.1+).

Aplikacja nie jest powiązana z Apple Inc. iPhone, iPad i Mac są znakami towarowymi Apple Inc.

## Budowanie ze źródeł

Wymaga: Android SDK z NDK 27.0.12077973, CMake 3.22.1, platformą android-37 i build-tools 37; do łatek: git, gcc,
make, perl.

```sh
git clone --recursive https://github.com/jkpltdct/jpk-screen-mirror-play.git
cd jpk-screen-mirror-play
# local.properties: sdk.dir=…; opcjonalnie podpis: storeFile, storePassword, keyAlias, keyPassword
./gradlew assembleRelease
```

Wynik: `app/build/outputs/apk/release/app-release.apk`.

## Kontakt

[Zgłoszenia (Issues)](https://github.com/jkpltdct/jpk-screen-mirror-play/issues) – są publiczne, nie wpisuj danych osobowych.
Kod źródłowy JPK AI IPTV Media Player nie jest częścią tego repozytorium; strona: https://jkpltdct.github.io/jpk-tv/

---

## English

**Download:** the APK is in [Releases](https://github.com/jkpltdct/jpk-screen-mirror-play/releases). The app is not on Google Play.

**Install:** allow installing apps from unknown sources on the TV (for the app you use to open the file, e.g. Downloader
or a file manager), download the APK or copy it from a USB drive, install it and open it once – the receiver then starts
automatically, also after the TV is switched on.

**Use:** connect the iPhone/iPad and the TV to the same Wi‑Fi network, then on the iPhone open Control Centre →
Screen Mirroring → **JPK Screen Mirror Play**.

**Licence:** GPL-3.0 ([LICENSE](LICENSE)). A modified version of
[jqssun/android-airplay-server](https://github.com/jqssun/android-airplay-server), based on
[UxPlay](https://github.com/FDH2/UxPlay); changes are listed in [JKP-CHANGES.md](JKP-CHANGES.md), the original description
and credits are in [README-upstream.md](README-upstream.md). Not affiliated with Apple Inc. iPhone, iPad and Mac are
trademarks of Apple Inc.

**Build:** see the commands above (Android SDK with NDK 27.0.12077973, CMake 3.22.1, android-37, build-tools 37).

**Contact:** [Issues](https://github.com/jkpltdct/jpk-screen-mirror-play/issues) – they are public, do not include personal data.
