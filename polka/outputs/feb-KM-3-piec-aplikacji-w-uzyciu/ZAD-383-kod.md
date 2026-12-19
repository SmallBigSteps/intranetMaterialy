<!--
opis: Notka zadania kodu ZAD-383: https://github.com/SmallBigSteps/intranet/pull/new/zad-383-zadania-podejmowanie-i-historia
rodzaj: wynik
zadanie: ZAD-383
kamien: KM-3 Pięć aplikacji w użyciu
rozmowa: ZAD-383 Zadania: podejmowanie i historia
zmiana: 15.12.2026, ZAD-383 Zadania: podejmowanie i historia
status: do akceptacji
instancja: febo
-->
# ZAD-383: Zadania: podejmowanie i historia (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-383-zadania-podejmowanie-i-historia
- Co zmieniono: Zadania: wejście w wolne zadanie od razu je podejmuje (ZGL-23); przy wyjściu bez decyzji okno „Oddaj do grupy” / „Zdejmij podjęcie” / „Zostaw u mnie”; pływający przycisk zadania w ramie powłoki w każdej aplikacji (Podejmij / Zakończ / Oddaj do grupy, numer zadania jako link, ZGL-22); grupowanie listy po dacie utworzenia i terminie liczone w bazie (ZGL-20); historia od najnowszego wpisu (ZGL-24); jedna nazwa oddania w szczegółach. Kontrakt core-tasks 4.27, core-ui 2.54, decyzja podejmowanie-i-historia-zad383, ścieżka e2e 2 dopasowana. Gałąź zad-383-zadania-podejmowanie-i-historia, ostatni commit 61dd4fb.
- Jak sprawdzić: Na dev po scaleniu: wejść w wolne zadanie (stan „Podjęte przez Ciebie”), wyjść okruszkiem bez decyzji (okno z wyborem), z zadania kliknąć „Otwórz w aplikacji” (pływający przycisk z numerem zadania, Zakończ działa), na liście zadań grupowanie Utworzone i Termin (Dziś / Wczoraj / …), w szczegółach historia od najnowszego. Testy: vitest 899/899, pytest zadań 294, typecheck i lint czyste; scenariusz odbioru KM-1 kroki 2.3–2.6 wymagają poprawki (osobne zadanie w IntranetWdrozenieFebo).
