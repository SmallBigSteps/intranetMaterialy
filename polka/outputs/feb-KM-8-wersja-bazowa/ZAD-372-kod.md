<!--
opis: Notka zadania kodu ZAD-372: https://github.com/SmallBigSteps/intranet/pull/319
rodzaj: wynik
zadanie: ZAD-372
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-372 Załączniki w wyszukiwarce
zmiana: 09.12.2026, ZAD-372 Załączniki w wyszukiwarce
status: do akceptacji
instancja: febo
-->
# ZAD-372: Załączniki w wyszukiwarce (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/319
- Co zmieniono: Wyszukiwarka znajduje załączniki po nazwie pliku i rodzaju dokumentu (bez treści), tylko tym, kto może plik otworzyć; po przeglądzie tekst pliku zapisany z indeksem, p95 185–199 ms przy 100 tys. obiektów i 100 tys. plików (próg 200 ms).
- Jak sprawdzić: Na dev wpisać w wyszukiwarkę nazwę przypiętego pliku albo rodzaj dokumentu (np. faktura): plik jest w podpowiedziach i wynikach z opisem przypięcia; konto bez dostępu do aplikacji go nie widzi; plik w koszu znika z wyników.
