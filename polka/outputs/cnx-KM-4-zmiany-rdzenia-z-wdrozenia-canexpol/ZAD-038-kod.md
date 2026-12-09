<!--
opis: Notka zadania kodu ZAD-038: https://github.com/SmallBigSteps/intranet/pull/317
rodzaj: wynik
zadanie: ZAD-038
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad038OsobyWWyszukiwarce
zmiana: 08.12.2026, zad038OsobyWWyszukiwarce
status: do akceptacji
instancja: canexpol
-->
# ZAD-038: Osoby w wyszukiwarce (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/317
- Co zmieniono: Struktura i kontakty zgłasza osoby do wyszukiwarki rdzenia (imię i nazwisko, stanowisko, dział, mail, telefon także bez spacji), odświeżanie po zmianie i nocne przeliczenie, konta wyłączone ze stanem i kartą tylko do odczytu (BR-DIR-027, BR-DIR-028).
- Jak sprawdzić: Wyszukiwarka powłoki: fragment nazwiska, działu, maila albo numer telefonu w dowolnym zapisie; wyłączone konto pokazuje stan i kartę tylko do odczytu; make check zielony na 14e140a.
