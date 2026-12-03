<!--
opis: Notka zadania kodu ZAD-358: https://github.com/feboLogisticGit/febo-intranet-wdrozenie/compare/main...zad-358-makieta-logtms-bez-seeda?expand=1
rodzaj: wynik
zadanie: ZAD-358
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-358 Testy wdrożenia bez seeda
zmiana: 01.12.2026, ZAD-358 Testy wdrożenia bez seeda
status: do akceptacji
-->
# ZAD-358: Testy wdrożenia bez seeda (zmiana w kodzie)

- PR: https://github.com/feboLogisticGit/febo-intranet-wdrozenie/compare/main...zad-358-makieta-logtms-bez-seeda?expand=1
- Co zmieniono: Sześć tabel planera przeniesione z SQL seeda do schematu makiety LogTMS (docker/logtms-mock/init.sql); seed tylko czyści i wypełnia. Nowy test tests/test_logtms_mock_schema.py: init.sql tworzy każdą tabelę z listy dozwolonych. Test w tests/shell: seed nie tworzy tabel. Komunikat pustej historii wpłat wskazuje też make seed. Kontrakty: logtms 2.2 (§4.7), makiety 1.1.
- Jak sprawdzić: Na dev w osobnej kopii (projekt Compose zad358, świeży wolumen): bez seeda 6 testów pada wyłącznie komunikatami o pustej makiecie / uruchom make seed, 0 błędów brakującej tabeli; po make seed 275 passed, 5 skipped; testy repozytorium wdrożenia 89 passed. Nowy test schematu pada na init.sql z main (brak 6 tabel). Makieta, której nigdy nie zasiano po 28.11 i nie ma tabel planera: make deployment-task TASK=logtms-mock-reset && make seed.
