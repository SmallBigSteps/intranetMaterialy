<!--
opis: Notka zadania kodu ZAD-396: https://github.com/SmallBigSteps/intranet/pull/362
rodzaj: wynik
zadanie: ZAD-396
rozmowa: ZAD-396 Tabela: wyrównanie kolumny
zmiana: 19.12.2026, ZAD-396 Tabela: wyrównanie kolumny
status: do akceptacji
instancja: febo
-->
# ZAD-396: Tabela: wyrównanie kolumny (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/362
- Co zmieniono: Column w Table z @intranet/ui dostał opcję align ('start' | 'center' | 'end') dla nagłówka i komórek kolumny w widoku tabeli; na karcie wartości zostają do lewej. Kontrakt core-ui 2.59, decyzja wyrownanie-kolumny-zad396, 5 testów.
- Jak sprawdzić: W aplikacji ustawić align: 'center' w kolumnie z przyciskami i obejrzeć tabelę na https://dev.febo.redai.pl: nagłówek i przyciski na środku, na wąskim ekranie (karta) do lewej.
