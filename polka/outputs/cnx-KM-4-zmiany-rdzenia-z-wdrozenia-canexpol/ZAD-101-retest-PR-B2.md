<!--
opis: Retest poprawek PR-B2 (ekrany Firm, 288f137): B1–B11 potwierdzone, regresji brak, nowa uwaga niska B12, werdykt gotowe do PR.
rodzaj: wynik
zadanie: ZAD-101
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 19.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, PR-B2, retest, ekrany, historia, audyt, e2e, vitest, mutacje
instancja: canexpol
-->

# Retest PR-B2: ekrany aplikacji Firmy (commit 288f137)

Gałąź `canexpol/zad-074-firmy-ekrany`, commit 288f137, baza `main` 4156220. Test na lab w osobnej kopii i osobnym stosie
`cnx-zad074t` (kod z 288f137 przeniesiony bez zmian). Kopia `zad074` nietknięta, bez push i PR. Zrzuty: `10-zrzuty/`.

## Werdykt

**Gotowe do PR.** Wszystkie poprawiane punkty (B1, B2, B3+M7, B5, B6, B7, B8, B9, B11) potwierdzone, zrzut przy każdym.
Regresji brak. Jedna nowa uwaga **B12 (niska)**: konto zanonimizowane pokazuje się w historii jako techniczny adres
`anon-…@anonymized.invalid`, a nie „konto usunięte”. PR nie musi na nią czekać, można ją poprawić w tym samym PR
(jedna funkcja w `api.py`) albo zapisać jako zadanie na później. Decyzja PM.

B4 i B10 czekają na decyzję PM, więc nie są tu zgłaszane ponownie.

## Punkty z testu 08

| Punkt | Wynik | Zrzut |
|---|---|---|
| B1 podwójne kliknięcie „Dodaj” | ✔ dwuklik i trzy kliknięcia: po 1 żądaniu POST i 1 firmie | 01, 02 |
| B2 historia czytelna (ekran) | ✔ bez surowych kluczy i uuid (wyjątek: B12) | 03–07 |
| B3 dezaktywacja i kosz tylko z serwera | ✔ mutacje M3 i M4 zapalają test na czerwono | (vitest) |
| M7 komunikaty pustej listy | ✔ mutacje M7 i M7b zapalają test na czerwono | (vitest) |
| B5 wczytywanie listy | ✔ w trakcie „Wczytywanie…”, bez „Nic tu nie ma” i bez kafli | 08 |
| B6 szukanie przy wolnym serwerze | ✔ kafle i 50 wierszy zostają, 1 żądanie na 7 znaków | 09, 10 |
| B7 kafle z liczbami | ✔ Wszystkie 61, Klienci 58, Dostawcy 2, Przewoźnicy 1, Producenci 1, Z uwagami 59 | 11 |
| B8 brak dostępu | ✔ 3 adresy: „Nie masz dostępu do Firm. O dostęp poproś administratora Intranetu.” | 12–14 |
| B9 ostrzeżenie o niezapisanych zmianach | ✔ 5 powtórzeń bez fałszywego okna, okno przy wyjściu | 15–18 |
| B11 powód i interpunkcja | ✔ „Powód: Firma zamknęła działalność.”, bez „.,” w historii | 19–22 |

### B1
Ekran „Dodaj firmy”, jedna wypełniona pozycja, dwuklik, a w drugim przebiegu trzy szybkie kliknięcia w przycisk dodania.
Za każdym razem 1 żądanie POST i 1 nowa firma w rejestrze.

### B2 na ekranie
- Firma wyłączona: „WAPRO Mag”, „zgłosił(a): Felicja Firmowa”, daty po polsku (03).
- Role: „klient → klient, dostawca” i z powrotem; opiekun: „opiekun (Opiekun handlowy): przypisany / zdjęty …” (04).
- Dokument z wariantem: „rodzaj: RSPO … warianty: MB, SG” (05).
- Po łączeniu: „Połączenie firm … wchłonięta firma: T98 Firma Seryjna 02”, historia obu firm w jednej liście (06).
- Prośba o dezaktywację czytelna (07).

### B3 + M7: mutacje kodu ekranów
Każda zmiana wprowadzona osobno, po niej vitest Firm, potem przywrócenie z git.

| Mutacja | Co psuje | Wynik vitest |
|---|---|---|
| M0 | nic (przebieg czysty) | 57/57 ✔ |
| M3 | „Poproś o dezaktywację” zawsze | 1 test czerwony ✔ |
| M4 | „Przenieś do kosza” zawsze | 1 test czerwony ✔ |
| M7 | pusty komunikat pustego rejestru | 1 test czerwony ✔ |
| M7b | pusty komunikat pustego wyniku filtra | 1 test czerwony ✔ |
| M1 | „Słowniki” dla każdego (kontrolna) | 1 test czerwony ✔ |
| M2 | producent nie zaznacza „Tylko w Intranecie” (kontrolna) | 1 test czerwony ✔ |
| M6 | zastąpione wersje w głównej tabeli (kontrolna) | 1 test czerwony ✔ |

Czysty kod po wszystkich mutacjach: 3 przebiegi z rzędu, za każdym razem 57/57.
(Pierwsze dwie powtórki w logu nałożyły się w czasie na mutację M6 i pokazały jej czerwony test. Powtórzone osobno na
czystym kodzie: zielone.)

