<!--
opis: Notka zadania kodu ZAD-380: https://github.com/SmallBigSteps/intranet/pull/343
rodzaj: wynik
zadanie: ZAD-380
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-380 Zadanie nieaktywnej grupy niczyje
zmiana: 17.12.2026, ZAD-380 Zadanie nieaktywnej grupy niczyje
status: do akceptacji
instancja: febo
-->
# ZAD-380: Zadanie nieaktywnej grupy niczyje (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/343
- Co zmieniono: Martwe przypisanie (osoba wyłączona, grupa wyłączona, aktywna grupa bez członków) oddaje zadanie roli: trafia do „Moje” osób z rolą zadania; jedno żywe przypisanie zatrzymuje zadanie u adresata. Kontrakty core-tasks 4.28, rules 3.47, BR-TSK-030, decyzja martwe-przypisania-zad380.
- Jak sprawdzić: Zadanie z rolą przypisane tylko do wyłączonej albo pustej grupy (lub wyłączonej osoby) widać w „Moje” osoby z tą rolą; po dołączeniu członka do grupy wraca do „Zadań zespołu”. Testy BR-TSK-030 w api/tests/rules/test_tsk_dashboard.py.
