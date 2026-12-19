<!--
opis: Notka zadania kodu ZAD-067: https://github.com/SmallBigSteps/intranet/commit/7f95c6b40d043f07461079523d408e0edf2fab44
rodzaj: wynik
zadanie: ZAD-067
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad028WidokKontrahentowWaproW
zmiana: 15.12.2026, zad028WidokKontrahentowWaproW
status: do akceptacji
instancja: canexpol
-->
# ZAD-067: Rola kontrahenta dostawca (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/7f95c6b40d043f07461079523d408e0edf2fab44
- Co zmieniono: Rejestr kontrahentów: trzecia stała rola supplier („dostawca”) obok client i carrier, migracja 0003, wymiar zadań „Dostawca”, kontrakty core-contractors 1.4, core-tasks 4.26, glossary 1.2, testy. Gałąź canexpol/zad-067-rola-dostawca, PR zakłada Paweł.
- Jak sprawdzić: make check zielony na lab (2243 testy powłoki z pakietem Canexpol, w tym 17 testów kontrahentów ZAD-028); po scaleniu: migracja contractors 0003 przechodzi, w zadaniach jest wymiar Dostawca, kontrahent może mieć jednocześnie role klient i dostawca.
