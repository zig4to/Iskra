# Iskra

Beležka idej in izboljšav za vse aplikacije (kot issues, na enem mestu): zavihek na aplikacijo,
v njem kategorije s kljukicami. Vanilla PWA brez builda in brez odvisnosti. Struktura je v
`README.md`.

## Zagon in deploy

- `npm start` (= `node serve.js`) na portu **8081**. `npm run icons` znova ustvari ikone.
- Deploy: GitHub Pages iz `main` (push = objava).

## Podatki

- Vir je `localStorage`, deluje brez povezave. `sync.js` stanje zrcali v Supabase (skupni projekt
  `abjnxhfxjolwwxlckkje`), tabela `iskra_data`, **ena vrstica (`id = 1`) z vsem kot jsonb, brez
  prijave** (`supabase/schema.sql`). Sync uporablja navaden `fetch` na REST, ne `supabase-js`.

## Pravila

- **Nova aplikacija**: dodaj vnos v polje `APPS` v `script.js` (id, name, url, accent, icon),
  razvrščeno po abecedi po `id`. Migracija podatkov ni potrebna: `loadData()` manjkajoči
  aplikaciji sam doda kategorijo "Ideje". Barve in ikona naj bodo enake kot v hubu Bitneverse.
- **Service worker**: ob spremembi datotek lupine povečaj `VERSION` v `sw.js` (`'iskra-vN'`).
  SW je še cache-first: če uporabnik na telefonu ne vidi spremembe, najprej preveri, kaj je res
  objavljeno, preden spreminjaš kodo.
