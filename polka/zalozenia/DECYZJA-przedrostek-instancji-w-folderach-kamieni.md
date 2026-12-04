<!--
opis: Decyzja: na wspólnej półce intranetu foldery kamieni i folder bez kamienia mają przedrostek instancji, cnx dla Canexpolu i feb dla FEBO.
rodzaj: zalozenie
zadanie: ZAD-037
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad017KodyZadMiedzyInstancjami
zmiana: 03.12.2026, zad017KodyZadMiedzyInstancjami
status: zaakceptowany
slowa: przedrostek, instancja, cnx, feb, foldery kamieni, półka wspólna, outputs, FEBO, Canexpol
instancja: canexpol
-->

# Decyzja: przedrostek instancji w folderach kamieni

Decyzja Pawła Mazka z 03.12.2026, uzgodniona z FEBO.

## Problem

Canexpol i FEBO prowadzą intranet na jednej półce (materiały `SmallBigSteps/intranetMaterialy`). Obie instancje mają
kamienie o tych samych kodach (KM-1…KM-4), więc foldery wyników w `outputs/` dało się pomylić, a wyniki jednej
instancji trafiały do folderu kamienia drugiej.

## Decyzja

| Instancja | Przedrostek | Przykład |
|---|---|---|
| Canexpol | `cnx` | `outputs/cnx-KM-2-fundament-wdrozenia-gotowy/` |
| FEBO | `feb` | `outputs/feb-KM-2-pierwsza-aplikacja-u-uzytkownikow-febo/` |

- Przedrostek mają foldery kamieni i folder bez kamienia w `outputs/` (`cnx-bez-kamienia`, `feb-bez-kamienia`).
- Przedrostek to małe litery i cyfry, 2–8 znaków, od litery. Zajęte: `bez`, `raw`, `dev`.
- Nazwy instancji w materiałach wspólnych (gałąź `materialy/canexpol`, pole `instancja` w nagłówku: canexpol, febo) zostają bez zmian.
- Każda instancja przenosi tylko swoje foldery i pliki. Folderów i plików drugiej instancji nie rusza.

## Jak to działa

- PMO 2.23.0: ustawienie przedrostka (`pmo:polki-przedrostek --ustaw=<przedrostek>`), wyniki trafiają do folderów
  z przedrostkiem, foldery z cudzym przedrostkiem są pomijane, kontrola poranna zgłasza plik tej instancji w folderze
  drugiej. Przeniesienie istniejących folderów: `pmo:polki-przedrostek <projekt>` (najpierw `--podglad`).
- Repozytorium projektów 1.5.2 i 1.5.3: bezpiecznik wymiany nie liczy przeniesień pod przedrostek ani spisów folderów,
  a spisy przeniesionych folderów nie wracają z main.

## Kolejność wdrożenia

1. Obie instancje mają PMO 2.23.0 i Repozytorium projektów 1.5.3 (stan na 03.12.2026: tak).
2. Canexpol przeniósł swoje foldery 03.12.2026 (KM-1…KM-4 → `cnx-KM-…`).
3. FEBO przenosi swoje foldery pod `feb-` (sucha próba, potem przeniesienie).
4. PR-y z przeniesieniami scala Paweł Mazek, gdy obie instancje są po kroku 1.
