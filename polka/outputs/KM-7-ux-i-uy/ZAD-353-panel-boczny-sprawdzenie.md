<!--
opis: Sprawdzenie panelu bocznego w trybie ciemnym: już #0a0a0a, kolory bez zmian, sprostowanie decyzji ZAD-349.
rodzaj: wynik
zadanie: ZAD-353
kamien: KM-7 UX i UY
rozmowa: ZAD-353 Ciemny panel boczny jak belka
zmiana: 01.12.2026, ZAD-353 Ciemny panel boczny jak belka
status: do akceptacji
slowa: tryb ciemny, panel boczny, elevated, dominant, ZAD-308, ZAD-349, ZAD-350
-->
# ZAD-353 — ciemny panel boczny jak belka: sprawdzenie i sprostowanie

Data: 01.12.2026 · środowisko: https://dev.febo.redai.pl · konto e2e.odbior.platnosci · 1440 × 900, ekran Płatności

## Wynik

Panel boczny w trybie ciemnym **już ma kolor ramy `#0a0a0a`**. Decyzja z ZAD-349 (pytanie 24) jest spełniona
bez zmiany kodu. Pytanie 24 w raporcie ZAD-308 wzięło wartość tokenu `elevated` (`#171717`) za kolor panelu,
a tło panelu to token `dominant`. `elevated` to podświetlenie wybranej pozycji i najechania w panelu.

Decyzja Pawła Mazka 01.12.2026 (wariant A): kolory bez zmian, poprawiony zapis decyzji, wersja core-ui bez zmian.

## Pomiar na dev

| Miejsce | Jasny | Ciemny |
|---|---|---|
| Panel boczny (`dominant`) | `#262626` | `#0a0a0a` |
| Wybrana pozycja i najechanie (`elevated`) | `#333333` | `#171717` |
| Tło strony (`canvas`) | `#fafafa` | `#171717` |
| Belka (`band` = `surface`) | `#ffffff` | `#262626` |
| Tekst w panelu (`on-dark`) | `#d4d4d4` | `#d4d4d4` |

Kontrast w ciemnym: tekst panelu 13,4:1 na panelu i 12,1:1 na podświetleniu; czerwony licznik `#e7726b` 6,6:1 i 6,0:1.

Zrzuty: `ZAD-353-jasny-panel.png`, `ZAD-353-ciemny-panel.png` (ten folder).

## Dlaczego bez zmiany tokenu

Ustawienie `elevated` na `#0a0a0a` (opis zadania) zlałoby podświetlenie z panelem: wybraną pozycję oznaczałaby
już tylko czerwona kreska, najechanie w panelu i na przycisk główny przestałoby być widoczne.

## Zmiany w założeniach

- Powłoka: `docs/decisions/marka-tabler-i-tryb-ciemny.decisions.md` wersja 1.2 (main `000bb2f`) — opis
  wierszy 4, 6, 8 tabeli i sprostowanie pytania 24.
- Wdrożenie FEBO: `docs/decisions/marka-wedlug-makiety.decisions.md` — sprostowanie akapitu o panelu,
  gałąź `zad-353-panel-boczny-sprostowanie`, do scalenia.

## Dalej

ZAD-350 (ponowny odbiór) nie czeka na kod tego zadania.
