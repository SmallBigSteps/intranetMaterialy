<!--
opis: Uwagi dla redAi do paczki PMO 2.20.2 z Canexpolu: prośba o przyjęcie do katalogu, po co zmiana i co w niej jest.
rodzaj: wynik
zadanie: ZAD-003
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad003RepozytoriumMaterialow
zmiana: 02.12.2026, zad003RepozytoriumMaterialow
status: do akceptacji
instancja: canexpol
-->
# PMO 2.20.2: uwagi dla redAi

- Paczka: `pmo-2.20.2.tar.gz` (163 pliki, cały folder `pmo/`, bez `*.bak*` i `.zrodlo.json`)
- Źródło: portal Canexpol (canexpol.redai.pl), czat „zad003repozytoriummaterialow”, ZAD-003 projektu intranet
- Zgłasza: Paweł Mazek (pawel.mazek@smallbigsteps.pl), 24.11.2026
- Podstawa: PMO 2.20.1 z katalogu redAi (wersja w katalogu 24.11.2026); zmiana wpisana w `DZIENNIK-ZMIAN.md` instancji Canexpol
- Numeracja: w instancji Canexpol zmiana działa lokalnie jako 2.20.1.1; w paczce ma numer 2.20.2 (format x.y.z katalogu), komentarze w kodzie i wpis w `zmiany` też

## Prośba

Przyjęcie zmiany do katalogu jako **PMO 2.20.2**. Wtedy FEBO i Canexpol dostaną ją z synchronizacji, a nocna synchronizacja nie nadpisze jej w Canexpolu.
Gdy w katalogu pojawi się wcześniej inna 2.20.2 albo nowsza, prosimy o przeniesienie tych zmian do kolejnego numeru.

## Po co

Repozytorium materiałów produktu intranet (`SmallBigSteps/intranetMaterialy`) jest wspólne dla kilku instancji
(dziś Canexpol i FEBO). W trybie lustra każda instancja wysyła półkę na `main` w całości i nadpisuje zmiany innych.
Moduł `repo_projektow` 1.4.0 dodaje tryb „Zmiany przez PR”: najpierw pobranie `main`, zmiany innych instancji na półkę,
własne zmiany tylko na gałąź `materialy/<instancja>`. PMO pokazuje ten tryb na karcie „Repozytoria projektu”.

Tryb jest ustawieniem projektu (checkbox), a nie przypisaniem do projektu intranet: działa dla każdego przyszłego produktu.

## Zmiany (4 pliki, bez migracji)

| Plik | Zmiana |
|---|---|
| `narzedzie.php` | wersja 2.20.2, opis w `zmiany` |
| `src/Uslugi/RepozytoriaKarta.php` | trasa `tryb` przekazywana z haka `stanRepozytoriow` modułu repo_projektow; pola `tryb_pr`, `galaz_pr`, `link_pr`, `konflikty`; uwaga na karcie, gdy są konflikty z `main` |
| `src/Polki/Spisy.php` | `uporzadkujKamienie` kończy się od razu, gdy `trybMaterialow($projekt) === 'pr'` (nazwy folderów kamieni w `outputs/` przychodzą wtedy z `main`; inaczej każda instancja przemianowywałaby foldery i PR miałby dziesiątki zbędnych zmian) |
| `widoki/partials/repozytoria.blade.php` | w wierszu materiałów: „Zmiany przez PR, gałąź … · Otwórz PR”; w oknie nowy krok „4. Sposób zmian” z checkboxem (POST na trasę `tryb`), dalsze kroki numerowane od 5 |

## Zgodność

- Bez modułu `repo_projektow` albo z wersją starszą niż 1.4.0 wszystko działa jak w 2.20.1: `Spisy` sprawdza `method_exists(…, 'trybMaterialow')`,
  karta bierze nowe pola z wartością domyślną (`?? null`), a krok „Sposób zmian” jest ukryty, gdy hak nie zwraca trasy `tryb`.
- Brak migracji, nowych tras PMO i nowych uprawnień; checkbox widzą te same osoby co okno materiałów.
- Wygląd: tylko klasy `ui-*`, `wzornik:sprawdz narzedzia/pmo` = 0.

## Sprawdzone w Canexpol (24.11.2026)

- `php -l` wszystkich plików, przebudowa `config/route/view:cache`, `queue:restart`, `portal-smoke`: WYNIK OK.
- Karta „Repozytoria projektu” z włączonym i wyłączonym trybem; projekt bez trybu PR bez zmian.
- Pełny cykl PR (`repo_projektow` 1.4.0) na kopii repozytorium: pobranie, propozycja na gałąź, scalenie, konflikt, usunięcie z kopią.

## Uwagi

- Moduł `repo_projektow` nie jest w katalogu; jego paczka i uwagi są osobno (`repo_projektow-1.4.0-uwagi-dla-redAi.md`).
- Kolejność wdrożenia: FEBO musi mieć tryb PR, zanim ktokolwiek scali pierwszy PR Canexpolu; inaczej wysyłka FEBO w trybie
  lustra usunie z `main` scalone pliki.
- Otwarty temat poza tą zmianą: te same kody ZAD-xxx oznaczają różne zadania w różnych instancjach (ZAD-017 w projekcie intranet).
