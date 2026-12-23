<!--
opis: Notka zadania kodu ZAD-058: https://github.com/SmallBigSteps/intranet/pull/328
rodzaj: wynik
zadanie: ZAD-058
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad058TestyProcedurZPrzedrostkiem
zmiana: 17.12.2026, zad058TestyProcedurZPrzedrostkiem
status: do akceptacji
instancja: canexpol
-->
# ZAD-058: Testy procedur z przedrostkiem wdrożenia (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/328
- Co zmieniono: Bez nowego PR: testy Standardów biorą przedrostek z STANDARDS_REFERENCE_PREFIX od PR #328 (ZAD-010, scalony 09.12.2026, w v1.1.0 i v1.2.0). Na dev Canexpolu (v1.2.0, przedrostek CNX) 4 testy z opisu zadania przechodzą; make check: 2278 passed, 2 błędy spoza Standardów (wydajność jobs_health pod obciążeniem lab, controlling BR-CTL-015).
- Jak sprawdzić: Na lab w /srv/intranet-dev/rdzen: make check (pakiet canexpol); testy apps/standards bez błędów, w tym test_br_std_031_the_curator_sets_the_code_that_goes_into_identifiers, test_the_application_answers_under_its_own_address i oba test_br_std_015 z opisu.
