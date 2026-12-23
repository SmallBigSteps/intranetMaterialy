<!--
opis: Notka zadania kodu ZAD-061: https://github.com/SmallBigSteps/intranet/pull/340
rodzaj: wynik
zadanie: ZAD-061
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad061AplikacjaOgolnaFirmy
zmiana: 15.12.2026, zad061AplikacjaOgolnaFirmy
status: do akceptacji
instancja: canexpol
-->
# ZAD-061: Aplikacja ogólna Firmy (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/340
- Co zmieniono: PR-A Firm scalony do main (8d3ebe1): rejestr kontrahentów dostał łączenie firm bez NIP-u (merge z powodem, merged_into/merged_at, resolve_id), adresata zadań tożsamości wskazywanego przez aplikację (declare_identity_role), sygnały card_attached i contractor_merged, serię zadań tożsamości (nocny przebieg nie pada na zamkniętym zadaniu), raw_tax_id za źródłem i kontrakt core-contractors 1.5; migracja contractors 0004 odwracalna.
- Jak sprawdzić: make check na dev Canexpol (zielony na b4ebaed: api 2293 passed, web 1116); pytest tests/test_contractors.py w obrazie api; kontrakt docs/contract/core-contractors.contract.md §3.3, §7.5, §8, §14.
