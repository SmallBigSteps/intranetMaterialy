<!--
opis: Notka zadania kodu ZAD-062: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-062-slowniki-walut-i-krajow?expand=1
rodzaj: wynik
zadanie: ZAD-062
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad062SlownikiWalutIKrajow
zmiana: 17.12.2026, zad062SlownikiWalutIKrajow
status: do akceptacji
instancja: canexpol
-->
# ZAD-062: Słowniki walut i krajów (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...canexpol/zad-062-slowniki-walut-i-krajow?expand=1
- Co zmieniono: Moduł rdzenia core.dictionaries: kraje ISO z regionami (UE wyznacza kraje UE, chroniony) i kursy NBP z tabeli A pobierane same w dni robocze od 01.01.2026, z datą i numerem tabeli; ekran Słowniki dla administratorów, API wewnętrzne i HTTP, kontrakt core-dictionaries 1.0, reguły BR-DIC-001..009. Gałąź canexpol/zad-062-slowniki-walut-i-krajow; opis PR w pliku ZAD-062-opis-PR.md w rozmowie.
- Jak sprawdzić: make check na lab z wdrożeniem canexpol: API 2376 passed, pokrycie 93,07%, lint i typy zielone; frontend 1245/1246, jedyny błąd w aplikacji Controlling to skutek ZAD-041 (osobne ZAD-085). Ręcznie: Słowniki › Kraje i regiony (250 krajów, UE 27, UE chroniony), Kursy walut › Pobierz teraz (kursy od 01.01.2026 z datą i tabelą, wpis w dzienniku pobrań).
