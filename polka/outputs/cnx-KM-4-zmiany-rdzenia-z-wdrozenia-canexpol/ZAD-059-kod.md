<!--
opis: Notka zadania kodu ZAD-059: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-059-podpowiedzi-pulpitu?expand=1
rodzaj: wynik
zadanie: ZAD-059
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad059PoprawkiPulpituIWydanie
zmiana: 17.12.2026, zad059PoprawkiPulpituIWydanie
status: do akceptacji
instancja: canexpol
-->
# ZAD-059: Poprawki pulpitu i wydanie rdzenia (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-059-podpowiedzi-pulpitu?expand=1
- Co zmieniono: Pulpit: kafle Po terminie i Na dziś w górnym pasku mają dymek (najechanie i Tab, także dla czytnika ekranu) z informacją, że liczą wszystkie widoczne zadania; w przełączniku Moje zadania / Zadania zespołu Tab przechodzi przez oba przyciski, potem przez Pokaż listę (nazwa dla czytnika mówi, której listy dotyczy). Wygląd bez zmian. Kontrakty core-ui 2.57, core-cockpit 3.29, BR-COC-023, testy, wpis w changelog/.
- Jak sprawdzić: Pulpit z zespołem: Tab od Moje zadania idzie do Zadania zespołu, potem do Pokaż listę; link stoi tam gdzie dotąd. Najechanie albo Tab na Po terminie i Na dziś w górnym pasku pokazuje dymek. make check na lab: lint, typecheck i pytest tools zielone; pytest 2332/2333 (test wydajności pod obciążeniem, w powtórce zielony), vitest 1231/1232 (test Controllingu pada też na main, ZAD-063 Controllingu).
