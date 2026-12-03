<!--
opis: Notka zadania kodu ZAD-352: https://github.com/SmallBigSteps/intranet/pull/new/zad-352-kierownik-dzialu-z-podleglosci
rodzaj: wynik
zadanie: ZAD-352
kamien: KM-7 UX i UY
rozmowa: ZAD-352 Kierownik działu z podległości
zmiana: 02.12.2026, ZAD-352 Kierownik działu z podległości
status: do akceptacji
-->
# ZAD-352: Kierownik działu z podległości (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-352-kierownik-dzialu-z-podleglosci
- Co zmieniono: Kierownik działu wyliczany z podległości (BR-DIR-026): API podaje listę heads, ekran pokazuje wszystkich kierowników, wskazanie kadr ma pierwszeństwo; kontrakt core-accounts 3.17 i plik decyzji. Gałąź zad-352-kierownik-dzialu-z-podleglosci, commit f2ed200.
- Jak sprawdzić: Po scaleniu na dev, Struktura i kontakty: na liście 'kier. …' przy działach, 'Biuro i zakupy' z dwoma nazwiskami; widok działu 'Biuro i zakupy' z 'Kierownicy' i dwoma telefonami; w schemacie podpis działu na obu kafelkach. CI: test_rules.py::test_br_dir_026_*.
