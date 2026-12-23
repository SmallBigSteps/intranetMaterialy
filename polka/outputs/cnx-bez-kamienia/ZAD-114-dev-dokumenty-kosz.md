<!--
opis: Dokończenie odbioru Firm na dev (v1.4.0): 6 punktów sprawdzonych; do poprawki B1 (po przywróceniu firmy ekran dalej pokazuje kosz, odpowiedź 410 w pamięci przeglądarki) i B2 (brak przywracania dokumentu z ekranu), drobne B3–B4; rekordy TEST w koszu, rodzaje wyłączone.
rodzaj: wynik
zadanie: ZAD-114
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 20.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: Firmy, dev Canexpol, v1.4.0, dokumenty, termin ważności, certyfikat, kosz, przywracanie, łączenie firm, dezaktywacja, słowniki, companies.admin
instancja: canexpol
-->

# Firmy na dev Canexpolu: dokumenty, kosz, łączenie, dezaktywacja (zlecenie 17, ZAD-114)

## Werdykt

**Wszystkie 6 punktów zlecenia sprawdzone. Firmy działają na dev, ale kosz ma dwa błędy do poprawki przed pokazaniem ludziom.**

| Punkt | Wynik |
|---|---|
| 1. Komunikat „Nikt nie ma roli…” zniknął | OK |
| 2. Słowniki, zakładki Opiekunowie i Dokumenty | OK |
| 3. Dokumenty z terminem i bez, certyfikat, „wygasa”, „po terminie” | OK |
| 4. Firma tylko w Intranecie (producent), kafelek Producenci | OK |
| 5. Łączenie | OK (uwaga O1 dla PM) |
| 5. Kosz i przywracanie | **błędy B1, B2**, drobny B4 |
| 5. Prośba o dezaktywację firmy z WAPRO | OK do okna potwierdzenia, nie wysłana |
| 6. Zwykły użytkownik bez akcji admina | OK na serwerze, drobny B3 na ekranie |

Błędy:
- **B1 (średni).** Po „Przywróć firmę” ekran dalej pokazuje „Ta firma jest w koszu”. Nie pomaga ani odświeżenie, ani ponowne wejście. Przeglądarka zapamiętała odpowiedź „firma w koszu”, a serwer firmę przywrócił.
- **B2 (średni).** Dokumentu z kosza nie da się przywrócić z ekranu. Okno obiecuje „Administrator przywróci go z kosza”, ale Firmy nie mają ekranu kosza. Serwer przywracanie umie.
- **B3 (drobny).** Zwykły użytkownik widzi przy dokumentach przycisk „Do kosza”. Dopiero po kliknięciu dostaje odmowę.
- **B4 (drobny).** Przy wersjach zastąpionych też jest „Do kosza”. Po potwierdzeniu przychodzi odmowa (GMP).

Na firmach z WAPRO nic nie zapisano. Prośba o dezaktywację nie poszła do nikogo. Po teście nie ma aktywnego rekordu „TEST ZAD-041” (lista na końcu).

## Warunki testu

