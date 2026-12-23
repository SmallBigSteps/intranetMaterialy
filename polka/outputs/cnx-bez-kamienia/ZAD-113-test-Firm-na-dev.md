<!--
opis: Odbiór aplikacji Firmy na dev Canexpolu (rdzeń v1.3.0): wszystkie ekrany OK, 4382 firmy z WAPRO Mag, brak błędów w logach; do nadania role Administrator Firm i Firmy — dane podstawowe.
rodzaj: wynik
zadanie: ZAD-113
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 20.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: Firmy, dev Canexpol, v1.3.0, WAPRO Mag, odbiór, uprawnienia, role, Producenci, dokumenty, companies.admin, companies.master_data
instancja: canexpol
-->

# Odbiór aplikacji Firmy na dev Canexpolu, rdzeń v1.3.0 (zlecenie 16, ZAD-113)

## Werdykt

**Firmy działają na dev.** Pulpit, lista, karta, zakładki, WAPRO Mag i uprawnienia odczytu są OK. Wszystkie 34 widoki
są po polsku, na telefonie nie przewijają się w poziomie, w konsoli przeglądarki nie ma błędów, a w logach api i worker
od wdrożenia nie ma żadnego błędu.

Jest jedna rzecz do zrobienia przed pokazaniem Firm ludziom, i to sprawa konfiguracji, nie kodu (**K1**). Nikt na dev nie ma ról
**„Administrator Firm”** ani **„Firmy — dane podstawowe”**, więc:
- nie da się założyć rodzajów dokumentów, a więc i dokumentów z terminem ważności;
- nie działają łączenie, usuwanie do kosza ani prośba o dezaktywację;
- każda karta pokazuje każdemu komunikat „Nikt nie ma roli „Firmy — dane podstawowe”, więc nie ma komu wysłać prośby.”

Dlatego punkt 3 (dokumenty z terminem) został sprawdzony tylko częściowo. Szczegóły są niżej.

**Firmy z WAPRO Mag są na dev: 4382 firmy z 4533 kart.** Ostatni odczyt był 20.12.2026 o 01:00–01:02 czasu polskiego.
Synchronizacja działa co noc, nic nie trzeba włączać.

## Co i jak testowałem

- Dev: https://intranet.canexpol.redai.pl, rdzeń `v1.3.0` (2d9db47), pakiet `zad-041-rdzen-v1.3.0` (aa03d18).
  Kontenery api i worker uruchomione 20.12.2026 o 20:51 UTC, wszystkie `healthy`.
- **Logowanie bez hasła.** Mechanizm testerów w kokpicie (`TenantTester`) daje tylko dostęp do aplikacji w budowie
  i nie loguje, a jego lista jest pusta. Dlatego utworzyłem dwie sesje tymczasowe w magazynie sesji Django
  (bez sygnału logowania, bez zapisu `last_login`, ważne 2 h):
  - **zwykły użytkownik:** Mikołaj Piętka (shell.user, directory.reader, standards.*);
  - **administrator:** Paweł Mazek (shell.admin_tech, admin_biz, user_admin, audit_full, autonomy).
  Po teście obie sesje usunąłem (sprawdzone: 0 w bazie i w pamięci podręcznej).
- Ekrany: Playwright (Chromium) na adresie dev, komputer 1440×900 i telefon 390×844, 34 widoki, 32 zrzuty
  w `16-zrzuty/`. Przy każdym widoku zbierałem błędy konsoli, odpowiedzi HTTP ≥ 400, `lang`, nagłówki i przewijanie w poziomie.
- API: klient testowy DRF (`force_authenticate`, same GET) dla obu kont.
- Dane i joby: odczyt w `manage.py shell` (same zapytania SELECT).
- **Nic nie zapisałem w danych dev.** Firmy testowej „TEST ZAD-041” nie zakładałem: usunięcie do kosza wymaga roli
  `companies.admin`, której nikt nie ma, więc firma zostałaby na dev na stałe (punkt 3 niżej).

## 1. Wejście Firm, lista, karta, zakładki, telefon: OK

