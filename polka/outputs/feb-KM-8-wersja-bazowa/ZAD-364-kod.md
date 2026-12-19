<!--
opis: Notka zadania kodu ZAD-364: https://github.com/SmallBigSteps/intranet/pull/new/zad-364-mediana-panelu-kolejki
rodzaj: wynik
zadanie: ZAD-364
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-364 Niestabilny próg test_jobs_health
zmiana: 17.12.2026, ZAD-364 Niestabilny próg test_jobs_health
status: do akceptacji
instancja: febo
-->
# ZAD-364: Niestabilny próg test_jobs_health (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-364-mediana-panelu-kolejki
- Co zmieniono: Test panelu zdrowia kolejki porównuje próg 300 ms z medianą z pięciu pomiarów po ANALYZE tabeli przebiegów i rozgrzewce (zamiast jednego pomiaru); kontrakt core.jobs 2.16 opisuje sposób pomiaru w §14. Próg i miejsce testu w make test bez zmian. Commit b59ff67.
- Jak sprawdzić: Na dev: make test z wdrożeniem — backend 2654 passed, pokrycie 93,3%, test panelu zielony (plik testów dodatkowo 3× zielony). Czerwone 10 testów frontu (task-claim, task-dock) są niezwiązane, zgłoszone jako ZAD-393.
