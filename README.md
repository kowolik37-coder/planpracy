# Generator Planu Pracy Z-2 Knurów (Wersja Pełna — Online + Offline)

Samodzielna aplikacja webowa (HTML + lokalne biblioteki, bez pliku `.exe` i bez wymaganych certyfikatów).

## Zawartość paczki
- `index.html` — główny plik aplikacji
- `libs/tailwindcss.js` — lokalna biblioteka stylów (działa w 100% bez internetu)
- `libs/exceljs.min.js` — lokalna biblioteka eksportu Excel `.xlsx` z kolorami i formułami
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon.svg` — pliki PWA do instalacji jako aplikacja offline z GitHub Pages

## 1. Uruchamianie z pendrive'a lub dysku (100% offline)
1. Skopiuj cały folder `planpracy` (wraz z podfolderem `libs`) na pendrive lub dysk komputera.
2. Kliknij dwukrotnie plik `index.html` (najlepiej w przeglądarce **Edge** lub **Chrome**).
3. Wszystkie funkcje — układanie grafiku, audyt KP, eksport do **Excel (.xlsx)**, **PNG (300 DPI)**, **CSV**, druk **A4** oraz zapis/odczyt **JSON** — działają bez dostępu do internetu.

## 2. Publikacja na GitHub Pages + instalacja jako aplikacja (PWA)
1. Wrzuć wszystkie pliki z tego folderu do swojego repozytorium na GitHubie i włącz **GitHub Pages**.
2. Po otwarciu strony w Chrome/Edge kliknij w pasku adresu ikonę **„Zainstaluj aplikację”**.
3. Program doda ikonę na pulpicie / w menu Start, będzie działał w osobnym oknie **również bez internetu**, a po podłączeniu sieci automatycznie pobierze nowe poprawki z GitHuba.

## 3. Automatyczne wczytywanie bazy JSON z folderu Dokumenty
- Kliknij raz **„📁 Folder domyślny (Dokumenty)”** i potwierdź folder `Dokumenty` — program wyszuka w nim istniejący plik `baza_planow_z2e.json` (lub najnowszy poprawny plik `.json`), wczyta dane i zapamięta folder na kolejne uruchomienia.
