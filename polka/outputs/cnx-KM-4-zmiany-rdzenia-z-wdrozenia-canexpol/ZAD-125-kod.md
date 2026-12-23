<!--
opis: Notka zadania kodu ZAD-125: https://github.com/SmallBigSteps/intranet/pull/379
rodzaj: wynik
zadanie: ZAD-125
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad125TestyFirmZWdrozeniem
zmiana: 21.12.2026, zad125TestyFirmZWdrozeniem
status: do akceptacji
instancja: canexpol
-->
# ZAD-125: Testy Firm z wdrożeniem Canexpol (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/379
- Co zmieniono: Testy produktu niezależne od pakietu wdrożenia: Firmy rejestrują manifest z domyślnymi ustawieniami produktu i statusem z manifestu, audyt BR-AUD-008 z zegarem na północ czasu warszawskiego, Standardy przypinają prefiks FEBO, test_seed_e2e zakłada osoby z manifestów wdrożenia. Tylko testy, bez zmian w kodzie produkcyjnym.
- Jak sprawdzić: make check z INTRANET_DEPLOYMENT=canexpol: Firmy, Standardy, tests/rules/test_aud.py i tests/test_seed_e2e.py zielone; na lab (commit 8fd61a8) pytest 2593 passed, web 1409 passed, lint i mypy czyste.
