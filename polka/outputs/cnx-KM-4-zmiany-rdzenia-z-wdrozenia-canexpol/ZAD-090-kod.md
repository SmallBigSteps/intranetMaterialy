<!--
opis: Notka zadania kodu ZAD-090: https://github.com/SmallBigSteps/intranet/commit/22ffa33d93394349a754eaf65e8d75a2d3af724f
rodzaj: wynik
zadanie: ZAD-090
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad088Aktualizacja
zmiana: 18.12.2026, zad088Aktualizacja
status: do akceptacji
instancja: canexpol
-->
# ZAD-090: Katalog wdrożenia dev z .env (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/22ffa33d93394349a754eaf65e8d75a2d3af724f
- Co zmieniono: make deploy czyta katalog kopii wdrożeniowej z DEPLOY_DIR w .env dev (domyślnie jak dotąd ścieżka FEBO); dev Canexpolu wdraża się bez podawania katalogu. Gałąź canexpol/zad-090-katalog-wdrozenia-z-env, PR do założenia przez PM.
- Jak sprawdzić: Na dev Canexpolu make deploy bez argumentów kończy się Deployed …@22ffa33; make check: rdzeń zielony (2406 testów), 1 niezwiązany test controllingu BR-CTL-015
