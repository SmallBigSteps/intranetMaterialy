<!--
opis: Decyzje Pawła Mazka z 30.11.2026 do wszystkich pozycji raportu odbioru wyglądu ZAD-308: pozycja, decyzja, zapis i zadanie.
rodzaj: wynik
zadanie: ZAD-349
kamien: KM-7 UX i UY
rozmowa: ZAD-349 Omówienie raportu odbioru wyglądu
zmiana: 30.11.2026, ZAD-349 Omówienie raportu odbioru wyglądu
status: zaakceptowany
slowa: odbiór wyglądu, ZAD-308, marka, tryb ciemny, panel boczny, kierownik działu, konta e2e, Płatności dev
-->

# ZAD-349 — decyzje po raporcie odbioru wyglądu ZAD-308

Data: 30.11.2026. Decyduje: Paweł Mazek. Podstawa: `ZAD-308-odbior-wygladu-raport.md` (outputs/feb-KM-7-ux-i-uy).

## 1. Usterki U1–U9 i dymek powiadomień

| Pozycja | Decyzja |
|---|---|
| ZAD-342–ZAD-348 | Zrobione i scalone 30.11; nic nie zamykamy ani nie przenosimy |
| Ponowny odbiór | ZAD-350: U1–U9 i dymek na dev, oba tryby, 1440, 1024 i 390 px, konta e2e.odbior.* |
| Test e2e 08-widths:106 (czerwony po ZAD-345) | Sprawdzany w ZAD-350 |
| Kolejność | ZAD-353, potem ZAD-350 (ZAD-350 czeka na ZAD-353) |
| Wykonanie odbioru | Osobna rozmowa z agentem Tester po scaleniu ZAD-353 |

## 2. Sekcja 5 „Do potwierdzenia”

| Pozycja | Decyzja |
|---|---|
| 1, 3–23 | Potwierdzone bez zmian |
| 2 (`accent-hover`) | Rozstrzygnięte w ZAD-344 |
| 24 panel boczny w ciemnym | W kolorze ramy `#0a0a0a`, nie tła `#171717` → ZAD-353 |
| 25 strona logowania | Zostaje według ustawienia systemu (decyzja 16.11, pkt 4) |

Zapis: `docs/decisions/marka-tabler-i-tryb-ciemny.decisions.md` w repozytorium powłoki (wersja 1.1, main 16dcbe3,
pełna tabela 1–23) i `docs/decisions/marka-wedlug-makiety.decisions.md` w repozytorium wdrożenia FEBO
(gałąź `zad-349-potwierdzenie-marki`, commit 97a39ce, scalone do main 30.11.2026).

## 3. Uwagi poza wyglądem

| Pozycja | Decyzja |
|---|---|
| Płatności na dev: dane LOG TMS sprzed 27.10.2026 | Nowe zadanie intranetplatnosci:ZAD-049 (KM-3): przyczyna, ponowne odświeżanie, dane z bieżącego dnia; przed testami u użytkowników |
| Struktura: „kierownik niewskazany” | Kierownik działu wyliczany ze struktury → ZAD-352 (KM-7) |

Reguła ZAD-352: kierownikiem działu jest osoba z działu, której przełożony jest w innym dziale albo która nie ma
przełożonego. Gdy takich osób jest kilka, pokazujemy wszystkie („kier. A, B”). Ręczne wskazanie przez kadry zostaje
jako nadpisanie z pierwszeństwem. Kierownik działu tylko podpisuje ekran i nie zmienia uprawnień.
Na danych dev 30.11: 0 z 11 działów ma wpisanego kierownika, 72 z 73 osób ma przełożonego; reguła daje jedną osobę
w 10 działach i dwie w „Biuro i zakupy”.

## 4. Konta e2e w sejfie IntranetPlatnosci

| Pozycja | Decyzja |
|---|---|
| Wpisy e2e-zadania, e2e-struktura, e2e-platnosci | Usunięte z sejfu IntranetPlatnosci 30.11 |
| Gdzie zostają | Sejfy intranet2.0, planer i IntranetWdrozenieFebo (te same hasła, sprawdzone) |
| Konta na dev | Zostają do ZAD-350 |

## Nowe zadania

| Zadanie | Co | Kamień |
|---|---|---|
| ZAD-350 | Ponowny odbiór wyglądu po poprawkach (czeka na ZAD-353) | KM-7 |
| ZAD-352 | Kierownik działu z podległości (kod) | KM-7 |
| ZAD-353 | Ciemny panel boczny jak belka (kod) | KM-7 |
| intranetplatnosci:ZAD-049 | Odświeżenie danych LOG TMS na dev | KM-3 |
