<!--
opis: Wynik ZAD-037: PMO 2.23.0 i Repozytorium projektów 1.5.3 z przedrostkiem instancji oraz przeniesienie folderów Canexpolu pod cnx.
rodzaj: wynik
zadanie: ZAD-037
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad017KodyZadMiedzyInstancjami
zmiana: 03.12.2026, zad017KodyZadMiedzyInstancjami
status: do akceptacji
slowa: przedrostek, cnx, feb, PMO 2.23.0, repo_projektow 1.5.3, migracja, bezpiecznik
instancja: canexpol
-->

# ZAD-037 Przedrostek instancji w folderach kamieni: wynik

Decyzja: `zalozenia/DECYZJA-przedrostek-instancji-w-folderach-kamieni.md` (cnx dla Canexpolu, feb dla FEBO).

## Co powstało

| Moduł | Wersja | Zmiana |
|---|---|---|
| PMO | 2.23.0 | przedrostek instancji, nazwy folderów kamieni, polecenie `pmo:polki-przedrostek`, nowa uwaga kontroli |
| Repozytorium projektów | 1.5.2 | bezpiecznik nie liczy przeniesień pod przedrostek ani spisów folderów |
| Repozytorium projektów | 1.5.3 | spisy przeniesionych folderów idą do PR jako usunięte, puste foldery po pobraniu znikają |

Paczki `pmo-2.23.0.tar.gz` i `repo_projektow-1.5.3.tar.gz` są w Plikach rozmowy ZAD-017. Obie wersje są zainstalowane
w Canexpolu i w FEBO.

## Przeniesienie w Canexpolu (03.12.2026)

- Foldery `KM-1-makieta-html`, `KM-2-fundament-wdrozenia-gotowy`, `KM-3-kontrola-jakosci-z-ppwr-w-intranecie`
  i `KM-4-zmiany-rdzenia-z-wdrozenia-canexpol` mają przedrostek `cnx-`. Przeniesionych plików: 20.
- Poprawione odwołania: 9 plików md na półce, 29 wpisów backlogu (wyniki, opisy, notatki), 21 skrótów w rozmowach.
- Kontrola folderów bez uwag, podgląd wymiany bez konfliktów, bezpiecznik nie zatrzymuje wymiany.

## Co zostało

- FEBO: przedrostek `feb`, sucha próba i przeniesienie swoich folderów.
- Scalenie PR z gałęzi `materialy/canexpol` (przeniesione foldery Canexpolu).
- Instrukcja projektu: ścieżka `outputs/KM-2-fundament-wdrozenia-gotowy/zasady-pr-canexpolu-do-rdzenia.md`
  do poprawy na `cnx-KM-2-…` przez skrzynkę zmian.
