# AdMob — dodanie app-ads.txt do GitHub Pages

## Co i dlaczego

AdMob wymaga pliku `app-ads.txt` w domenie dewelopera aby zweryfikować własność aplikacji iOS i uruchomić "App Readiness Review". Bez tego plik statusu pozostaje "Wymaga sprawdzenia" i AdMob nie zacznie serwować produkcyjnych reklam na iOS.

Domena dewelopera (Support URL w App Store Connect): `https://xrlabapps.github.io`

Plik musi być dostępny pod: `https://xrlabapps.github.io/app-ads.txt`

## Co zrobić

1. Wejdź do repozytorium `xrlabapps/xrlabapps.github.io` na GitHubie
2. Skopiuj plik `app-ads.txt` z tego repo (folder `instructions/`) do **katalogu głównego** (root) tamtego repozytorium
3. Zawartość pliku (jedna linijka):
   ```
   google.com, pub-8532211590060445, DIRECT, f08c47fec0942fa0
   ```
4. Zrób commit i push
5. Poczekaj chwilę aż GitHub Pages wdroży zmiany (zwykle 1-2 min)
6. Sprawdź że plik jest dostępny: otwórz w przeglądarce `https://xrlabapps.github.io/app-ads.txt`

## Po wdrożeniu

Wróć do AdMob Console → Apps → Globe Quiz 3D (iOS) → App settings → kliknij **"Sprawdź dostępność aktualizacji"** (lub podobny przycisk weryfikacji) — AdMob pobierze plik i zaktualizuje status weryfikacji.

Następnie czekaj aż "Stan zatwierdzenia" zmieni się z "Wymaga sprawdzenia" na **"Gotowe"** — to może potrwać kilka dni.

## Co zostało zrobione (2026-06-26)

1. Utworzono nowe repo na GitHubie: `xrlabapps/xrlabapps.github.io` (Public)
   - Description: "AdMob app-ads.txt verification site"
   - README zaznaczony przy tworzeniu
2. Dodano plik `app-ads.txt` w root repo z zawartością:
   ```
   google.com, pub-8532211590060445, DIRECT, f08c47fec0942fa0
   ```
3. GitHub Pages włączyło się automatycznie (nazwa repo = `<org>.github.io`)
4. Plik dostępny pod: `https://xrlabapps.github.io/app-ads.txt` ✓
5. Kliknięto przycisk weryfikacji w AdMob Console → Apps → Globe Quiz 3D (iOS) → App settings
6. Status weryfikacji: oczekiwanie na zmianę z "Wymaga sprawdzenia" na "Gotowe" (może potrwać kilka dni)

7. Dodano landing page `index.html` pod `https://xrlabapps.github.io`
   - Minimalistyczny dark design z logo XR Labs i emailem kontaktowym: xrlabapps@gmail.com

8. Dodano podstronę marketingową dla apki: `globe-quiz-3d/index.html`
   - URL: `https://xrlabapps.github.io/globe-quiz-3d`
   - Jasny motyw, ikona apki (`assets/icon-only.png`), tagline i badge'e z App Store
   - Przycisk "Download on the App Store" → `https://apps.apple.com/app/id6774527126`
   - Ten URL można podać jako Marketing URL w App Store Connect

## Ważna informacja o Marketing URL a app-ads.txt

AdMob przy weryfikacji `app-ads.txt` używa **tylko domeny** z podanego URL-a — ignoruje ścieżkę.
Czyli zarówno `https://xrlabapps.github.io` jak i `https://xrlabapps.github.io/globe-quiz-3d` jako Marketing URL w App Store Connect spowodują, że AdMob sprawdzi `https://xrlabapps.github.io/app-ads.txt`.

Możesz bezpiecznie podać `https://xrlabapps.github.io/globe-quiz-3d` jako Marketing URL.