- **Dev zmienił się w trakcie testu.** Rozmowa ZAD-112 wdrożyła rdzeń **v1.4.0** (d23f2d1, „usługa wyszukiwania firm”) o 22:50 czasu polskiego. O 23:02 wdrożyła go jeszcze raz z pakietem z `main` (80059aa, PR #31). Migracji do wykonania nie było.
- Punkty 1–4 i łączenie sprawdziłem po pierwszym wdrożeniu, punkt 6 i kosz po drugim. W konsoli były wtedy pojedyncze „ERR_NETWORK_CHANGED” z chwili podmiany kontenerów, a nie z aplikacji.
- W tym czasie do słownika rodzajów dokumentów doszły rodzaje z pakietu wdrożenia: RSPO, RTRS, COSMOS, NATRUE, ISO 9001, GMP / ISO 22716, Halal, Kosher, Vegan, Oferta / lista surowców, Ankieta dostawcy, Umowa / NDA, Inne. Nie ruszałem ich.
- Konta:
  - administrator: Paweł Mazek (companies.admin i companies.master_data po P28);
  - zwykły użytkownik: Robert Batruk, tylko companies.user.
- Obie sesje były tymczasowe, na 2 godziny. Po teście są usunięte i sprawdzone (nie istnieją, nie da się ich wczytać).
- Przeglądarka: Chrome bez okna, komputer 1440×900 i telefon 390×844. Zrzuty są w `17-zrzuty/` (37 plików).
- **Artefakt metody, nie błąd aplikacji.** Sesja wstawiona bez logowania nie ma ciasteczka CSRF, więc pierwsze zapisy dostały 403 „CSRF cookie not set”. Dopisałem losowe ciasteczko `intranet_csrftoken`. Przy zwykłym logowaniu ustawia je aplikacja. Odrzucone próby niczego nie zapisały.
- Po tej poprawce w konsoli nie było błędów i nie było odpowiedzi ≥400 poza zamierzonymi odmowami. Żaden widok nie przewija się w poziomie.

## Punkty zlecenia

### 1. Komunikat o braku roli: OK

Karta firmy z WAPRO (ADAMS) nie pokazuje już „Nikt nie ma roli „Firmy — dane podstawowe”…”. Administrator ma przyciski „Poproś o dezaktywację” i „Połącz z inną firmą”.

### 2. Słowniki: OK

Rodzaje założyłem z ekranu Słowniki jako administrator:

| Rodzaj | Klucz | Ustawienia |
|---|---|---|
| TEST ZAD-041 Certyfikat GMP | test-zad041-cert-gmp | certyfikat; „Ma termin ważności” zaznacza się samo po zaznaczeniu „Certyfikat” |
| TEST ZAD-041 Umowa | test-zad041-umowa | bez terminu |
| TEST ZAD-041 Badanie produktu | test-zad041-badanie | z terminem, tylko rola producent |
| TEST ZAD-041 Opiekun handlowy (opiekun) | test-zad041-opiekun | dla każdej roli |

Wyniki:
- Ponowne użycie klucza daje „Rodzaj z tym kluczem już jest.” Duplikatów w bazie nie ma.
- Tabela ma kolumny Nazwa, Dla ról, Certyfikat, Termin ważności, Warianty, Stan i Działania (Zmień, Wyłącz).
- Po założeniu rodzajów na karcie pojawiły się zakładki **Opiekunowie** i **Dokumenty**.
- Zwykły użytkownik widzi słowniki z informacją „Podgląd. Słowniki zmienia administrator Firm.”, bez przycisków.
- Zrzuty: `admin-komputer-slownik-*`, `zwykly-komputer-slowniki`.

### 3. Dokumenty z terminem i bez: OK

Dokumenty na „TEST ZAD-041 Producent Alfa”, przy dacie testu 20.12.2026:

| Dokument | Ważny do | Stan na ekranie |
|---|---|---|
| Certyfikat GMP (znacznik „certyfikat”) | 03.01.2027 | „wygasa” |
| Umowa | bez terminu (pola daty nie ma) | „ważny” |
| Badanie produktu | 30.06.2027 | „ważny” |

Dokumenty na „…duplikat”:

| Dokument | Ważny do | Stan na ekranie |
|---|---|---|
| Certyfikat GMP | 30.11.2026 | „wygasł” |
| Badanie produktu | brak daty | „nie wpisano daty” |

Wyniki:
- Filtr „Tylko certyfikaty” zostawia sam certyfikat.
- Kafelek „Z uwagami” na liście pokazuje 2.
- Kolumna Uwagi pokazuje:
  - „Certyfikat GMP: wygasa za 14 dni”;
  - „po terminie”;
  - „Badanie produktu: nie wpisano daty”.
- „Pobierz” daje adres pobrania (200).
- Opiekun: „Przypisz mnie” wpisuje Pawła Mazka od 20.12.2026, w historii jest „Zmiana opiekuna”.
- Na telefonie tabela dokumentów układa się w karty i jest czytelna.
- Zrzuty: `admin-komputer-karta-dokumenty*`, `admin-komputer-lista-z-uwagami`, `admin-telefon-karta-dokumenty`.

### 4. Firma tylko w Intranecie: OK

- „Dodaj firmę”, dwa wiersze z rolą producent: „Tylko w Intranecie” zaznacza się samo i można je odznaczyć. Obie firmy dostały „dodana”.
- Karta pokazuje:
  - Stan „tylko w Intranecie”, „aktywna”;
  - Dodana „20.12.2026, Paweł Mazek”;
  - przycisk „Przenieś do kosza”;
  - brak przycisku dezaktywacji (firmy nie ma w WAPRO).
- Kafelek **Producenci: 2** (Wszystkie 4384). Po łączeniu 1, po koszu 0.
- Zrzuty: `admin-komputer-dodaj-*`, `admin-komputer-karta-producent-tylko-intranet`, `admin-komputer-lista-producenci`.

### 5a. Łączenie: OK

Połączyłem „…duplikat” z „Alfa” z powodem „TEST ZAD-041: ta sama firma testowa dodana dwa razy (zlecenie 17).”

- „Połącz firmy” jest nieaktywne bez powodu (także gdy powód to same spacje).
- Przed połączeniem jest okno ostrzeżenia („…zniknie z listy… Połączenia nie cofa się jednym przyciskiem.”).
- Ekran zapowiada: „Dokumenty 2; wersje tego samego rodzaju ułożą się według daty dodania”.
- Wynik:
  - Alfa ma Badanie i Certyfikat w wersji 2 oraz Umowę;
  - przy Badaniu i Certyfikacie jest „Pokaż poprzednie wersje (1)”;
  - historia ma wpis „Połączenie firm… wchłonięta firma: …duplikat”;
  - stary adres duplikatu otwiera Alfę z „Informacja: Firma została połączona”.
- Zrzuty: `admin-komputer-laczenie-*`, `admin-komputer-karta-*-po-polaczeniu`.

**O1 (do decyzji PM, nie błąd).** Bieżącym certyfikatem po łączeniu został ten z duplikatu, bo był dodany później. Był już po terminie (30.11.2026, „wygasł”). Ważny certyfikat Alfy (do 03.01.2027) stał się wersją zastąpioną. To zgodne ze specyfikacją („według daty dodania”), ale przy prawdziwych firmach łączenie może „zepsuć” stan certyfikatu na liście. Warto rozważyć kolejność według daty ważności albo ostrzeżenie w zapowiedzi łączenia.

### 5b. Kosz i przywracanie

| Krok | Wynik |
|---|---|
| Admin: dokument Umowa → „Do kosza” → potwierdzenie | OK, znika z listy |
| Admin: przywrócenie dokumentu | **B2**, brak miejsca na ekranie; przez serwer 200 „Dokument wrócił z kosza.”, Umowa wróciła jako wersja 1 |
| Admin: „Do kosza” na wersji zastąpionej | odmowa „Wersji zastąpionej nie usuwa się: zostaje w karcie na stałe (GMP).” (reguła OK, **B4**) |
| Admin: firma → „Przenieś do kosza” | OK: okno „…zniknie z listy. Kontakty, dokumenty i historia zostaną przy firmie…”; po potwierdzeniu znika z listy (Producenci 0) |
| Admin: karta firmy w koszu | OK: „Ta firma jest w koszu. Przeniesiona do kosza 20.12.2026 przez Paweł Mazek…”, przycisk „Przywróć firmę” |
| Zwykły: karta firmy w koszu | OK: „Firma została usunięta. Nie ma jej na liście ani w wyszukiwaniu.”, „Wróć do listy firm” |
| Admin: „Przywróć firmę” | serwer OK (200 w 0,4 s, firma wraca na listę z dokumentami); ekran **B1** |

**B1. Po przywróceniu firmy ekran dalej pokazuje „Ta firma jest w koszu”.**
- Kroki:
  1. Jako administrator przenieś firmę do kosza.
  2. Otwórz jej kartę (pojawia się „Ta firma jest w koszu”).
  3. Kliknij „Przywróć firmę”.
  4. Odśwież stronę albo wejdź na kartę z listy.
- Oczekiwane: karta firmy z zakładkami.
- Faktyczne: dalej „Ta firma jest w koszu” z przyciskiem „Przywróć firmę”, a na liście firma już jest. Zrzut `admin-komputer-firma-po-przywroceniu`.
- Przyczyna:
  - Odpowiedź karty dla firmy w koszu to 410 bez nagłówka `Cache-Control`.
  - Chrome traktuje 410 jako odpowiedź, którą może trzymać bez końca, i dalej podaje ją z pamięci.
  - Dowód z tej samej przeglądarki po przywróceniu: zwykłe zapytanie dostaje 410, zapytanie z `cache: no-store` dostaje 200, a następne zwykłe znów 410.
  - Świeża przeglądarka dostaje 200.
- Kogo dotyczy: każdego, kto otworzył kartę firmy, gdy była w koszu, także administratora, który ją przywraca. Pomaga dopiero wyczyszczenie pamięci przeglądarki.
- Propozycja: `Cache-Control: no-store` na odpowiedziach API (co najmniej 410), albo zapytania ekranów bez pamięci podręcznej. Do sprawdzenia, czy rdzeń nie ma tego samego przy innych odpowiedziach 410.

**B2. Dokumentu z kosza nie da się przywrócić z ekranu.**
- Kroki:
  1. Jako administrator kliknij „Do kosza” przy dokumencie i potwierdź.
  2. Szukaj miejsca przywrócenia.
- Oczekiwane (BR-FIR-021: „kiedy administrator go przywraca, wtedy wraca z wersjami i stanem”): lista dokumentów w koszu z „Przywróć”.
- Faktyczne:
  - Firmy mają trasy lista, nowa, karta, łączenie i słowniki, bez kosza.
  - Zakładka Dokumenty nie pokazuje dokumentów w koszu.
  - Ogólnego ekranu kosza w powłoce nie ma (/kosz daje „Nie ma takiej strony”).
  - Przywrócenie działa tylko przez serwer (`documents/<id>/restore/`).
- Zrzut: `admin-komputer-dokument-w-koszu`.

**B4. „Do kosza” przy wersji zastąpionej.**
- Przycisk jest przy każdej wersji w „Pokaż poprzednie wersje”.
- Po potwierdzeniu przychodzi odmowa GMP, a okno dalej mówi „…zniknie z listy” i ma aktywny przycisk.
- Lepiej nie pokazywać tego przycisku przy wersjach zastąpionych.
- Zrzut: `admin-komputer-kosz-wersji-zastapionej`.

### 5c. Prośba o dezaktywację firmy z WAPRO: OK (do okna)

- Na karcie ADAMS (z WAPRO), dla administratora i dla zwykłego użytkownika, otwiera się okno „Prośba o dezaktywację”: „Firmę dezaktywuje się w WAPRO Mag. Prośba trafi do osób, które tam to robią, a na liście firma dostanie znacznik „zgłoszona do dezaktywacji”.”
- Pole Powód jest wymagane. „Wyślij prośbę” jest nieaktywne, dopóki pole jest puste.
- Zamknąłem okno przyciskiem „Zostaw”. Nie poszło żadne zapytanie zapisu.
- Kto dostałby prośbę (z kodu): wszyscy z rolą companies.master_data, czyli **Kamil Lesinski, Paweł Mazek, Mikołaj Piętka**.
  - Powiadomienie jest pilne: od razu dzwonek i mail według ustawień kanałów każdej osoby.
  - Firma dostaje znacznik „zgłoszona do dezaktywacji” i wpis w historii.
- Prośbę może wysłać każdy z companies.user, także zwykły użytkownik. Tak mówi reguła, to nie błąd.
- Firma tylko w Intranecie nie ma tego przycisku (serwer: „Firmy nie ma jeszcze w WAPRO Mag.”).
- Zrzuty: `admin-komputer-dezaktywacja-okno`, `zwykly-komputer-dezaktywacja-okno`.

### 6. Zwykły użytkownik: OK na serwerze, B3 na ekranie

Robert Batruk, tylko companies.user:

| Miejsce | Wynik |
|---|---|
| Nagłówek karty | brak „Przenieś do kosza” i „Połącz z inną firmą” |
| Zakładka Dane | może edytować dane i kontakty, zgodnie z regułą BR-FIR-037 dla firmy niezweryfikowanej |
| Adres `/laczenie` | „Łączyć firmy może administrator Firm. Jeśli ta firma jest dwa razy na liście, napisz do administratora Firm…”, bez formularza |
| Słowniki | sam podgląd |
| Opiekunowie | „Przypisz mnie / Wybierz osobę / Zdejmij”, zgodnie z regułą: opiekunów zmienia pracownik |
| Serwer, bezpośrednie zapytania | 403 „To może zrobić tylko administrator Firm.” na: usunięcie firmy, nowy rodzaj dokumentu, usunięcie dokumentu, łączenie |
| Karta z serwera | `canDelete=false`, `canMerge=false` |

**B3. Zwykły użytkownik widzi „Do kosza” przy dokumentach.**
- Kroki:
  1. Jako użytkownik bez ról Firm otwórz kartę firmy, zakładkę Dokumenty.
  2. Kliknij „Do kosza” i potwierdź.
- Oczekiwane: brak przycisku, tak jak w nagłówku karty.
- Faktyczne: przycisk jest; po potwierdzeniu okno pokazuje „Błąd: Nie udało się. To może zrobić tylko administrator Firm.” Dane są bezpieczne.
- Ekran rysuje ten przycisk bez sprawdzania uprawnień.
- Zrzuty: `zwykly-komputer-karta-dokumenty`, `zwykly-komputer-dokument-kosz-okno`, `zwykly-komputer-dokument-kosz-odmowa`.

## Uwagi poboczne

- **O2.** Wyszukiwanie z v1.4.0 dla frazy „TEST ZAD-041”, gdy takich firm już nie ma na liście, zwraca 8 niezwiązanych firm (np. DPD POLSKA, PACK PLUS). Wygląda na wyszukiwanie przybliżone. Do oceny przez rozmowę ZAD-112, nie dotyczy Firm.
- Rozjazdu ról między ekranem a serwerem poza B3 i B4 nie znalazłem.

## Rekordy testowe i stan po teście

| Rekord | Stan końcowy |
|---|---|
| Firma „TEST ZAD-041 Producent Alfa” (3cc3b9ea-…) | **w koszu** od 20.12.2026 23:17, nie ma jej na liście |
| Firma „TEST ZAD-041 Producent Alfa duplikat” (312470d7-…) | **wchłonięta** przez Alfę (łączenie), nie ma jej na liście; jej adres prowadzi do Alfy, czyli do kosza |
| 5 dokumentów (Cert GMP v1 i v2, Badanie v1 i v2, Umowa v1) | przy firmie w koszu; osobno ich nie usuwałem: wersji zastąpionych nie wolno (GMP), a przywrócenie firmy ma oddać komplet |
| 1 przypisanie opiekuna (Paweł Mazek) | przy firmie w koszu |
| 3 rodzaje dokumentów TEST ZAD-041 | **wyłączone** (słownika nie da się usuwać, tylko wyłączać) |
| 1 rodzaj opiekuna TEST ZAD-041 | **wyłączony** |
| 2 sesje tymczasowe | usunięte |
| Skrypty i pliki robocze na dev | usunięte |

Na firmach z WAPRO niczego nie zmieniłem, nie łączyłem ich i nie wysłałem prośby o dezaktywację. Nic nie usunąłem na stałe. Kodu, gałęzi, `.env`, kontenerów, ról ani ustawień dev nie ruszałem.

## Do zrobienia

1. **B1:** nagłówek bez pamięci podręcznej dla odpowiedzi 410 (albo zapytania ekranu z `no-store`). Po poprawce test: kosz → karta → „Przywróć firmę” → karta.
2. **B2:** miejsce przywracania dokumentów z kosza dla administratora Firm (lista w zakładce Dokumenty albo ekran kosza Firm).
3. **B3, B4:** schować „Do kosza” przed użytkownikiem bez companies.admin i przy wersjach zastąpionych.
4. **O1:** decyzja PM o kolejności wersji certyfikatów przy łączeniu.
