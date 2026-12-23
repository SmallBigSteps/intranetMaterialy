<!--
opis: Notka zadania kodu ZAD-393: https://github.com/SmallBigSteps/intranet/compare/main...zad-393-testy-frontu
rodzaj: wynik
zadanie: ZAD-393
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-393 Testy frontu zadań czerwone
zmiana: 17.12.2026, ZAD-393 Testy frontu zadań czerwone
status: do akceptacji
instancja: febo
-->
# ZAD-393: Testy frontu zadań czerwone (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...zad-393-testy-frontu
- Co zmieniono: Testy frontu pod jsdom: Request dostaje sygnał przerwania zgodny z Node (undici 7 z pakietu Ubuntu odrzucał sygnał jsdom). Gałąź zad-393-testy-frontu: e9b6972 (poprawka) i 3b88271 (formatowanie pod prettier w CI).
- Jak sprawdzić: CI zielone (lint, format:check, typecheck, test); na dev po wystawieniu make test bez czerwonych testów w web/src/tasks/task-claim.test.tsx i task-dock.test.tsx.
