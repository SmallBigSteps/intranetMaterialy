<!--
opis: Notka zadania kodu ZAD-079: https://github.com/SmallBigSteps/intranet/pull/384
rodzaj: wynik
zadanie: ZAD-079
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad079LogoWNaglowkuTelefonu
zmiana: 23.12.2026, zad079LogoWNaglowkuTelefonu
status: do akceptacji
instancja: canexpol
-->
# ZAD-079: Logo w nagłówku telefonu (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/384
- Co zmieniono: Pasek na telefonie (poniżej 768 px) pokazuje znak z pakietu marki przed nazwą systemu, w wersji dobranej do trybu jasnego i ciemnego; bez znaku w pakiecie zostaje sama nazwa. PR #384 scalony do main 23.12.2026 (eed87c4).
- Jak sprawdzić: Po wdrożeniu na dev otworzyć pulpit w szerokości 390 px w trybie jasnym i ciemnym: znak stoi przed nazwą systemu. Przy 320 px nazwa łamie się na dwie linie, dzwonek i osoba zostają obok. Od 768 px bez zmian.
