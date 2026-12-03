<!--
opis: Notka zadania kodu ZAD-366: https://github.com/SmallBigSteps/intranet/pull/new/zad-366-mail-nazwa-zrodla
rodzaj: wynik
zadanie: ZAD-366
kamien: KM-7 UX i UY
rozmowa: ZAD-366 Mail powiadomienia: nazwa źródła
zmiana: 02.12.2026, ZAD-366 Mail powiadomienia: nazwa źródła
status: do akceptacji
-->
# ZAD-366: Mail powiadomienia: nazwa źródła (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-366-mail-nazwa-zrodla
- Co zmieniono: Mail z powiadomieniem podpisuje źródło nazwą, nie kluczem, tak jak lista zadań: 'shell' = nazwa systemu z wdrożenia, moduł powłoki = nazwa z panelu, aplikacja = nazwa z rejestru (także wycofana); nieznany klucz = bez linii 'Aplikacja:'. Mail z podsumowaniem też z nazwą systemu. Testy kanału (gałąź zad-366-mail-nazwa-zrodla, commit 640ce38).
- Jak sprawdzić: Po scaleniu na dev: powiadomienie mailem (np. przypisanie zadania z aplikacji) ma linię 'Aplikacja: <nazwa z menu>', mail z powłoki 'Aplikacja: Intranet FEBO', podsumowanie też. Lokalnie: pytest tests/rules/test_notify.py tests/rules/test_notify_digest.py; cały backend 1640 zielonych, ruff i mypy czyste.
