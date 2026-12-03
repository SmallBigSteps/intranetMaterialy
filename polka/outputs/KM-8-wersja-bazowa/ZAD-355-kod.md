<!--
opis: Notka zadania kodu ZAD-355: https://github.com/SmallBigSteps/intranet/pull/new/zad-355-deklaracje-zastane
rodzaj: wynik
zadanie: ZAD-355
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-355 Testy Płatności psują deklaracje źródeł
zmiana: 01.12.2026, ZAD-355 Testy Płatności psują deklaracje źródeł
status: do akceptacji
-->
# ZAD-355: Testy Płatności psują deklaracje źródeł (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-355-deklaracje-zastane
- Co zmieniono: Testy intake dokładają własne deklaracje do zastanych (Płatności optima/settlements) zamiast je podmieniać; core_intake.source/dataset na SEEDED_TABLES w db_cleanup. Conftest Płatności i kod produkcyjny bez zmian. Gałąź zad-355-deklaracje-zastane (dd43c01).
- Jak sprawdzić: make check z wdrożeniem FEBO i Płatnościami: dotknięte testy 344 zaliczone (przed: 10 nieudanych, 29 z błędem); pełny zestaw 2426 zaliczonych, 0 błędów; pozostałe nieudane to pliki Compose (ZAD-356) i makieta LogTMS bez seeda (ZAD-358). Bez wdrożenia 1633 zaliczone. ruff i mypy czyste.
