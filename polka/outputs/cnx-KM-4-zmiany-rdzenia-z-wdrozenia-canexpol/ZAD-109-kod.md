<!--
opis: Notka zadania kodu ZAD-109: https://github.com/SmallBigSteps/intranet/commit/0de462c2576ebba3cdb30d3646ec6103cb55f5ba
rodzaj: wynik
zadanie: ZAD-109
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad109FirmyUslugaWyszukiwaniaFirm
zmiana: 20.12.2026, zad109FirmyUslugaWyszukiwaniaFirm
status: do akceptacji
instancja: canexpol
-->
# ZAD-109: Firmy: usługa wyszukiwania firm (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/0de462c2576ebba3cdb30d3646ec6103cb55f5ba
- Co zmieniono: Usługa wspólna companies.wyszukaj_firme@1 w aplikacji Firmy (BR-FIR-038) i testy rejestru usług rdzenia odporne na oferty zainstalowanych aplikacji; gałąź canexpol/zad-109-firmy-usluga-wyszukiwania, PR do założenia z linku https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-109-firmy-usluga-wyszukiwania
- Jak sprawdzić: make check; pytest apps/companies -k br_fir_038
