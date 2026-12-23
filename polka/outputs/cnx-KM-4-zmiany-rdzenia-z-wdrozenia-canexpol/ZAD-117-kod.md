<!--
opis: Notka zadania kodu ZAD-117: https://github.com/SmallBigSteps/intranet/commit/2df6dc49a08b3f8ae7b65878ab7b205ab38db4de
rodzaj: wynik
zadanie: ZAD-117
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad117FirmyUslugaSzybkiegoDodania
zmiana: 21.12.2026, zad117FirmyUslugaSzybkiegoDodania
status: do akceptacji
instancja: canexpol
-->
# ZAD-117: Firmy: usługa szybkiego dodania (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/2df6dc49a08b3f8ae7b65878ab7b205ab38db4de
- Co zmieniono: Usługa wspólna companies.dodaj_firme@1 w Firmach (reguła BR-FIR-041): dodanie dostawcy albo producenta z innej aplikacji według reguł formularza dodania; podobna nazwa w dwóch krokach (podobne, potem mimo_podobnych), istniejący NIP zwraca istniejącą firmę, powtórzenie w 10 minut zwraca tę samą firmę. Gałąź canexpol/zad-117-firmy-usluga-dodania scalona z main (ZAD-111, ZAD-118…121), bez konfliktów.
- Jak sprawdzić: make check na dev Canexpol (lab, wdrożenie z Firmami) na commicie 2df6dc4: ruff i mypy czyste, API 2284 passed / 25 skipped, frontend 1235 passed; test reguły test_br_fir_041_the_add_service_adds_by_the_form_rules.
