<!--
opis: Uwagi dla redAi do modułu Repozytorium projektów 1.4.0: prośba o udostępnienie Canexpolowi i FEBO, zakres zmian i zależność od PMO 2.20.2.
rodzaj: wynik
zadanie: ZAD-003
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad003RepozytoriumMaterialow
zmiana: 02.12.2026, zad003RepozytoriumMaterialow
status: do akceptacji
instancja: canexpol
-->
# Repozytorium projektów (repo_projektow) 1.4.0: uwagi dla redAi

- Paczka: `repo_projektow-1.4.0.tar.gz` (13 plików, cały folder `repo_projektow/`, bez `*.bak*`)
- Źródło: portal Canexpol (canexpol.redai.pl), czat „zad003repozytoriummaterialow”, ZAD-003 projektu intranet
- Zgłasza: Paweł Mazek (pawel.mazek@smallbigsteps.pl), 24.11.2026
- Poprzednia wersja: 1.3.0 (lokalny moduł Canexpolu, ZAD-055, poza katalogiem redAi); zmiana wpisana w `DZIENNIK-ZMIAN.md` instancji

## Prośba

Udostępnienie modułu instancjom, które wdrażają intranet (Canexpol i FEBO), najlepiej jako modułu prywatnego w katalogu,
żeby obie miały tę samą wersję i dalsze poprawki przychodziły z synchronizacji. Manifest mówi dziś, że moduł „nie idzie
do katalogu”, bo uruchamia `git`, `ssh-keygen`, `rsync` i `chown`; decyzja, czy i jak go przyjąć, należy do redAi.
Działa razem z **PMO 2.20.2** (osobna paczka i `pmo-2.20.2-uwagi-dla-redAi.md`); z PMO 2.20.1 działa bez checkboxa na karcie.

## Po co

Repozytorium materiałów `SmallBigSteps/intranetMaterialy` jest wspólne dla kilku instancji. W trybie lustra
każda wysyłka nadpisuje `main` całą półką instancji, więc ostatnia instancja usuwa zmiany pozostałych.
Tryb „Zmiany przez PR” działa jak praca z kodem: pobranie przed wysyłką, wysyłka tylko na własną gałąź, scalenie przez PR.
Tryb jest checkboxem przy dowolnym projekcie (ustawienie `repo_materialy_tryb:<projekt>`), bez przypisania do projektu intranet.
Projekty bez checkboxa (np. wdrożenie jednej firmy) działają jak w 1.3.0.

## Zmiany (bez migracji)

| Plik | Zmiana |
|---|---|
| `src/Uslugi/RepoMaterialyPr.php` | nowy: cykl trybu PR (`cyklPr`, sucha próba), plan zmian, bezpiecznik, przeniesienie z `main` na półkę z kopią, propozycja na gałąź, konflikty i ich rozstrzyganie |
| `src/Uslugi/RepoMaterialy.php` | przełączenie na cykl PR, gdy tryb włączony; tryb, nazwa instancji, gałąź, link do PR, konflikty; wspólne wywołania git |
| `src/Komendy/RepoProjektowCommand.php` | polecenia `materialy-tryb <projekt> pr\|lustro`, `materialy-podglad <projekt>`, `materialy-konflikt <projekt> <plik> main\|portal`, `materialy-bezpiecznik [liczba]` |
| `src/Http/RepoController.php`, `trasy.php` | `POST …/{projekt}/materialy/tryb` (checkbox na karcie PMO), wpis w dzienniku projektu |
| `src/Narzedzie.php` | hak `stanRepozytoriow` zwraca tryb, gałąź, link do PR, konflikty i trasę `tryb`; nowy hak `trybMaterialow` dla PMO |
| `narzedzie.php` | wersja 1.4.0, opis w `zmiany` |

## Jak działa cykl w trybie PR

1. Pobranie `main`; porównanie: ostatnie pobranie, `main`, ostatnia propozycja, półka, zapisane konflikty.
2. Zmiana tylko na `main`: na półkę; nadpisane i usunięte pliki mają kopię w `storage/app/repo-materialy/<projekt>/kopie/<data>/`.
3. Zmiana tylko w portalu: commit na `materialy/<instancja>` (`--force-with-lease`), nigdy na `main`. Instancja: ustawienie `repo_materialy_instancja`, domyślnie pierwszy człon adresu portalu (`febo.redai.pl` → `febo`).
4. Zmiana po obu stronach: konflikt; plik zostaje na półce i nie idzie do PR, dopóki ktoś go nie rozstrzygnie.
5. Nasz PR scalony na `main`: rozpoznany, bez fałszywego konfliktu.
6. Bezpiecznik: ponad 10 usunięć w pobraniu albo w propozycji (`repo_materialy_bezpiecznik`) zatrzymuje cykl.
7. Gałąź zmieniona ręcznie na GitHubie nie jest nadpisywana; identyczne drzewo nie jest wysyłane drugi raz.
8. Poza wymianą: `_STAN.md`, `raw/`, `README.md`, `status/`, pliki ukryte i `*.bak-*`, symlinki, pliki ponad próg. Pochodne `_WIKI.md` w podfolderach: tylko nowe (każda instancja buduje spisy sama).

## Wymagania

- `git`, `ssh`, `rsync` na serwerze; klucz wdrożeniowy repozytorium materiałów z prawem zapisu (jak w 1.3.0).
- Harmonogram: `repo-projektow wymiana` co godzinę (hak `harmonogram`), więc instancja musi mieć działający `schedule:run`.

## Sprawdzone w Canexpol (24.11.2026)

- Scenariusz na kopii bare repozytorium: pierwszy cykl (151 plików z `main`, 17 do PR, 2 konflikty), potem scalenie PR
  i zmiany drugiej instancji (zmiana i usunięcie z kopią, konflikt, kolejna propozycja). Dane testowe usunięte.
- `php -l`, przebudowa cache, `queue:restart`, `portal-smoke`: WYNIK OK. Tryb PR włączony dla projektu intranet,
  sucha próba poprawna; pierwsza wysyłka Canexpolu czeka na zgodę PM.

## Wdrożenie w FEBO (kolejność)

1. Kopia obecnego folderu `repo_projektow` i ustawień `repo_materialy_*`; sprawdzenie, czy FEBO ma ten moduł i w jakiej wersji
   (zmiany lokalne FEBO trzeba porównać przed podmianą).
2. Instalacja 1.4.0 (i PMO 2.20.2), przebudowa cache, `queue:restart`.
3. Checkbox „Zmiany przez PR” przy repozytorium materiałów projektu intranet, potem `repo-projektow materialy-podglad <projekt>`.
4. Pierwszy cykl FEBO (gałąź `materialy/febo`).
5. Dopiero potem scalanie PR Canexpolu; na koniec ochrona gałęzi `main` w `intranetMaterialy` (zmiany tylko przez PR).

Najważniejsze ryzyko: FEBO na lustrze po scaleniu PR Canexpolu usunie z `main` scalone pliki. Kolejność z punktów 3–5 temu zapobiega.