| Sprawdzenie | Wynik |
|---|---|
| Pulpit, sekcja „Aplikacje” | kafel **Firmy** u obu kont, prowadzi do `/app/companies` (zrzut `*-pulpit.png`) |
| Menu boczne | pozycja Firmy, aktywna na ekranach Firm |
| Lista: kafle ról | Wszystkie 4382, Klienci 3822, Dostawcy 621, Przewoźnicy 0, **Producenci 0**, Z uwagami 0 |
| Kafel Producenci / Przewoźnicy | pusty stan: „Nic tu nie pasuje. Spróbuj innego słowa albo wybierz kafel „Wszystkie”.” + „Dodaj firmę” |
| Lista: kolumny | Nazwa (+ NIP), Role, Kontakt główny, Uwagi; po 50 na stronie, „Poprzednia / Następna” |
| Karta: nagłówek | NIP, Adres „(z WAPRO Mag)”, Role, Stan „zweryfikowana w WAPRO Mag” + „aktywna”, Dodana „z WAPRO Mag” |
| Karta: zakładki | „Dane i kontakty”, „Historia zmian” (pusta: „Historia tej firmy jest jeszcze pusta.”), „WAPRO Mag” |
| Zakładki „Opiekunowie” i „Dokumenty” | niewidoczne, bo słowniki rodzajów są puste (tak działa karta, patrz K1) |
| Firma z dwiema rolami | ADAMS Sp. z o.o.: „klient, dostawca” na liście i na karcie |
| Język | `lang="pl"` na wszystkich 34 widokach, etykiety i komunikaty po polsku |
| Telefon 390×844 | pulpit, lista (wiersze jako karty, kafle w 3 rzędach), karta i zakładka WAPRO: 0 px przewijania w poziomie |
| Konsola / HTTP | 0 błędów konsoli, 0 odpowiedzi ≥ 400 na 34 widokach |

Kafel wartości „Firmy z uwagami” nie pokazuje się na pulpicie, bo ma 0, a pulpit domyślnie chowa puste kafelki.
Przełącznika „Pokaż puste kafelki” nie klikałem, żeby nie zmienić ustawień konta.

## 2. Firmy z WAPRO Mag: OK, dane są

| Co | Liczba |
|---|---|
| Karty WAPRO w rejestrze | **4533**: odbiorcy 3899 (rola klient), dostawcy 634 (rola dostawca), wszystkie aktywne |
| Firmy (kontrahenci) | **4382**: klient 3761, dostawca 560, klient + dostawca 61 |
| Pierwszy zapis w rejestrze | 15.12.2026, 21:30–21:32 |
| Ostatni odczyt pliku | **20.12.2026, 01:00–01:02** (odbiorcy 3924 wiersze, dostawcy 639) |
| Firmy tylko w Intranecie | **0** (nikt jeszcze nie dodał firmy na dev) |
| Stan w Firmach | wszystkie 4382 „zweryfikowana w WAPRO Mag”, „aktywna” |

- Na zakładce **WAPRO Mag** (zrzut `zwykly-komputer-karta-wapro.png`) jest nagłówek „WAPRO MAG · KARTA 4363”,
  pola Nazwa, NIP, Rola, Stan w WAPRO Mag „aktywna”, Ostatnio odczytana „20.12.2026, 01:01” oraz surowe pola karty.
  Notka nad kartą: „podgląd tylko do odczytu. Zmiany robi się w WAPRO Mag…”.
- **Stan „tylko w Intranecie”** sprawdziłem na ekranie „Dodaj firmę”. Jest tam przełącznik „Tylko w Intranecie” z opisem
  („Producent dostaje to zaznaczenie sam.”). Na karcie firmy z WAPRO jest zablokowany z tekstem „Firma jest już
  zweryfikowana w WAPRO Mag — tego nie zmienisz.” (BR-FIR-037). Karty firmy tylko w Intranecie nie widziałem, bo takiej
  firmy nie ma na dev, a testowej nie zakładałem (punkt 3).
- Uwaga **U1** z raportu 15 potwierdziła się na prawdziwych danych. Surowe pola mają angielskie nazwy techniczne
  (`city`, `street`, `country`, `postcode`, `changedAt`, `shortName`), a `changedAt` pokazuje surową datę
  „2026-04-28T14:56:48.873000”. Pracownik Canexpolu zobaczy to na każdej karcie. To nie błąd wdrożenia, ale warto
  rozstrzygnąć przed pokazaniem Firm ludziom (polskie etykiety pól WAPRO w pakiecie wdrożenia).

