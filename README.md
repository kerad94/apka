# Stalowy Trening 4D — Paczka do zbudowania pliku .IPA na iPhone

## Jak wygenerować plik .IPA za darmo (bez komputera Mac)

1. Zaloguj się na **GitHub.com** i utwórz nowe repozytorium (może być **Private / Prywatne**), np. `stalowy-trening-4d`.
2. Rozpakuj ten plik ZIP na komputerze i wgraj całą jego zawartość do repozytorium (ważne: w repozytorium musi znaleźć się ukryty folder `.github/workflows/build-ios.yml`, `package.json`, `capacitor.config.json`, `assets/icon-1024.png` oraz `www/index.html`).
3. W repozytorium wejdź w zakładkę **Actions** → wybierz **Build iOS IPA (Unsigned)** → kliknij **Run workflow** (albo poczekaj, aż uruchomi się automatycznie po wgraniu plików).
4. Po ok. 3–5 minutach, gdy pojawi się zielony znaczek ✓, kliknij w zakończone zadanie i na samym dole w sekcji **Artifacts** pobierz **StalowyTrening4D-IPA**.
5. Rozpakuj pobrany plik ZIP — w środku znajduje się gotowy plik **`StalowyTrening4D.ipa`**.
6. Wgraj **`StalowyTrening4D.ipa`** na iPhone'a przez **Sideloadly**, **SideStore**, **AltStore** lub **ESign**.
