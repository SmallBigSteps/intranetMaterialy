<!--
opis: Opis zmian PMO 2.22.0 i Repozytorium projektów 1.5.0: pliki innej instancji na wspólnej półce (np. FEBO ZAD-016) nie wiążą się z zadaniami Canexpolu o tym samym kodzie.
rodzaj: wynik
zadanie: ZAD-017
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad017KodyZadMiedzyInstancjami
zmiana: 02.12.2026, zad017KodyZadMiedzyInstancjami
status: do akceptacji
slowa: pmo 2.22.3, kopia w rozmowie, bez kamienia, potwierdzenie febo, pmo 2.22.2, pmo 2.22.1, foldery kamieni, instancja, febo, materiały wspólne, tryb PR, kody ZAD, kontrola półki, pmo 2.22.0, repo_projektow 1.5.0
instancja: canexpol
-->
# ZAD-017: kody ZAD między instancjami

Wydanie: 02.12.2026. Moduły: **PMO 2.22.0** (paczka `pmo-2.22.0.tar.gz`) i **Repozytorium projektów 1.5.0** (paczka `repo_projektow-1.5.0.tar.gz`).

## Problem

Wspólne repozytorium materiałów `SmallBigSteps/intranetMaterialy` (tryb „Zmiany przez PR”) przynosi na półkę Canexpolu pliki FEBO.
W ich nagłówkach są kody zadań z backlogu FEBO. Portal Canexpolu wiązał je z własnymi zadaniami o tym samym kodzie:

| Kod | Plik FEBO | Skutek przed zmianą |
|---|---|---|
| ZAD-016 | `ETP-1-testy/scenariusz-odbioru-fundamentu-KM-1.html` | kontrola DO AKCEPTACJI uznałaby go za wynik ZAD-016 Canexpolu |
| ZAD-007 | `KM-2-…-febo/ZAD-007-kod.md` | jak wyżej, ZAD-007 |
| ZAD-005 | dwa pliki docx w `ETP-2-…` | jak wyżej, ZAD-005 |

Do tego kontrola poranna zgłaszała 4 foldery FEBO jako „folder bez kamienia w projekcie”. Na półce było 96 plików FEBO z kodem zadania.
Backlog Canexpolu dochodzi dziś do ZAD-036, a na półce są już pliki FEBO z kodami wyższymi (ZAD-038 i dalej).
Kolizje przybywałyby więc z każdym nowym zadaniem.

## Rozwiązanie (decyzja: pole „instancja”)

Każdy plik półki ma przypisaną instancję. Kod zadania łączy plik z backlogiem tylko wtedy, gdy plik należy do tej instancji.

1. **Pole nagłówka `instancja`** (np. `instancja: canexpol`). Odkładanie wyniku (`pmo:odloz`) dopisuje je samo.
   Ma wartość jednakową w każdym portalu, więc nie tworzy różnic w wymianie materiałów.
2. **Plik bez tego pola** (starsze pliki, docx, xlsx): instancję ustala historia `main` materiałów. Liczy się autor commitu, który dodał plik.
   Portal zapisuje commity jako `portal@<instancja>.redai.pl`. Przy scaleniu ze spłaszczeniem źródłem jest opis „Materiały z portalu <instancja>”.
   Gdy plik dodano kilka razy, liczy się najnowsze dodanie. Zmiana nazwy liczy się jako dodanie.
3. **Plik, którego nie ma w `main`**, albo projekt poza trybem PR: plik należy do tej instancji, czyli działa jak dotąd.

Nazwa tej instancji jest taka sama jak w gałęzi `materialy/<instancja>`. Pochodzi z ustawienia `repo_materialy_instancja`, a gdy go brak, z pierwszego członu adresu portalu (canexpol, febo).

## Co się zmieniło

**Repozytorium projektów 1.5.0**
- Cykl wymiany w trybie PR po pobraniu `main` liczy mapę pochodzenia plików i zapisuje ją w `storage/app/repo-materialy/<projekt>/pochodzenie.json`.
  Mapa przelicza się tylko wtedy, gdy zmienił się `main`. Błąd przy liczeniu nie przerywa wymiany.
- Haki dla PMO: `pochodzenieMaterialow` (działa tylko w trybie PR) i `instancjaMaterialow`.
- Polecenie `repo-projektow materialy-pochodzenie <projekt>` przelicza mapę z lokalnej kopii i pokazuje liczbę plików według instancji.

**PMO 2.22.0**
- Indeks półki ma kolumnę `pmo_pliki.instancja` (migracja `2026_12_02_100000`): nazwa innej instancji albo puste pole dla własnego pliku.
- Pliki innej instancji są pomijane w:
  - kontroli przy DO AKCEPTACJI (plik wyniku zadania),
  - kontroli porannej (zadanie DO AKCEPTACJI bez pliku),
  - „Ostatnio dostarczone” w `_STAN.md`.
