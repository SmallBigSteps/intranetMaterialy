<!--
opis: Notka zadania kodu ZAD-382: https://github.com/SmallBigSteps/intranet/compare/main...zad-382-nip-do-13-znakow?expand=1
rodzaj: wynik
zadanie: ZAD-382
rozmowa: ZAD-382 Zasilanie: NIP do 13 znaków
zmiana: 17.12.2026, ZAD-382 Zasilanie: NIP do 13 znaków
status: do akceptacji
instancja: febo
-->
# ZAD-382: Zasilanie: NIP do 13 znaków (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...zad-382-nip-do-13-znakow?expand=1
- Co zmieniono: Zasilanie przyjmuje numer podatkowy do 13 liter lub cyfr po opcjonalnym kodzie kraju (MK, BA, MD 13 cyfr, RU litera + 12 cyfr); suma kontrolna polskiego NIP-u bez zmian. Test BR-ITK-015, kontrakt core-intake 1.6, wpis w rules.contract 3.47, przewodnik 1.3. Commit 19d3a5b.
- Jak sprawdzić: Testy: tests/rules/test_itk.py -k br_itk_015 (2 przechodzą), razem 87 testów zasilania, kontrahentów i reguł; ruff, mypy, bramka reguł OK. Po scaleniu i wystawieniu na dev: dostawa z contractor_tax_id MK4030003475190 przyjęta bez odrzucenia.