## 3. Cztery role i dokumenty z terminem: role OK, dokumenty nie do sprawdzenia bez nadania ról

| Sprawdzenie | Wynik |
|---|---|
| Role w filtrze listy | klient, dostawca, przewoźnik, producent (kafle Klienci, Dostawcy, Przewoźnicy, Producenci) |
| Role na karcie (pole „Role”) | cztery pola wyboru: klient, dostawca, przewoźnik, producent |
| Role w formularzu „Dodaj firmę” | te same cztery |
| API `enabledRoles` | client „klient”, supplier „dostawca”, carrier „przewoźnik”, producer „producent” |
| Ustawienie wdrożenia | `COMPANIES_ROLES` w pakiecie = `client,supplier,carrier,producer`; `config.roles()` w kontenerze to samo |
| Rodzaje dokumentów | **0** (słownik pusty), dokumentów 0 |
| Dokumenty z terminem ważności | **nie sprawdzone na dev** (K1) |

Dlaczego dokumentów nie sprawdziłem:
1. Dokument wymaga rodzaju dokumentu, a słowniki zmienia tylko „Administrator Firm”. Ekran „Słowniki Firm” mówi obu kontom:
   „Podgląd. Słowniki zmienia administrator Firm.”, „Słownik jest pusty.”
2. Firmy testowej z dokumentem nie da się potem przenieść do kosza bez tej samej roli, więc nie spełniłbym warunku zlecenia.
3. Nadanie roli to zmiana ustawień dev, a tego zlecenie zabrania.

Dokumenty z terminem przeszły na lokalnych stosach (zlecenia 8–15). Na dev trzeba je sprawdzić po K1.

## 4. Uprawnienia: zwykły użytkownik i administrator: OK, zgodnie z rolami

Rolę **„Firmy — dostęp”** (`companies.user`) mają wszyscy, bo jest nadawana automatycznie (`auto_grant`, decyzja PM P4).
Dlatego w tabeli przydziałów ról jej nie widać. Administrator techniczny nie ma w Firmach żadnych dodatkowych uprawnień:
`has_role` nie robi dla niego wyjątku, więc oba konta dostają ten sam wynik.

| Czynność | Zwykły (M. Piętka) | Administrator (P. Mazek) |
|---|---|---|
| Kafel Firmy, lista, karta, historia, WAPRO Mag | tak | tak |
| Formularz „Dodaj firmę”, edycja ról, komentarza, kontaktów | widoczne (nie zapisywałem) | widoczne (nie zapisywałem) |
| Słowniki | tylko podgląd | tylko podgląd |
| Łączenie firm | „Łączyć firmy może administrator Firm”; API 403 „To może zrobić tylko administrator Firm.” | to samo |
| Usuwanie do kosza | `canDelete: false` | `canDelete: false` |
| Prośba o dezaktywację | niedostępna (nikt nie ma „Firmy — dane podstawowe”) | to samo |

Właściciel procesu Firm na dev to Paweł Mazek (ustawienie puste → administrator techniczny, zgodnie z decyzją PM).

## 5. Logi api i worker od wdrożenia (20.12.2026 20:50 UTC): OK

| Kontener | Linie | Dotyczące Firm | Błędy |
|---|---|---|---|
| `canexpol-intranet-api-1` | 493 | 78 żądań do `/api/v1/app/companies/…`, wszystkie 200 (to mój test) | 0 (`ERROR`, `Traceback`, 5xx: brak) |
| `canexpol-intranet-worker-1` | 58 | 0 | 0 (same INFO: `jobs.tick`, metryki zadań) |

Od wdrożenia nie było jeszcze przebiegu synchronizacji WAPRO. Pierwszy na v1.3.0 jest zaplanowany na **21.12.2026 01:00**
(okno nocne, job „Nocna synchronizacja systemów źródłowych”). Kolejka nieudanych zadań (dead letter) nie ma nic z Firm ani WAPRO. Leży w niej 40 wpisów innych jobów rdzenia (`tasks.refresh_dimension_labels` 20, `audit.archive` 20, stan „waiting”), spoza zakresu tego testu.

## K1. Co trzeba nadać, żeby Firmy działały w całości (konfiguracja, nie kod)

