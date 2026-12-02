# JPK Screen Mirror Play – zmiany względem oryginału / changes from the original

Zmodyfikowana wersja projektu [android-airplay-server](https://github.com/jqssun/android-airplay-server)
(GPL-3.0, commit a46cca0a6a1274e9e33c0e750f0f1c1eb1d881ea), opartego na [UxPlay](https://github.com/FDH2/UxPlay).
Licencja bez zmian: GPL-3.0 (plik LICENSE).

Modified version of android-airplay-server (GPL-3.0, commit a46cca0), based on UxPlay. Licence unchanged: GPL-3.0.

Zmiany (20.11.2026–2.12.2026; nazwa i identyfikator od 30.11.2026, „JPK” od 1.12.2026):
- applicationId: pl.jkptv.screenmirrorplay (zamiast io.github.jqssun.airplay; do 0.0.36-jkp.3: pl.jkptv.airscreenplay);
  wersja 0.0.36-jkp.5 (versionCode 3605)
- nazwa aplikacji i domyślna nazwa odbiornika widoczna na iPhonie: „JPK Screen Mirror Play” (do 0.0.36-jkp.3: „JKP Air Screen Play”, w 0.0.36-jkp.4: „JKP Screen Mirror Play”)
- widoczne napisy: „AirPlay” → „Screen Mirror Play”; nazwa zapisywanych filmów ScreenMirrorPlay_*.mp4
- build tylko dla ARM (arm64-v8a, armeabi-v7a)
- tylko Android TV: android.software.leanback wymagany
- ukryty przycisk zapisywania filmów (VideoControls.kt, DOWNLOAD_ENABLED = false)

Changes (20 Nov – 2 Dec 2026): application ID `pl.jkptv.screenmirrorplay`, version 0.0.36-jkp.5 (3605); app and default
receiver name "JPK Screen Mirror Play"; visible "AirPlay" texts renamed to "Screen Mirror Play"; ARM-only build;
Android TV only (leanback required); video download button hidden.

Zmienione pliki / modified files: `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`, `Prefs.kt`,
`download/VideoDownloader.kt`, `ui/VideoControls.kt`, `res/values/strings.xml`. UxPlay jest niezmieniony – łatki
z `app/src/main/cpp/patches/UxPlay` nakłada build, jak w oryginale / UxPlay is unchanged; the build applies the original
patches from `app/src/main/cpp/patches/UxPlay`.
