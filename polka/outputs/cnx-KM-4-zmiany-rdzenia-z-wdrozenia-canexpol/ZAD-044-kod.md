<!--
opis: Notka zadania kodu ZAD-044: https://github.com/SmallBigSteps/intranet/pull/325
rodzaj: wynik
zadanie: ZAD-044
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad045WdrozeniaCanexpolNaTest
zmiana: 09.12.2026, zad045WdrozeniaCanexpolNaTest
status: do akceptacji
instancja: canexpol
-->
# ZAD-044: Nazwa stosu Compose w ustawieniach (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/325
- Co zmieniono: Nazwa stosu Compose na test i prod z ustawienia INTRANET_COMPOSE_PROJECT w pliku środowiska (domyślnie febo-intranet-<env>), zapamiętana przy pierwszym wdrożeniu w /srv/intranet/<env>.stos; skrypty odmawiają przy zmianie nazwy i gdy test i prod dostałyby tę samą. Scalone do main 09.12.2026 (d738448).
- Jak sprawdzić: make check samego rdzenia zielone (pytest 1659 passed, vitest 757 passed); testy tools/tests/test_deploy_stack_name.py i test_deploy_versions.py; skan sekretów bez znalezisk; PR #325 scalił PM (wyniku CI na GitHubie nie da się odczytać z portalu, repozytorium jest prywatne).