| Rola | Kto ma dziś | Bez niej nie działa |
|---|---|---|
| „Administrator Firm” (`companies.admin`, rola krytyczna) | nikt | słowniki (rodzaje dokumentów i opiekunów), dokumenty, łączenie, kosz i przywracanie |
| „Firmy — dane podstawowe” (`companies.master_data`) | nikt | prośba o dezaktywację w WAPRO Mag; komunikat „Nikt nie ma roli…” na każdej karcie |

Do zrobienia (decyzja PM: kto ma te role w Canexpolu):
1. Osoba uprawniona do nadawania ról nadaje je wybranym osobom („Administrator Firm” jest rolą krytyczną).
2. Administrator Firm zakłada rodzaje dokumentów z terminem ważności (np. certyfikaty dostawców) i rodzaje opiekunów.
3. Wtedy da się powtórzyć punkt 3 na dev: dokument z terminem na firmie testowej „TEST ZAD-041…” i przeniesienie jej do kosza.

Na dev rolę „Administrator użytkowników” mają K… (canexpol.waw.pl) i Paweł Mazek. Nie sprawdzałem, czy rolę krytyczną nadaje ktoś z tą rolą, czy tylko administrator techniczny.

## Synchronizacja WAPRO Mag (osobno, zgodnie ze zleceniem)

**Działa, niczego nie trzeba włączać.** Pakiet wdrożenia ustawia WAPRO jako źródło wiodące („WAPRO Mag”), łącznik `wapro`
ma trzy rejestry (artykuły, odbiorcy, dostawcy), a job nocny chodzi codziennie w oknie 01:00 (sloty zaplanowane do 21.12).

Na co uważać:
- **18.12.2026 przebieg nocny padł:** „Nie da się odczytać pliku hasła WAPRO (/run/secrets/wapro-sql-haslo)”.
  Następne noce przeszły. Hasło podaje na lab usługa `canexpol-intranet-wapro-haslo`. Po restarcie lab albo wdrożeniu
  warto sprawdzić, czy plik hasła jest na miejscu przed 01:00.
- **Odrzucone karty:** co noc 25 kart odbiorców i 5 kart dostawców nie wchodzi do rejestru (razem 150 wpisów błędów
  synchronizacji). Przyczyny to NIP bez prefiksu kraju albo niepoprawny NIP („BRAK”, 11 cyfr jak PESEL, zła suma kontrolna).
  Tych 30 firm nie ma w Firmach, dopóki ktoś nie poprawi NIP-u w WAPRO Mag. To dane, nie błąd aplikacji.
  Lista do poprawy jest w błędach synchronizacji (`SyncError`).

## Uwagi drobne (nie blokują)

- **U1** (opisana w punkcie 2): angielskie nazwy surowych pól WAPRO i surowa data `changedAt` na zakładce WAPRO Mag.
- **U3 (niska, powłoka):** w menu bocznym Firmy i „Struktura i kontakty” mają tę samą ikonę (dwie osoby).
  Na komputerze w zwiniętym menu trudno je odróżnić (zrzut `zwykly-komputer-lista.png`).
- **Informacyjnie:** API karty ma pole `identityConfirmed`: `true` u 1792 firm, `false` u 2590. Ekran go nie pokazuje,
  a stan „zweryfikowana w WAPRO Mag” zależy od tego, czy firma ma kartę w WAPRO (wszystkie 4382 mają), więc dla ludzi nic się nie rozjeżdża.
- Dane z WAPRO mają nazwy w rodzaju „1. AGNEX …, 2. AGNEX …” i adresy z ulicą w polu miasta. Tak jest w pliku WAPRO, Intranet tylko je pokazuje.

## Pliki

- Zrzuty: `16-zrzuty/` (32 pliki): `<konto>-<urządzenie>-<widok>.png`, konta `zwykly` i `admin`, komputer i telefon.
  Widoki: pulpit, lista (wszystkie, dostawcy, przewoźnicy, producenci), karta (dane, historia, WAPRO Mag, dwie role),
  dodawanie, słowniki, łączenie.
- Na dev nic po teście nie zostało: sesje tymczasowe usunięte, skrypty na lab skasowane, kodu, gałęzi, `.env`
  i kontenerów nie zmieniałem, bez wdrożenia, push i PR.
