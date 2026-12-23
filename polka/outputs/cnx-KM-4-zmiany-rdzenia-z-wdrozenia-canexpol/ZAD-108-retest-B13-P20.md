<!--
opis: Retest gałęzi canexpol/zad-074-firmy-stan-wapro (B13 + P20): zakładka WAPRO Mag, telefon i tablet, make check i e2e; werdykt gotowe do PR.
rodzaj: wynik
zadanie: ZAD-108
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 20.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: Firmy, WAPRO Mag, B13, P20, BR-FIR-014, retest, zakładka źródła, axe, telefon, make check, e2e
instancja: canexpol
-->

# Retest B13 + P20: zakładka WAPRO Mag (zlecenie 15, ZAD-108)

**Werdykt: gotowe do PR.** Wszystkie 4 punkty zlecenia OK. Nie znalazłem nowych błędów w zakresie gałęzi.
Dwie uwagi spoza zakresu (już na `main`, nie blokują) są na końcu.

## Co testowałem

- Gałąź `canexpol/zad-074-firmy-stan-wapro`, commity f1541ba i 13850aa na `origin/main` 3ce1219.
  Kopia testera `~/pr/zad074-test` na lab (projekt `cnx-zad074t`) zsynchronizowana z `git archive 13850aa`.
  Indeks gita jest aktualny (drzewo `git ls-tree` identyczne z 13850aa w kopii portalu), więc `make schema` czyta właściwe pliki.
- Pakiet Canexpolu z `companies` w `apps.json`, `COMPANIES_ROLES=client,supplier,carrier,producer`.
- Zmiana 3ce1219..13850aa: 11 plików, wszystkie w `apps/companies`, plus `api/schema.yaml`, `web/src/api/schema.d.ts`
  i changelog. W API dochodzi tylko pole `disappearedAt` na karcie źródła. Rdzeń (`api/core`, `web/src/ui`) bez zmian,
  więc wdrożenie bez `companies` (FEBO) nie ma tu nic nowego.

### Dane testowe (własne, niezależne od seeda programisty)

Własny skrypt na konektorze testowym seeda (osobna tabela `t108_firmy`), trzy przebiegi „nocy”, konto Felicja Firmowa (`companies.user`).

| Firma | Przypadek |
|---|---|
| A Drogeria Poza Plikiem | prośba o dezaktywację, potem karty nie ma w pliku (BR-FIR-014) |
| B Apteka Bez Prośby | karta znika bez prośby |
| C Salon Powrót | znika w 2. przebiegu, wraca w 3. |
| D Kosmetyki Aktywne | aktywna przez cały czas |
| E Transport Wyłączony | wyłączona w pliku (`active=False`) |
| F Hurtownia Dwie Karty | dwie karty; jedna znika, druga zostaje |
| G Perfumeria Północ | zniknięcie 19.12.2026 23:30 UTC (granica doby) |
| H Sklep Wyłączony Potem Znikł | najpierw wyłączona w pliku, potem znika |

Do tego karty przygotowane przez seed e2e: `verifiedUrl`, `switchedOffUrl`, `leftFileUrl`.

## 1. Karta poza plikiem (BR-FIR-014): OK

Kroki: zaloguj się jako pracownik, otwórz kartę A, zakładka **WAPRO Mag** (`?zakladka=zrodlo`).

| Sprawdzenie | Oczekiwane | Faktyczne |
|---|---|---|
| Nagłówek karty, „Stan” | nieaktywna | „zweryfikowana w WAPRO Mag” + „nieaktywna” |
| Zakładka, „Stan w WAPRO Mag” | nieaktywna + tekst zniknięcia | „nieaktywna” + „karty nie ma już w pliku WAPRO Mag (od 20.12.2026)” |
| Słowo „aktywna” na karcie źródła | brak | brak |
| Sekcja „Dane z ostatniego odczytu pliku” | jest, osobno od stanu | region z nagłówkiem h3, pod listą stanu |
| Notka | data odczytu + „Nie są obecnym stanem karty.” | „Tak wyglądała karta w pliku WAPRO Mag przy ostatnim odczycie (20.12.2026, 18:38). Nie są obecnym stanem karty.” |
| `active: tak` | tylko w sekcji ostatniego odczytu | tylko w sekcji, „Stan w” i „Nazwa” poza nią |

