# Frontend w Angularze

Ten projekt został wygenerowany za pomocą [Angular CLI](https://github.com/angular/angular-cli) wersji 9.1.0.

## Serwer programistyczny

Uruchomić `ng serve` dla serwera deweloperskiego. Nawigować do `http://localhost:4200/`.
Aplikacja zostanie automatycznie ponownie załadowana, jeśli zmienisz dowolny plik źródłowy.

## Budowanie

Uruchomić `ng build` budowanie projektu wersji deweloperskiej.
Artefakty kompilacji będą przechowywane w `dist/`. Użyj `--prod` flaga kompilacji produkcyjnej.

## Pierwsze kroki

Do uruchomienia programu wymagane jest utworzenie zmiennych środowiskowych `config` trzeba podać URL do API oraz `configURLGoogleSheets` podać URL Google Sheets.

![Mapa](images/image.png)
![Mapa_2](images/image2.png)

## Konfiguracja

Pliki `src/environments/environment.ts` i `environment.prod.ts` zawierają pola:
`config` (URL API), `configURLGoogleSheets` (URL Google Sheets), `mapboxAccessToken` (publiczny token Mapbox, `pk.*`).
Uzupełnij je własnymi wartościami; nie commituj tajnych kluczy.

## Wymagania

Angular 9 wymaga Node.js 10/12 (na nowszym Node build może wymagać `NODE_OPTIONS=--openssl-legacy-provider`). CI: `.github/workflows/ci.yml`.
