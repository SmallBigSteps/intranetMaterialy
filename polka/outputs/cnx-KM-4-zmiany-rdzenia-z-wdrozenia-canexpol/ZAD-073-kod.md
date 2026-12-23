<!--
opis: Notka zadania kodu ZAD-073: https://github.com/SmallBigSteps/intranet/commit/fd71a36e3f0290fe1d1d4d0d70a60f769355d8ab
rodzaj: wynik
zadanie: ZAD-073
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad073RolaProducentWRdzeniu
zmiana: 17.12.2026, zad073RolaProducentWRdzeniu
status: do akceptacji
instancja: canexpol
-->
# ZAD-073: Rola producent w rdzeniu (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/fd71a36e3f0290fe1d1d4d0d70a60f769355d8ab
- Co zmieniono: Rejestr kontrahentów: rola producer („producent”), migracja contractors 0005 (tylko choices), kontrakt core-contractors 1.6 (§4, §7.1, §7.2, §9, §14), słownik 1.3, kartoteka producentów w sources_kit i 3 testy. Gałąź canexpol/zad-073-rola-producent; PR zakłada Paweł Mazek: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-073-rola-producent (opis PR w PR-opis-ZAD-073.md w plikach rozmowy). Przegląd FEBO: tak (dane wspólne).
- Jak sprawdzić: make check zielony na lab na fd71a36: api 2333 passed, 6 skipped, pokrycie 93,13%; web 1223 passed; pytest tests/test_contractors.py 50 passed (testy ze słowem producer).