- **Spójność z nagłówkiem.** Nagłówek i zakładka mówią „nieaktywna” we wszystkich przypadkach zniknięcia (A, B, G, H, `leftFileUrl`).
  Karta, która wróciła do pliku (C), ma w obu miejscach „aktywna”, bez tekstu zniknięcia i bez sekcji (`disappeared_at` czyszczone).
- **Dwie karty (F).** Nagłówek „aktywna”, bo druga karta jest w pliku. Na zakładce karta w pliku ma „aktywna” bez sekcji,
  a karta poza plikiem ma „nieaktywna” z tekstem i sekcją. Każda karta pokazuje swój stan, nic się nie miesza.
- **Granica doby (G).** Zniknięcie 19.12.2026 23:30 UTC daje „od 20.12.2026” i „(20.12.2026, 00:30)” w notce,
  czyli datę i godzinę polską, a nie UTC.
- **Wyłączona, potem znikła (H).** „nieaktywna” + tekst zniknięcia + sekcja, a w sekcji `active: nie`. Zgodnie z P20.
- **Historia (A).** Wpis „Dezaktywacja w systemie matce · WAPRO Mag” z powodem, datą i osobą, która prosiła.
  Prośba ma wpis z osobą i datą (zrzut `A-historia.png`).
- **Czytnik ekranu.** Nagłówki strony układają się h1 (firma) > h2 (karta WAPRO Mag) > h3 („Dane z ostatniego odczytu pliku”),
  bez przeskoku poziomu. Sekcja to `region` nazwany swoim nagłówkiem (`aria-labelledby`). Notka jest zwykłym akapitem,
  a pola są parami term/definition. axe-core 4 (wszystkie reguły): na telefonie 0 naruszeń. Na tablecie jest 1 reguła
  (`label-content-name-mismatch`) na dwóch linkach „wkrótce” w menu bocznym powłoki (Controlling, Paletyzacja).
  Dotyczy tak samo każdej karty, także aktywnej, i nie wiąże się z tą zmianą.
- Ścieżka e2e programisty (test „karta, której nie ma już w pliku…”, `firmy.spec.ts:209`) przeszła, zrzut `e2e-firmy-18-poza-plikiem-zakladka.png`.

## 2. Karta aktywna i karta wyłączona w pliku: OK

| Karta | Stan na zakładce | Sekcja / tekst zniknięcia | Listy pól |
|---|---|---|---|
| D aktywna | „aktywna” (zielona) | brak / brak | 1 (stan + surowe pola razem) |
| E wyłączona w pliku | „nieaktywna” | brak / brak | 1 |
| `verifiedUrl` (seed e2e) | „aktywna” | brak | 1 |
| `switchedOffUrl` (seed e2e) | „nieaktywna” | brak | 1 |

- Kolejność pól bez zmian: Nazwa, NIP, Rola, Stan w WAPRO Mag, Ostatnio odczytana, potem surowe pola w jednej liście.
- **Bez zmian względem `main`, z kodu.** Dla karty w pliku diff SourceTab tylko przenosi znacznik stanu do `SourceState` (ta sama logika
  `activeAtSource` → aktywna/nieaktywna), a `SourceFields` składa tę samą jedną listę `items + raw` co `main`.
  Nowy CSS dotyczy tylko `.companies-reading`, które pojawia się wyłącznie przy karcie poza plikiem.
  Zrzuty: `D-tablet.png`, `E-tablet.png`.
- axe na D i E: to samo jedno naruszenie w menu powłoki co wyżej, nic na karcie.

## 3. Telefon i tablet: OK

Karty A (z sekcją), D i E na 4 szerokościach: telefon 390×844, mały telefon 320×640, tablet pionowo 810×1080 i tablet poziomo (iPad 7).

