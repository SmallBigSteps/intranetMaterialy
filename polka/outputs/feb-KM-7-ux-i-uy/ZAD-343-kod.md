<!--
opis: Notka zadania kodu ZAD-343: https://github.com/SmallBigSteps/intranet/compare/main...zad-343-podpowiedzi-w-polach?expand=1
rodzaj: wynik
zadanie: ZAD-343
kamien: KM-7 UX i UY
rozmowa: ZAD-343 Ucięte podpowiedzi w polach
zmiana: 30.11.2026, ZAD-343 Ucięte podpowiedzi w polach
status: do akceptacji
-->
# ZAD-343: Ucięte podpowiedzi w polach (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...zad-343-podpowiedzi-w-polach?expand=1
- Co zmieniono: Podpowiedzi w polach szukania skrócone do najwyżej 22 znaków (belka 'Szukaj: numer, firma', Struktura 'Imię, nazwisko, dział…', Standardy 'np. odprawa, awizacja'); pełna treść w dymku pod polem i w opisie dla czytnika ekranu. Zasada w core-ui 2.46 §8 (commit 780a6f5 na main).
- Jak sprawdzić: Komputer 1440 px, tryb jasny i ciemny: belka, Struktura i kontakty, Standardy FEBO — podpowiedź widać w całości; po najechaniu na puste pole pod nim dymek z pełną treścią; po wpisaniu znaku dymek znika.
