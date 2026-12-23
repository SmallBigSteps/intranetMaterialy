<!--
opis: Notka zadania kodu ZAD-120: https://github.com/SmallBigSteps/intranet/commit/c89fac526b9dcf198022870492660fbc7cb0a887
rodzaj: wynik
zadanie: ZAD-120
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad120FirmySygnalZmianDla
zmiana: 20.12.2026, zad120FirmySygnalZmianDla
status: do akceptacji
instancja: canexpol
-->
# ZAD-120: Firmy: sygnał zmian dla lokatorów (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/c89fac526b9dcf198022870492660fbc7cb0a887
- Co zmieniono: Usługa wspólna companies.stan_firmy@1 w aplikacji Firmy (BR-FIR-039): dla zapamiętanych uuid firm zwraca firmę po połączeniu, aktywność, kosz, zgłoszenie do dezaktywacji i adres karty; gałąź canexpol/zad-120-firmy-stan-firmy, PR do założenia z linku https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-120-firmy-stan-firmy
- Jak sprawdzić: make check; pytest apps/companies -k br_fir_039
