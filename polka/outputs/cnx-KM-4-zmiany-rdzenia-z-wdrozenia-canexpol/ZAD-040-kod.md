<!--
opis: Notka zadania kodu ZAD-040: https://github.com/SmallBigSteps/intranet/commit/74dfcbde2d1e2ec8c096e899606ef87879d69c28
rodzaj: wynik
zadanie: ZAD-040
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad040ZalacznikiWWyszukiwarcePo
zmiana: 09.12.2026, zad040ZalacznikiWWyszukiwarcePo
status: do akceptacji
instancja: canexpol
-->
# ZAD-040: Załączniki w wyszukiwarce po nazwie (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/74dfcbde2d1e2ec8c096e899606ef87879d69c28
- Co zmieniono: Wyszukiwarka znajduje załączniki (core.files) po nazwie pliku i rodzaju dokumentu, bez treści, w wynikach i podpowiedziach. Widzi je tylko ten, kto może plik otworzyć (dostęp do aplikacji i imienna zgoda, bez wyjątku dla admina). Wynik pokazuje, do czego plik jest przypięty (przez visible_to), a pliki z kosza, kwarantanny i usunięte po retencji są pominięte. Kontrakty core-search 3.4 i core-files 3.11. Gałąź canexpol/zad-040-zalaczniki-w-wyszukiwarce, PR do założenia przez PM.
- Jak sprawdzić: make check zielony (1906 testów API, 931 web); testy api/tests/test_search_files.py; w wyszukiwarce wpisać fragment nazwy pliku albo rodzaj dokumentu, np. Umowa
