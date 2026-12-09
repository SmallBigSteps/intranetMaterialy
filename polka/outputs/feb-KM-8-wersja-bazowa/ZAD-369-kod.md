<!--
opis: Notka zadania kodu ZAD-369: https://github.com/feboLogisticGit/febo-intranet-wdrozenie/pull/57
rodzaj: wynik
zadanie: ZAD-369
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-369 Pakiet wdrożenia FEBO pod tag
zmiana: 09.12.2026, ZAD-369 Pakiet wdrożenia FEBO pod tag
status: do akceptacji
instancja: febo
-->
# ZAD-369: Pakiet wdrożenia FEBO pod tag (zmiana w kodzie)

- PR: https://github.com/feboLogisticGit/febo-intranet-wdrozenie/pull/57
- Co zmieniono: Pakiet wdrożenia FEBO pod tag: rdzen.wersja (v1.0.0, 3abe3dd) z testem formatu (PR #57), automat próbnej budowy obrazu FEBO obraz.yml na tagach pakietu (PR #54), rdzeń PR #326 z tagiem v1.0.0, pierwszy tag pakietu v2026-12-09.1 na main wdrożenia. Zasada tagów zmieniona w rdzeniu (c049eb9): tag wysyła człowiek albo rozmowa na jego polecenie. Kroki na test/prod przeniesione do ZAD-151 (człowiek).
- Jak sprawdzić: Actions w febo-intranet-wdrozenie: przebieg obraz.yml dla tagu v2026-12-09.1 zielony; GitHub Release v1.0.0 w rdzeniu; dev: https://dev.febo.redai.pl/healthz 200 (wdrożenie 664944c).
