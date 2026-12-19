<!--
opis: Notka zadania kodu ZAD-086: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-086-numeracja-kontraktu-pulpitu?expand=1
rodzaj: wynik
zadanie: ZAD-086
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad059PoprawkiPulpituIWydanie
zmiana: 18.12.2026, zad059PoprawkiPulpituIWydanie
status: do akceptacji
instancja: canexpol
-->
# ZAD-086: Numeracja wersji kontraktu pulpitu (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-086-numeracja-kontraktu-pulpitu?expand=1
- Co zmieniono: Historia kontraktu pulpitu (core-cockpit) po scaleniu #351 i #352 miała dwa wpisy 3.29; wpis scalony jako drugi (dymek zakresu i kolejność Tab, ZAD-059) ma teraz 3.30, nagłówek kontraktu 3.30, plik w changelog/.
- Jak sprawdzić: W docs/contract/core-cockpit.contract.md nagłówek Version 3.30, w sekcji 18 kolejno 3.30 (§6c) i 3.29 (§4); make check na lab jak w notatce zadania.
