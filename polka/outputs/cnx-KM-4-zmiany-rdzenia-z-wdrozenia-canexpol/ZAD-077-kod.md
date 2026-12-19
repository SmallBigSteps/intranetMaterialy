<!--
opis: Notka zadania kodu ZAD-077: https://github.com/SmallBigSteps/intranet/pull/358
rodzaj: wynik
zadanie: ZAD-077
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad077IkonaKartyZPakietu
zmiana: 18.12.2026, zad077IkonaKartyZPakietu
status: do akceptacji
instancja: canexpol
-->
# ZAD-077: Ikona karty z pakietu marki (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/358
- Co zmieniono: Karta przeglądarki pokazuje znak firmy z option.logo pakietu marki (mark-on-light / mark-on-dark), wersja wg motywu przeglądarki; bez wdrożenia lub bez znaku brak ikony. Kontrakt core-ui 2.58 §2.7. Scalone do main (PR #358).
- Jak sprawdzić: Build web z INTRANET_BRAND_DIR na brand/ Canexpolu: na karcie znak Canexpol, czarny przy jasnej przeglądarce, biały przy ciemnej; bez INTRANET_BRAND_DIR brak ikony. make check zielony (API 2399, web 1284, pokrycie 89,25%) na 268af08.