### B5, B6, B7
- B5: przy opóźnionej odpowiedzi serwera widać „Wczytywanie…” (1 raz), „Nic tu nie ma” 0 razy, kafli brak.
- B6: serwer opóźniony o 1,5 s. Po każdej literze kafle i 50 wierszy zostają, pusty stan się nie pojawia,
  7 znaków daje 1 żądanie.
- B7: liczby na kaflach zgodne z danymi testowymi (61 firm). Uwaga poza punktem B: kafle nie zmieniają się
  po wpisaniu frazy, pokazują stan całego rejestru. Jeśli tak ma być, w porządku.

### B8
Konto bez roli Firm pod adresami `/app/companies`, `/app/companies/nowa`, `/app/companies/slowniki`: komunikat
o braku dostępu, bez formularza i tabeli. Odpowiedzi 403 w konsoli są oczekiwane.

### B9: ostrzeżenie o niezapisanych zmianach
- 5 rund: zmiana pola, przejście po zakładkach Historia zmian / Dokumenty / Opiekunowie / Dane i kontakty, zapis.
  0 okien, wartość zostaje, po zapisie „Brak zmian” (15).
- Wyjście menu przy niezapisanej zmianie: okno „Masz niezapisane zmiany… Wróć do karty / Wyjdź bez zapisywania” (16);
  „Wróć do karty” zostawia wpisaną wartość.
- „Wstecz” w obrębie aplikacji: to samo okno (17).
- Odświeżenie strony: okno przeglądarki (beforeunload).
- „Wyjdź bez zapisywania”: przejście na listę, zapisana wcześniej wartość bez zmian (18).
- Bez zmian: wyjście bez okna.
Niestabilności z poprzedniego testu nie udało się wywołać.

### B11
Karta: „Powód: Firma zamknęła działalność.” z jedną kropką (19, 20). Historia: „…(ścieżka e2e), zgłoszono”, bez „.,” (21, 22).

## B2 po stronie serwera

Historia `GET /api/v1/app/companies/companies/<id>/history/` dla pracownika, admina i master data:

| Firma | Pracownik | Admin | Master data |
|---|---|---|---|
| Dostawca Surowców | 6 | 6 | 6 |
| Klient i Dostawca | 6 | 6 | 6 |
| Firma wyłączona | 4 | 4 | 4 |
| Przewoźnik | 1 | 1 | 1 |
| Po łączeniu | 4 | 4 | 4 |

Wszystkie odpowiedzi 200, liczby identyczne dla trzech ról, zgodnie z decyzją z 18.12. Osoby wracają jako `{id, name}`
z imieniem i nazwiskiem, role i rodzaje dokumentów jako `{key, name}`. Automat `companies.register` zostaje kluczem,
ekran zamienia go na nazwę systemu.

**Konto usunięte:** kont nie da się usunąć (rdzeń odmawia `User.delete`), więc realny przypadek to konto zanonimizowane.
Takie konto pokazuje się jako adres techniczny, patrz B12. Gałąź „konto usunięte” zadziała tylko dla uuid, którego
w ogóle nie ma w tabeli kont.

**Audyt w bazie:** przed testem 90 wpisów, po teście 100. 90 starych bez zmian (0 zmienionych, 0 zniknęło).
Zapisane wpisy dalej trzymają surowe uuid, tłumaczenie dzieje się tylko w odpowiedzi API.

## Regresje

- e2e całego Intranetu: 27 zaliczonych, ścieżka Firm 6/6 (z nowym testem wczytywania). 1 test Paletyzacji czerwony
  („Nowe wyliczenie”) i 1 pominięty: tak samo na `main`, nie dotyczy Firm.
- vitest Firm: 57/57, 3 przebiegi z rzędu.
- Diff od `main` 4156220: tylko `apps/companies/` (23 pliki) i `changelog/`. Rdzeń wspólny z FEBO bez zmian.
- Szum w WebKit („Fetch API cannot load … access control checks”) przy przejściach `page.goto`: przerwane żądania
  testu, nie błąd aplikacji.

## Nowe błędy

### B12 (niska): konto zanonimizowane widać jako adres techniczny

Kroki:
1. Przypisz firmie opiekuna (np. Urszula Usunięta), potem go zdejmij.
2. Zanonimizuj konto tej osoby (rdzeń: `anonymize()`, tak wygląda „usunięcie” konta).
3. Otwórz kartę firmy › Historia zmian (albo API historii).

Oczekiwane: „opiekun (Opiekun handlowy): przypisany konto usunięte” (zgodnie z poprawką B2).
Faktyczne: „przypisany anon-623b8b3c-…@anonymized.invalid”, tak samo w API (`name`). Zrzut 04.

Przyczyna: `_History` zwraca „konto usunięte” tylko, gdy uuid nie ma w tabeli kont, a konta się nie usuwa,
tylko anonimizuje (nazwa pusta, więc opis konta spada na adres e-mail). Propozycja: w `_History` (i w opisie autora
wpisu) zwracać „konto usunięte”, gdy konto jest zanonimizowane.

## Sprzątanie

Po teście usunięte kontenery, wolumen i obraz `cnx-zad074t` oraz pliki robocze testu na lab.