| Widok | Przewijanie w poziomie | Elementy wystające z karty | Uwagi |
|---|---|---|---|
| telefon 390 | 0 px | brak | etykiety nad wartościami; „nieaktywna” i tekst zniknięcia w dwóch liniach |
| telefon 320 | 0 px | brak | tekst zniknięcia łamie się na 2 linie, czytelny |
| tablet pion 810 | 0 px | brak | tekst zniknięcia obok znacznika, łamany |
| tablet poziom | 0 px | brak | dwie kolumny etykieta/wartość, sekcja z odstępem pod stanem |

Nagłówek sekcji jest wyraźnie oddzielony od listy stanu, a notka na szarym tle nie wychodzi poza kartę
(zrzuty `A-telefon.png`, `A-telefon-maly.png`, `A-tablet-pion.png`, `A-poza-plikiem-tablet.png`).

## 4. `make check` i e2e na nowym `main`: OK

| Krok | Wynik |
|---|---|
| ruff, eslint, mypy (rdzeń + aplikacje), typecheck web | zielone |
| pytest api (pakiet Canexpolu) | 2513 passed, 1 failed, 6 skipped; pokrycie 93,15% |
| powtórka testu, który padł | 3 × passed |
| vitest | 94 plików, 1359/1359 |
| pytest `tools` | zielone |
| e2e (`make e2e`, pakiet Canexpolu) | 31 passed, 1 failed, 1 did not run |
| e2e Firm (`firmy.spec.ts`) | 10/10 |
| scenariusz testera `t108.spec.ts` | 6/6 |

- Błąd w pytest to test wydajności rdzenia `tests/test_jobs_health.py::test_the_panel_aggregates_a_hundred_thousand_runs_in_under_three_hundred_ms`:
  mediana 319 ms przy limicie 300 ms (pomiary 335, 389, 206, 252, 319 ms). Na lab działał w tym czasie stos e2e.
  Powtórzony osobno trzy razy przeszedł, a gałąź nie dotyka `core.jobs`. To niestabilność pomiaru czasu, nie skutek zmiany.
  `make check` zatrzymał się na pytest, więc dalsze kroki `make test` (vitest, pytest `tools`) uruchomiłem osobno, tymi samymi poleceniami.
- Błąd w e2e to `paletyzacja.spec.ts:103` („wyliczenie od próbki do kosza i z powrotem”). Pada tak samo jak na `main` w raportach 13 i 14, test po nim się nie uruchomił.

## Uwagi spoza zakresu (już na `main`, nie blokują PR)

- **U1 (niska, do PR-B2 albo później).** Surowe pola karty mają nazwy techniczne po zamianie na camelCase
  (renderer API zmienia klucze także w `payload`): na zakładce widać `taxId`, `kodPocztowy`, `cardSourceId`.
  W pakiecie Canexpolu payload ma klucze `short_name`, `street`, `postcode`, `city`, `country`, `changed_at`, więc ludzie zobaczą
  `shortName`, `changedAt` itd. Komentarz w SourceTab mówi „listed as they came”, a nazwy nie są takie, jak w pliku.
  To nie wynika z tej zmiany (ta sama ścieżka na `main`). Do decyzji: polskie etykiety pól WAPRO w pakiecie wdrożenia albo zostawić surowe klucze.
- **U2 (niska, powłoka).** axe `label-content-name-mismatch` na linkach „wkrótce” w menu bocznym (widoki z menu bocznym, tablet poziomo i pionowo).
  Dotyczy całej powłoki, nie aplikacji Firmy.

## Pliki

- Zrzuty: `15-zrzuty/` (22 pliki): A–H na tablecie, A/D/E na telefonie, małym telefonie i tablecie pionowo, historia A,
  karty z seeda e2e i zrzut ze ścieżki programisty.
- Logi: `15-make-check.log` (make check + powtórka + vitest), `15-e2e.log` (make e2e + scenariusz testera),
  `15-t108-notatki.txt` (pomiary: stany, pola, nagłówki, ARIA, axe, wymiary).
- Kopia testera i stos `cnx-zad074t` sprzątnięte po teście. Kodu i gałęzi nie zmieniałem, bez push i PR.
