<!--
opis: Notka zadania kodu ZAD-128: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-128-status-po-odrzuconym-manifescie
rodzaj: wynik
zadanie: ZAD-128
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad128StatusAplikacjiPoOdrzuconym
zmiana: 21.12.2026, zad128StatusAplikacjiPoOdrzuconym
status: do akceptacji
instancja: canexpol
-->
# ZAD-128: Status aplikacji po odrzuconym manifeście (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/canexpol/zad-128-status-po-odrzuconym-manifescie
- Co zmieniono: Rejestr aplikacji: wpis zostawiony przez odmowę manifestu nie ma daty pierwszej rejestracji (nowe pole first_registered_at), więc pierwsza poprawna rejestracja bierze status z manifestu i zapisuje tenant_registered. Migracja 0010 leczy wpisy zacięte „w budowie” bez śladu rejestracji w audycie. BR-COC-001, kontrakt core-cockpit 3.38, reguły 3.56. make check rdzenia zielony na 941831a (1873 + 983 testy).
- Jak sprawdzić: Na dev: aplikacja z odrzuconym manifestem (np. właściciel procesu bez konta), po założeniu konta i restarcie ma status z manifestu (Firmy: beta), a pobieranie plików działa dla zwykłego użytkownika. Testy: tests/rules/test_coc.py -k br_coc_001, tests/test_cockpit_first_registration.py.
