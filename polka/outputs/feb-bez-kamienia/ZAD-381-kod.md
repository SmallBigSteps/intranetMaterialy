<!--
opis: Notka zadania kodu ZAD-381: https://github.com/SmallBigSteps/intranet/pull/new/zad-381-pola-pomijane-w-zmianach
rodzaj: wynik
zadanie: ZAD-381
rozmowa: ZAD-381 Zasilanie: pola pomijane w zmianach
zmiana: 14.12.2026, ZAD-381 Zasilanie: pola pomijane w zmianach
status: do akceptacji
instancja: febo
-->
# ZAD-381: Zasilanie: pola pomijane w zmianach (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-381-pola-pomijane-w-zmianach
- Co zmieniono: Pole deklaracji compare: false: zapisywane, ale nie liczone jako zmiana; przeliczenie skrótów w kolejce po zmianie; kontrakt core-intake 1.5, BR-ITK-018, decyzja, przewodnik 1.2. Commit f85a8aa.
- Jak sprawdzić: pytest tests/rules/test_itk.py -k br_itk_018; po scaleniu ZAD-071 (compare: false przy exported_at) pełny stan Optimy bez zmian daje 0 zmienionych i kończy się bez 504 na dev
