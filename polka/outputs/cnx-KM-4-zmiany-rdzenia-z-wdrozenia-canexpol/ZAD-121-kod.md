<!--
opis: Notka zadania kodu ZAD-121: https://github.com/SmallBigSteps/intranet/commit/b461b5c868be3be301e9be33ef7dc32fd9103ba8
rodzaj: wynik
zadanie: ZAD-121
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad042PolskieEtykietyPolWapro
zmiana: 21.12.2026, zad042PolskieEtykietyPolWapro
status: do akceptacji
instancja: canexpol
-->
# ZAD-121: Etykiety pól źródła na karcie (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/b461b5c868be3be301e9be33ef7dc32fd9103ba8
- Co zmieniono: Dostawca kart (Provider) może podać słownik polskich etykiet pól (field_labels); karta firmy zwraca listę pól z etykietami w kolejności dostawcy, zakładka Źródło pokazuje etykiety i daty po polsku (DD.MM.RRRR, GG:MM). Bez słownika pola pod własnymi kluczami. Kontrakt core-contractors 1.8, changelog funkcja, bez migracji. Gałąź canexpol/zad-121-etykiety-pol-zrodla, PR do założenia przez PM.
- Jak sprawdzić: Testy Firm z neutralnym wdrożeniem: 82 passed (w tym 2 nowe pytest i 1 nowy vitest). Na dev po wdrożeniu pakietu z field_labels (ZAD-042): Firmy > karta firmy z WAPRO > zakładka Źródło pokazuje Skrót nazwy, Ulica, Kod pocztowy, Miejscowość, Kraj, Zmieniona w WAPRO, a data w formacie DD.MM.RRRR, GG:MM.
