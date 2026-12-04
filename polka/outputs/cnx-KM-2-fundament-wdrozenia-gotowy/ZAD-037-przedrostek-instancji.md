<!--
opis: Wynik ZAD-037: PMO 2.23.1 i Repozytorium projektów 1.5.4 z przedrostkiem instancji, przeniesienie folderów Canexpolu pod cnx i FEBO pod feb, obie zmiany scalone w main materiałów.
rodzaj: wynik
zadanie: ZAD-037
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad017KodyZadMiedzyInstancjami
zmiana: 04.12.2026, zad017KodyZadMiedzyInstancjami
status: do akceptacji
slowa: przedrostek, cnx, feb, PMO 2.23.1, repo_projektow 1.5.4, migracja, bezpiecznik, PR #6
instancja: canexpol
-->

# ZAD-037 Przedrostek instancji w folderach kamieni: wynik

Decyzja: `zalozenia/DECYZJA-przedrostek-instancji-w-folderach-kamieni.md` (cnx dla Canexpolu, feb dla FEBO).

## Co powstało

| Moduł | Wersja | Zmiana |
|---|---|---|
| PMO | 2.23.0 | przedrostek instancji, nazwy folderów kamieni, polecenie `pmo:polki-przedrostek`, nowa uwaga kontroli |
| PMO | 2.23.1 | przeniesienie: foldery kamieni przed folderami etapów, przy istniejącym celu plik po pliku, bez nadpisywania |
| Repozytorium projektów | 1.5.2 | bezpiecznik nie liczy przeniesień pod przedrostek ani spisów folderów |
| Repozytorium projektów | 1.5.3 | spisy przeniesionych folderów idą do PR jako usunięte, puste foldery po pobraniu znikają |
| Repozytorium projektów | 1.5.4 | spis usunięty na main przez drugą instancję znika z półki, zamiast wracać w PR |

Paczki `pmo-2.23.1.tar.gz` i `repo_projektow-1.5.4.tar.gz` są w Plikach rozmowy ZAD-017. Obie wersje są zainstalowane
w Canexpolu i w FEBO.

## Przeniesienie w Canexpolu (03.12.2026)

- Foldery `KM-1-makieta-html`, `KM-2-fundament-wdrozenia-gotowy`, `KM-3-kontrola-jakosci-z-ppwr-w-intranecie`
  i `KM-4-zmiany-rdzenia-z-wdrozenia-canexpol` mają przedrostek `cnx-`. Przeniesionych plików: 20.
- Poprawione odwołania: 9 plików md na półce, 29 wpisów backlogu (wyniki, opisy, notatki), 21 skrótów w rozmowach.
- Kontrola folderów bez uwag, podgląd wymiany bez konfliktów, bezpiecznik nie zatrzymuje wymiany.
- PR z gałęzi `materialy/canexpol` (przeniesienia `cnx-` i decyzja) scalony do main 04.12.2026.

## Przeniesienie w FEBO (03.12.2026)

- Foldery kamieni FEBO mają przedrostek `feb-` (KM-1…KM-5, KM-7, KM-8 i `feb-bez-kamienia`); foldery `ETP-1-testy`,
  `ETP-2-pierwsze-aplikacje-u-uzytkownikow` i `bez-kamienia` zniknęły, ich pliki są w folderach kamieni `feb-`.
- Pierwsze uruchomienie nie przeniosło 5 folderów kamieni (pliki z etapów założyły je wcześniej); dokończyło je drugie
  uruchomienie, a przyczynę usuwa PMO 2.23.1. Podwójny `ZAD-095-kod.md`: została nowsza wersja w `feb-KM-3`.
- PR #6 z gałęzi `materialy/febo` scalony do main 03.12.2026 o 12:10; Canexpol pobrał 265 zmian bez konfliktów.

## Stan końcowy (04.12.2026)

- Półka Canexpolu zgodna z main: nic do pobrania, nic do PR, konflikty 0.
- W `outputs/` są tylko foldery z przedrostkiem: 4 `cnx-` i 8 `feb-`.

## Co zostało

- Instrukcja projektu: ścieżka `outputs/KM-2-fundament-wdrozenia-gotowy/zasady-pr-canexpolu-do-rdzenia.md`
  do poprawy na `cnx-KM-2-…` przez skrzynkę zmian.