- Kontrola poranna nie zgłasza „folderu bez kamienia” dla folderów `outputs/`, w których są wyłącznie pliki innej instancji. Folder mieszany i folder pusty zgłasza jak dotąd.
- Widok półki pokazuje przy pliku innej instancji kod z jej nazwą (np. „FEBO ZAD-081”), bez statusu z backlogu tej instancji. Widok pliku pokazuje pole „Instancja”.
- Spisy folderów (`_WIKI.md`) zostały bez zmian (kod bez prefiksu). Dlatego wymiana nie dostaje różnic zależnych od instancji.
- `pmo:polki-kamienie` (jednorazowe przenoszenie z etapów do kamieni) pomija półki w trybie PR.

Zależność: PMO 2.22.0 działa też bez Repozytorium projektów 1.5.0. Wtedy rozpoznaje tylko pliki z polem `instancja` w nagłówku.

## Sprawdzenie w Canexpolu (02.12.2026)

| Sprawdzenie | Wynik |
|---|---|
| Mapa pochodzenia, intranet (`main` f8008b0) | 177 plików: FEBO 160, Canexpol 17 |
| Indeks półki | 186 plików: 160 FEBO, 26 własnych; z kodem zadania 96 FEBO, 11 własnych |
| ZAD-016 / ZAD-007 / ZAD-005 | ZAD-016 bez pliku; ZAD-007 i ZAD-005 tylko z własnymi plikami Canexpolu |
| Kontrola poranna: folder bez kamienia | 0 (przedtem 4 otwarte uwagi o folderach FEBO, zamknięte) |
| Kontrola zadań DO AKCEPTACJI | 0 uwag |
| Widok półki (admin, zwykły użytkownik) | 200; pliki FEBO jako „FEBO ZAD-0xx” bez statusu, własne z kodem i statusem |
| Sucha próba wymiany materiałów | bez błędów, żaden plik FEBO nie trafia do PR |
| Portal (`portal-smoke`) | WYNIK: OK |

Kopia tabeli `pmo_pliki` sprzed migracji: `storage/kopie/20261202-1444-pmo_pliki.sql`.

## Instalacja w FEBO

