<!--
opis: Notka zadania kodu ZAD-398: https://github.com/SmallBigSteps/intranet/commit/b58de882f4b2c12bf94890188eb860a843904a07
rodzaj: wynik
zadanie: ZAD-398
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-397 AplikacjaFirm · Programista
zmiana: 19.12.2026, ZAD-397 AplikacjaFirm · Programista
status: do akceptacji
instancja: febo
-->
# ZAD-398: Poprawki po ocenie PR-361 (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/b58de882f4b2c12bf94890188eb860a843904a07
- Co zmieniono: Poprawki po ocenie PR #361: wycofanie decyzji everyone_sees_all z wpisem w śladzie (BR-COC-026), odmowa zadań dla roli auto_grant+all (BR-TSK-033), decyzja tylko dla danych wewnętrznych, reference Firm, ślad przy zmianie treści, rozpoznawanie aplikacji po git ls-files. Gałąź zad-398-poprawki-pr361; PR do założenia: https://github.com/SmallBigSteps/intranet/pull/new/zad-398-poprawki-pr361
- Jak sprawdzić: make check; pytest tests/rules/test_coc.py tests/rules/test_tsk_everybodys_role.py; pytest tools/tests/test_schema_apps.py tools/tests/test_schema_types.py
