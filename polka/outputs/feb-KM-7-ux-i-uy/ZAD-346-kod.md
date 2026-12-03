<!--
opis: Notka zadania kodu ZAD-346: https://github.com/SmallBigSteps/intranet/pull/new/zad-346-struktura-na-telefonie
rodzaj: wynik
zadanie: ZAD-346
kamien: KM-7 UX i UY
rozmowa: ZAD-346 Struktura na telefonie
zmiana: 30.11.2026, ZAD-346 Struktura na telefonie
status: do akceptacji
-->
# ZAD-346: Struktura na telefonie (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-346-struktura-na-telefonie
- Co zmieniono: Struktura i kontakty na telefonie: poniżej 768 px lista i szukanie na całą szerokość bez pustej karty, karta osoby lub grupy zastępuje listę z przyciskiem „Wróć do listy”, e-mail w wierszu osoby pod nazwiskiem; Schemat i Widok działu bez zmian. Kontrakt core-ui 2.48 i decyzja struktura-na-telefonie-zad346.
- Jak sprawdzić: Na dev, telefon albo DevTools 390 px: Struktura i kontakty → Lista: brak przewijania w bok i brak pustej karty; wybór osoby otwiera kartę zamiast listy; „Wróć do listy” wraca w to samo miejsce. CI: vitest (blok „telefon (ZAD-346)”), e2e 08-widths przy 375 i 390 px.