1. **PMO 2.22.0**: publikacja w katalogu redAi (https://redai.pl/dev/, paczka `pmo-2.22.0.tar.gz`). Migracja wykona się przy aktualizacji.
2. **Repozytorium projektów 1.5.0**: moduł spoza katalogu. Wgrać `repo_projektow-1.5.0.tar.gz` tą samą drogą co 1.4.0. Migracji brak.
3. Po instalacji: `repo-projektow materialy-pochodzenie intranet`, potem kontrola półki na żądanie albo poczekać na kolejny cykl.
   Pliki Canexpolu (17) dostaną u FEBO oznaczenie „CANEXPOL”.
4. Zmiana jest uniwersalna: po wdrożeniu w FEBO potwierdzenie po stronie FEBO.

## Potwierdzenie w FEBO (02.12.2026)

W FEBO działają PMO 2.22.0 i Repozytorium projektów 1.5.0. Projekt materiałów wspólnych ma tam nazwę intranet20.
Wersja 1.4.0 nie miała zmian lokalnych, więc folder modułu podmieniono w całości. Migracji nie było.

| Sprawdzenie | Wynik w FEBO |
|---|---|
| Mapa pochodzenia (`main` f8008b0) | 177 plików: FEBO 160, Canexpol 17 (tak samo jak w Canexpolu) |
| Indeks półki intranet20 | 215 plików, w tym 17 Canexpolu (4 z kodem zadania) |
| Widok półki | pliki Canexpolu jako „CANEXPOL ZAD-001/002/005/007”, bez statusu z backlogu FEBO |
| Strona półki (admin, zwykły użytkownik) | 200 |
| Pliki Canexpolu a PR | wszystkie 17 bez zmian względem `main`, żaden nie idzie do PR na `materialy/febo` |
| Sucha próba wymiany | 0 konfliktów; do PR idzie 30 własnych plików FEBO |
| Wymiana godzinowa (7 projektów) | bez błędów |
| Portal (`portal-smoke`) | WYNIK: OK |

Znana uwaga testu styków PMO (S9: 2 błędy przez projekt pomijany) nie wynika z tej aktualizacji.
PMO 2.22.3 zainstalowane w FEBO 02.12.2026 i sprawdzone: obie uwagi o RULES.md zniknęły (otwarte uwagi 9 → 7, zostały tylko sprawy FEBO), przegląd kopii bez porównań z plikami Canexpolu, kamienie wskazują foldery FEBO, sucha próba bez konfliktów i bez plików Canexpolu w PR, ekrany 200, portal-smoke OK. Pliki ZAD-001 i ZAD-005 przejdą w FEBO do KM-2 po scaleniu PR z `materialy/canexpol`.

Drugie sprawdzenie w FEBO (PMO 2.22.2, 02.12.2026): bez linii „BŁĄD”, kamienie KM-1…KM-5, KM-7 i KM-8 wskazują foldery FEBO (KM-6 bez zadań), sucha próba wymiany bez konfliktów i bez plików Canexpolu w PR, ekrany półki 200, portal-smoke OK. Dwie sprawy poprawione w 2.22.3 i przeniesieniem plików (niżej).

## Ograniczenia

- Plik bez nagłówka (docx, xlsx, html bez pola), który dodała inna instancja, a ta instancja go potem nadpisała, nadal należy do tej, która go dodała.
  Pliki z nagłówkiem przechodzą na tę instancję przy odłożeniu przez `pmo:odloz`, bo pole `instancja` jest wtedy nadpisywane.
- Scalenie PR ze spłaszczeniem, przy którym opis nie zawiera „Materiały z portalu <instancja>”: pliki z takiego commitu liczą się jako własne.

## PMO 2.22.1 (02.12.2026)

Kontrola poranna nie zgłasza już uwag o pojedynczych plikach innej instancji (brak nagłówka, brak opisu w spisie, limit linii).
Te pliki porządkuje instancja, która je dodała. Na półce intranet otwarte uwagi spadły z 35 do 2 (obie dotyczą dokumentów w rozmowach Canexpolu).

## PMO 2.22.2 (02.12.2026)

Wynik zadania trafia do folderu kamienia tej instancji: najpierw do folderu o dokładnej nazwie kamienia, potem do folderu o tym samym kodzie.
Foldery z plikami innej instancji są pomijane. Materiały wspólne mają foldery kamieni FEBO o tych samych kodach (KM-3, KM-4), a wyniki Canexpolu trafiały do nich.
Cztery pliki Canexpolu przeniesione do `outputs/cnx-KM-3-kontrola-jakosci-z-ppwr-w-intranecie/` i `outputs/cnx-KM-4-zmiany-rdzenia-z-wdrozenia-canexpol/`; foldery FEBO bez zmian.

Paczka 2.22.2 zastąpiona przez `pmo-2.22.3.tar.gz`.

## PMO 2.22.3 i folder bez kamienia (02.12.2026)

Kontrola kopii w rozmowach (uwaga „kopia w rozmowie” i porządkowanie kopii) porównuje pliki rozmów tylko z plikami własnej instancji.
FEBO dostawało uwagi, że `RULES.md` w rozmowie „inputData” (aplikacje Directory i Standards) ma inną treść niż `zalozenia/RULES.md`,
choć to plik Canexpolu o zupełnie innej treści (reguły Zamówień Surowców), zgodny tylko nazwą.

Folder `outputs/bez-kamienia/` jest wspólny dla obu instancji, bo nie należy do żadnego kamienia. Leżały w nim dwa pliki Canexpolu:
ZAD-001 dostał kamień KM-2 (zasada: każde zadanie ma kamień), a ZAD-005 już go miał. Oba pliki przeniesione do
`outputs/cnx-KM-2-fundament-wdrozenia-gotowy/` (`lista-uzupelniajaca-intranet.md`, `skrocone-nazwy-intranet.md`), więc w `bez-kamienia/` zostają same pliki FEBO.
Przeniesienie pójdzie do materiałów wspólnych w PR z gałęzi `materialy/canexpol` (2 usunięcia z `bez-kamienia/`).

Paczka: `pmo-2.22.3.tar.gz` (obejmuje 2.22.1 i 2.22.2, zastępuje `pmo-2.22.0.tar.gz` przy instalacji w FEBO). Migracji brak.

## Repozytorium projektów 1.5.1 (02.12.2026)

Wymiana materiałów zgłaszała konflikty `_WIKI.md` i `_INSTRUKCJA-PROJEKTU.md`. To nie są dwie wersje jednego pliku, tylko
dwa różne dokumenty: wiki i instrukcja projektu intranet2.0 w FEBO oraz projektu intranet w Canexpolu, które trafiały pod tę samą ścieżkę.
W 1.5.1 te dwa pliki z głównego folderu półki są poza wymianą, tak jak `_STAN.md`: każda instancja trzyma własne,
a wersje w repozytorium zostają nietknięte. Spisy `_WIKI.md` w podfolderach wymieniają się jak dotąd.

W Canexpolu po instalacji sucha próba i wymiana o 21:05 pokazują 0 konfliktów, a karta „Repozytoria projektu” nie ma uwag.
PR #3 (`materialy/canexpol`) nie zmienia wiki ani instrukcji projektu, zawiera przeniesienie dwóch plików z `bez-kamienia/` do KM-2.
FEBO musi zainstalować 1.5.1, żeby przestać wysyłać do `main` swoją wiki i instrukcję. Paczka: `repo_projektow-1.5.1.tar.gz`
(zastępuje `repo_projektow-1.5.0.tar.gz`), migracji brak.
