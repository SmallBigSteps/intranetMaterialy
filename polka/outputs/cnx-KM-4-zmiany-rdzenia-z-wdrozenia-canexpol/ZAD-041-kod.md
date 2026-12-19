<!--
opis: Notka zadania kodu ZAD-041: https://github.com/SmallBigSteps/intranet/pull/318
rodzaj: wynik
zadanie: ZAD-041
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad041OknaIDymkiRdzenia
zmiana: 17.12.2026, zad041OknaIDymkiRdzenia
status: do akceptacji
instancja: canexpol
-->
# ZAD-041: Okna i dymki rdzenia mobilnie (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/318
- Co zmieniono: Okna rdzenia nad przyklejonym nagłówkiem, krzyżyk „Zamknij okno” w prawym górnym rogu każdego rozmiaru, na telefonie pełny ekran (bez potwierdzenia), tło nie zamyka, strona pod oknem stoi; dymek mieści się w ekranie i otwiera dotykiem; kafel wartości z tonem success. Scalony main 92bcd8e (ZAD-383/384/374), kontrakt core-ui 2.56.
- Jak sprawdzić: make check na dev Canexpol zielony (b4e7033: 2026 API, 1114 web), e2e 21/21; telefon 390 px: dowolne okno i Struktura › Schemat › Pełny ekran — krzyżyk w rogu, tło nie zamyka; dymek przy prawej krawędzi w ekranie.
