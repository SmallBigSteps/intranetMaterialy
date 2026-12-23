<!--
opis: Notka zadania kodu ZAD-126: https://github.com/SmallBigSteps/intranet/compare/main...wydanie/v1.5.0?expand=1
rodzaj: wynik
zadanie: ZAD-126
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad126WydanieRdzeniaV15
zmiana: 21.12.2026, zad126WydanieRdzeniaV15
status: do akceptacji
instancja: canexpol
-->
# ZAD-126: Wydanie rdzenia v1.5.0 (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...wydanie/v1.5.0?expand=1
- Co zmieniono: Wydanie rdzenia v1.5.0: sekcja CHANGELOG z 9 PR scalonymi od v1.4.0 (#372–#378 nowe funkcje Firm: ZAD-111, ZAD-116…ZAD-121; #379 i #380 poprawki: ZAD-125, ZAD-128), 7 plików z changelog/ usuniętych; bez zmian łamiących, migracje odwracalne. make check 538d6e8 z pakietem Canexpol: backend 2648 ok, front 1437 ok, lint ok; jedyny błąd R12 z lokatorów newlab i surowce pobranych spoza repozytorium (bez nich testy narzędzi 324 ok).
- Jak sprawdzić: git log --merges v1.4.0..v1.5.0 pokazuje #372–#380 i PR wydania; Release v1.5.0 na GitHubie po tagu; rdzen.wersja pakietu na v1.5.0 i make deploy na dev (zakładka Źródło karty firmy z polskimi etykietami)
