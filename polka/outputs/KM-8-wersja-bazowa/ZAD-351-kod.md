<!--
opis: Notka zadania kodu ZAD-351: https://github.com/SmallBigSteps/intranet/pull/new/zad-351-makiety-poza-rdzeniem
rodzaj: wynik
zadanie: ZAD-351
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-351 Makiety FEBO poza rdzeniem
zmiana: 30.11.2026, ZAD-351 Makiety FEBO poza rdzeniem
status: do akceptacji
-->
# ZAD-351: Makiety FEBO poza rdzeniem (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-351-makiety-poza-rdzeniem
- Co zmieniono: Rdzeń bez makiet LogTMS i Optima: usługi dev, seed i P6 z wdrożenia przez interfejs dev/, kontrole czytają źródła z dev/checks.json wdrożenia, neutralne nazwy w testach, kontrakty hooks 2.5, core-sources 2.2, permissions 2.3, fixtures 2.4. Wymaga PR wdrożenia https://github.com/feboLogisticGit/febo-intranet-wdrozenie/pull/new/zad-351-makiety-febo (scalić najpierw). Opisy obu PR w ZAD-351-opisy-PR.md.
- Jak sprawdzić: Najpierw scalić PR wdrożenia, potem rdzenia; CI Backend i Backend without a deployment. Na dev: make deploy, make seed, make p6 = P6: PASSED. Bez wdrożenia docker compose config --services bez makiet, git grep logtms|optima w rdzeniu tylko stare migracje.
