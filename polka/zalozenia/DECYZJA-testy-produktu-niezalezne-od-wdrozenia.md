<!--
opis: Decyzja: testy produktu same ustawiają domyślne ustawienia produktu i nie zależą od pakietu wdrożenia; zachowanie wdrożenia sprawdzają testy jego pakietu (ZAD-125).
rodzaj: zalozenie
zadanie: ZAD-125
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad125TestyFirmZWdrozeniem
zmiana: 21.12.2026, zad125TestyFirmZWdrozeniem
status: zaakceptowany
slowa: testy, make check, pakiet wdrożenia, ustawienia produktu, Firmy, Standardy, FEBO, Canexpol
instancja: canexpol
-->

# Decyzja: testy produktu nie zależą od pakietu wdrożenia

Decyzja Pawła Mazka z 21.12.2026 (ZAD-125).

## Problem

`make check` uruchamia testy produktu z pakietem wdrożenia firmy. Ustawienia z pakietu zmieniały wtedy wynik
testów produktu:

- **Firmy:** testy zakładały role, dostęp i właściciela procesu z ustawień produktu, a dostawały ustawienia Canexpolu;
- **Standardy:** testy zakładały prefiks FEBO, a dostawały CNX.

Z pakietem Canexpolu testy były czerwone, choć produkt działał poprawnie.

## Decyzja

Testy produktu same ustawiają domyślne ustawienia produktu i nie zależą od pakietu wdrożenia.
Zachowanie konkretnego wdrożenia sprawdzają testy jego pakietu.

## Jak stosować

- Testy aplikacji przypinają domyślne ustawienia produktu jednym wspólnym mechanizmem (fikstura modułu), a nie
  w każdym teście osobno.
- Ustawienia konkretnej firmy w teście produktu tylko wtedy, gdy test sprawdza właśnie to ustawienie (np. prefiks
  wdrożenia w BR-STD-015), i ustawione jawnie w teście.
- Nowa aplikacja produktu dostaje to od pierwszego testu; przegląd PR sprawdza, czy `make check` jest zielony
  z pakietem wdrożenia i bez niego.

## Dotyczy

Firmy i Standardy (zmiana w ZAD-125), dalej każdej aplikacji produktu. ZAD-058 (Standardy) korzysta z tej samej zasady.
