<!--
opis: Notka zadania kodu ZAD-074: https://github.com/SmallBigSteps/intranet/pull/368
rodzaj: wynik
zadanie: ZAD-074
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074PrBAplikacjaFirmy
zmiana: 20.12.2026, zad074PrBAplikacjaFirmy
status: do akceptacji
instancja: canexpol
-->
# ZAD-074: PR-B aplikacja Firmy (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/368
- Co zmieniono: Aplikacja Firmy (apps/companies) w repozytorium Intranet w czterech scalonych PR: #361 serwer (model, API, reguły BR-FIR, rola producent, local_only, has_expiry; rdzeń: BR-COC-025 i opis API wszystkich aplikacji), #363 i #365 ekrany z poprawkami decyzji PM, #368 stan karty WAPRO Mag po zniknięciu z pliku i podpis ostatniego odczytu.
- Jak sprawdzić: make check na main (pytest 2528, pokrycie 93,18%, vitest 1359/1359 przed scaleniem #368); make e2e z pakietem Canexpolu (companies w apps.json, COMPANIES_ROLES=client,supplier,carrier,producer): Firmy 10/10. PR: https://github.com/SmallBigSteps/intranet/pull/361, https://github.com/SmallBigSteps/intranet/pull/363, https://github.com/SmallBigSteps/intranet/pull/365, https://github.com/SmallBigSteps/intranet/pull/368
