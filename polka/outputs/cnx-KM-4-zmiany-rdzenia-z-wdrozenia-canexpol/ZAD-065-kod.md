<!--
opis: Notka zadania kodu ZAD-065: https://github.com/SmallBigSteps/intranet/pull/351
rodzaj: wynik
zadanie: ZAD-065
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad065IkonaKaflaWStylu
zmiana: 17.12.2026, zad065IkonaKaflaWStylu
status: do akceptacji
instancja: canexpol
-->
# ZAD-065: Ikona kafla w stylu pierwiastka (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/351
- Co zmieniono: Nowy rodzaj ikony kafla w manifeście: symbol w stylu pierwiastka (element:Su:2), rysowany w kaflu, oknie szczegółów, skrótach i wejściu do zadania; w panelu nawigacji i grupie zadań same litery. Kontrakty core-cockpit 3.29 i core-ui 2.57, test zgodności wzorca serwer–przeglądarka.
- Jak sprawdzić: W manifeście aplikacji ustaw icon na element:Su:2 i otwórz kokpit: kafel pokazuje Su z numerem 2 w rogu, panel nawigacji same litery Su; błędna wartość daje ostrzeżenie, nie odmowę.
