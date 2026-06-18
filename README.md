# Turniej Trzech · Puchaczów

Jednostronicowa tablica wyników towarzyskiego czwórboju (🎾 Tenis · 🎮 FIFA · 🃏 Poker · 🎯 Dart)
dla trzech zawodników. Statyczny frontend (HTML + CSS + vanilla JS, bez frameworków),
hostowany na Netlify: https://velvety-chebakia-9801c9.netlify.app/

## Pliki

- `index.html` — cała aplikacja (markup, style, logika).
- `assets/` — obrazki (`logo.jpg`, `pokerzysta.jpg`, `tenisista.jpg`, `darter.jpg`).
  Trzymane w deployu na Netlify; dołóż je obok `index.html` przy wdrożeniu.

## Wspólny zapis wyników (Supabase)

Wyniki synchronizują się na żywo między wszystkimi urządzeniami przez Supabase.
Gdy brak sieci lub konfiguracji — aplikacja działa lokalnie (`localStorage`) i dosynchronizuje się później.

- Tabela `public.tournament (slug text pk, results jsonb, updated_at timestamptz)`.
- Jeden wiersz na turniej (`slug = 'puchaczow'`), `results` to mapa `eventId -> [1. miejsce, 2., 3.]`.
- RLS: anon ma odczyt oraz zapis ograniczony wyłącznie do wiersza `puchaczow`.
- Klient: odczyt/zapis przez PostgREST (`/rest/v1/tournament`), odpytywanie co 4 s
  oraz przy powrocie do karty/sieci.

Konfiguracja w `index.html` (stałe `SUPABASE_URL`, `SUPABASE_KEY`, `CLOUD_SLUG`).
Użyty klucz to publiczny klucz `publishable` (bezpieczny do osadzenia — chroniony przez RLS).

Aby wyłączyć chmurę i wrócić do trybu czysto lokalnego, ustaw `SUPABASE_URL` na pusty string.
