<!--
opis: Przyczyna braku zmian FEBO na dev i przełączenie dev Canexpolu na najnowszy main rdzenia (decyzja PM do czasu testu i prod)
rodzaj: wynik
zadanie: ZAD-088
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad088Aktualizacja
zmiana: 18.12.2026, zad088Aktualizacja
status: do akceptacji
slowa: dev, lab, DEV_RDZEN, rdzen.wersja, main, wydanie, v1.2.0, make deploy, FEBO, aktualizacja
instancja: canexpol
-->
# Dev Canexpolu na najnowszym main rdzenia

## Dlaczego dev nie miał zmian z FEBO

- Od 15.12.2026 (ZAD-013) dev stawia rdzeń z wersji wskazanej w pakiecie wdrożenia (`rdzen.wersja`),
  przełącznikiem `DEV_RDZEN=pakiet` w `.env` rdzenia na lab.
- Pakiet wskazywał `v1.2.0` (15.12.2026), ostatni tag rdzenia. Wdrożenie z 18.12.2026 11:11 (ZAD-035)
  postawiło więc v1.2.0.
- Na `main` było 79 commitów bez wydania: zmiany FEBO (m.in. ZAD-383, ZAD-384, ZAD-385, ZAD-390, ZAD-391,
  ZAD-382) i scalone PR Canexpolu (ZAD-041, ZAD-059, ZAD-061, ZAD-062, ZAD-065, ZAD-073, ZAD-075, ZAD-086).
  FEBO stawia na swoim dev zwykły `main`, dlatego u nich te zmiany już były.

## Decyzja (Paweł Mazek, 18.12.2026)

Dopóki nie ma testu i prod, dev chodzi na najnowszym `main` rdzenia. Po uruchomieniu testu i prod
przełącznik wraca: zadanie ZAD-089 „Dev z powrotem na pakiet”, zależne od ZAD-045.

## Co zmieniono na lab

| Element | Przed | Po |
|---|---|---|
| `DEV_RDZEN` w `/srv/intranet-dev/rdzen/.env` | `pakiet` | puste |
| Rdzeń na dev | v1.2.0 @ 7806d0f | `main` @ b49339b (18.12.2026 11:46) |
| Pakiet wdrożenia Canexpol | bez zmian | bez zmian |

Kopia ustawień sprzed zmiany: `/srv/intranet-dev/rdzen/.env.bak-20261218`.
Log wdrożenia: `/srv/intranet-dev/canexpol/deploy-zad088.log`.

## Sprawdzenie (18.12.2026 12:57)

- `make deploy` zakończony bez błędu: „Deployed main @ b49339b”, 6,5 min.
- Wszystkie 6 kontenerów zdrowe, 5 nowych migracji zastosowanych, brak niezastosowanych.
- https://intranet.canexpol.redai.pl odpowiada 200, w interfejsie są nowe ekrany (m.in. „Słowniki”).
- Słownik krajów: 250 krajów. Kursy NBP: jeszcze 0, pobierają się same w dni robocze o 14:00 i 16:00.

## Uwaga na przyszłość

Każde kolejne `make deploy` na dev bierze to, co jest wtedy na `main`, także świeże scalenia FEBO.
Wdrożenie wymaga podania katalogu: `make deploy DEPLOY_DIR=/srv/intranet-dev/rdzen`.
