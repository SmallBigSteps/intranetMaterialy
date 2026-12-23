<!--
opis: Notka zadania kodu ZAD-075: https://github.com/SmallBigSteps/intranet/pull/354
rodzaj: wynik
zadanie: ZAD-075
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad075ZadaniaTozsamosciDwaPrzypadki
zmiana: 17.12.2026, zad075ZadaniaTozsamosciDwaPrzypadki
status: do akceptacji
instancja: canexpol
-->
# ZAD-075: Zadania tożsamości: dwa przypadki (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/354
- Co zmieniono: Rejestr kontrahentów: zadanie 'Dwie kartoteki jednego kontrahenta' wycofuje się samo z powodem 'Duplikat zniknął u źródła', gdy w pliku zostaje mniej niż 2 żywe karty z NIP-em firmy (zniknięcie karty, wycofanie przez dzierżawcę, zmiana lub usunięcie NIP-u); powrót duplikatu = kolejne zadanie serii. Porównanie tylko z ostatnim pytaniem serii (Y→Z→Y) zostaje jak dziś, utrwalone testem i komentarzem. Kontrakt core-contractors 1.7.
- Jak sprawdzić: Testy w api/tests/test_contractors.py (duplikat znika u źródła, zostaje, zamknięty przez osobę, wraca, wycofanie przez dzierżawcę, Y→Z→Y); make check: backend zielony.
