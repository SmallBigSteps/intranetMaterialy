<!--
opis: Notka zadania kodu ZAD-392: https://github.com/SmallBigSteps/intranet/pull/347
rodzaj: wynik
zadanie: ZAD-392
rozmowa: ZAD-392 Miejsce na dysku dev
zmiana: 17.12.2026, ZAD-392 Miejsce na dysku dev
status: do akceptacji
instancja: febo
-->
# ZAD-392: Miejsce na dysku dev (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/347
- Co zmieniono: make disk-clean usuwa nieużywane obrazy (także z nazwą, starsze niż 1 h), pamięć budowania ponad 10 GB i anonimowe wolumeny bez kontenera; make deploy sprząta przed budową, gdy wolnego jest mniej niż 10 GB, i ostrzega, gdy po sprzątaniu dalej brakuje. Wolumeny z nazwą, kontenery i obrazy stosu zostają. Decyzje w docs/decisions/sprzatanie-dysku-dev-zad392.decisions.md.
- Jak sprawdzić: Na dev (main 7de6af3) make deploy: przed budową 9 GB wolnego, po wdrożeniu 40 GB; ssh dev-febo 'df -h /; docker volume ls' — wolumeny febo-intranet_* na miejscu, dev.febo.redai.pl odpowiada 200.
