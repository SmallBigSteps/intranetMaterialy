<!--
opis: Notka zadania kodu ZAD-119: https://github.com/SmallBigSteps/intranet/commit/c4f86edbd986f089599d47c432fcc8b870f4a577
rodzaj: wynik
zadanie: ZAD-119
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad119FirmyPowiazanieDostawcaProducent
zmiana: 21.12.2026, zad119FirmyPowiazanieDostawcaProducent
status: do akceptacji
instancja: canexpol
-->
# ZAD-119: Firmy: powiązanie dostawca–producent (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/c4f86edbd986f089599d47c432fcc8b870f4a577
- Co zmieniono: Firmy: powiązanie dostawca–producent. Zakładki „Producenci” (karta dostawcy) i „Dostawcy” (karta producenta) z komentarzem, dodawanie jednym polem wyszukiwania (firma bez roli dostaje ją, nowa firma = producent „tylko w Intranecie”), usuwanie po potwierdzeniu, historia obu firm; kolumna „Producenci / dostawcy” i wyszukiwanie po nazwie powiązanej na liście; usługa companies.producenci_dostawcy@1 dla Surowców; reguły BR-FIR-042…047, migracja 0002. Gałąź canexpol/zad-119-firmy-producenci-dostawcy, PR do założenia: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-119-firmy-producenci-dostawcy
- Jak sprawdzić: Po scaleniu i wystawieniu na dev Canexpol: karta firmy z rolą Dostawca > zakładka Producenci > wyszukać producenta, dodać z komentarzem; ta sama para widoczna na karcie producenta w zakładce Dostawcy; zmiana komentarza i usunięcie widać w Historii zmian obu firm; lista firm pokazuje kolumnę Producenci / dostawcy i znajduje dostawcę po nazwie producenta. Testy: make check na dev Canexpol (BR-FIR-042…047 w test_rules.py i companies-screens.test.tsx).
