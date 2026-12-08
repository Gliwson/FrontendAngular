# Frontend w Angularze

Ten projekt został wygenerowany za pomocą [Angular CLI](https://github.com/angular/angular-cli) wersji 9.1.0.

## Serwer programistyczny

Uruchomić `ng serve` dla serwera deweloperskiego. Nawigować do `http://localhost:4200/`.
Aplikacja zostanie automatycznie ponownie załadowana, jeśli zmienisz dowolny plik źródłowy.

## Budowanie

Uruchomić `ng build` budowanie projektu wersji deweloperskiej.
Artefakty kompilacji będą przechowywane w `dist/`. Użyj `--prod` flaga kompilacji produkcyjnej.

## Pierwsze kroki

Uzupełnij lokalnie pliki `src/environments/environment.ts` (dev) i `src/environments/environment.prod.ts` (`ng build --prod`):

- `config` – URL do API z punktami,
- `configURLGoogleSheets` – URL arkusza Google Sheets,
- `mapboxAccessToken` – publiczny token Mapbox (`pk.*`); w panelu Mapbox ogranicz go do swoich domen (URL restrictions).

Nie commituj prawdziwych wartości (np. `git update-index --skip-worktree src/environments/*.ts`).

## Wymagania

Angular 9 / webpack 4. Na Node.js 17+ budowanie wymaga `NODE_OPTIONS=--openssl-legacy-provider`:

```
npm ci
NODE_OPTIONS=--openssl-legacy-provider npx ng build --prod
```

![Mapa](images/image.png)
![Mapa_2](images/image2.png)
