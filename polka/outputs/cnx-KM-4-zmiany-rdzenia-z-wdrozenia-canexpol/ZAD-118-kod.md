<!--
opis: Notka zadania kodu ZAD-118: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-118-firmy-uslugi-opiekunow
rodzaj: wynik
zadanie: ZAD-118
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad118FirmyUslugaOpiekunowKlienta
zmiana: 21.12.2026, zad118FirmyUslugaOpiekunowKlienta
status: do akceptacji
instancja: canexpol
-->
# ZAD-118: Firmy: usługa opiekunów klienta (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-118-firmy-uslugi-opiekunow
- Co zmieniono: Usługa companies.opiekunowie_firmy@1 w aplikacji Firmy (BR-FIR-040): po uuid firmy, z opcjonalnym filtrem rodzaju, zwraca opiekunów z karty (rodzaj, uuid konta, imię i nazwisko, znak aktywne) tylko osobie z companies.user. Gałąź canexpol/zad-118-firmy-uslugi-opiekunow, commit ef70403; opis PR w opis-PR-ZAD-118.md.
- Jak sprawdzić: make check na dev Canexpol (wdrożenie sprzed ZAD-029); pytest apps/companies -k br_fir_040
