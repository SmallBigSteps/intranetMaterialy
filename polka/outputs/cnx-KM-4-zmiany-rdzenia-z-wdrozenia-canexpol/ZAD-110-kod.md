<!--
opis: Notka zadania kodu ZAD-110: https://github.com/SmallBigSteps/intranet/pull/370
rodzaj: wynik
zadanie: ZAD-110
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074PrBAplikacjaFirmy
zmiana: 20.12.2026, zad074PrBAplikacjaFirmy
status: do akceptacji
instancja: canexpol
-->
# ZAD-110: Wydanie rdzenia v1.3.0 (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/370
- Co zmieniono: Wydanie rdzenia v1.3.0: sekcja CHANGELOG z 21 plików changelog i 8 wpisów za PR FEBO bez pliku (16 funkcji, 13 poprawek, bez zmian łamiących), w tym aplikacja Firmy. Przegląd intranet2.0: bez uwag. Scalone na main (commit 2d9db47).
- Jak sprawdzić: git log v1.2.0..origin/main --merges: każdy PR #337-#368 ma wpis w sekcji v1.3.0; ls changelog/ zostawia README.md; make check zielony na dev Canexpolu (2559 testów serwera, pokrycie 93,18%, front 1384/1384).
