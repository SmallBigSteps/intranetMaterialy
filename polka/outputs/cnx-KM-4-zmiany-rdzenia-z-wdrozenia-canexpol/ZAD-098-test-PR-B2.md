<!--
opis: Niezależny test PR-B2 (ekrany aplikacji Firmy): cztery role, obserwacje 1–4, próby na czerwono, werdykt do poprawki drobnej.
rodzaj: wynik
zadanie: ZAD-098
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 18.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, companies, PR-B2, ekrany, test, vitest, playwright, axe, historia zmian, łączenie, kosz, słowniki
instancja: canexpol
-->

# Test PR-B2: ekrany aplikacji Firmy (zlecenie Z-209, ZAD-098)

## Werdykt

**Do poprawki drobnej, bez blokerów.** Ekrany działają w każdej roli zgodnie z decyzjami PM (kosz i łączenie
tylko u administratora i tylko u firmy niezweryfikowanej, prośba o dezaktywację tylko przy `deactivationAvailable`,
producent zaznacza „Tylko w Intranecie”, certyfikat włącza termin, słowniki bez usuwania, stary adres po łączeniu
prowadzi do firmy, która została). Przed założeniem PR proponuję poprawić trzy rzeczy:

1. **B1** podwójne kliknięcie „Dodaj firmy” zakłada firmę dwa razy;
2. **B2** historia zmian pokazuje surowe klucze, identyfikatory i daty ISO (obserwacja 4);
3. **B3** testy nie łapią dwóch reguł uprawnień na karcie (przycisk „Przenieś do kosza” i „Poproś o dezaktywację” zawsze widoczne przechodzą na zielono).

Pozostałe uwagi (B4–B11) są niskie albo czekają na decyzję PM; mogą wejść do tego PR albo do poprawki po nim.

**Rdzeń wspólny z FEBO bez zmian zachowania:** diff od `main` (4156220) obejmuje wyłącznie `apps/companies/`
i `changelog/` (19 plików), bez `api/core`, `web/` rdzenia, CI i pakietów wdrożeń. Wdrożenie bez `companies`
w `apps.json` nie dostaje żadnego nowego kodu.

## Jak testowałem

- Własna kopia drzewa 94e5496 na lab (bez zmian w kopii `zad074`, bez `git fetch`, bez push), stos `cnx-zad074t`
  bez portu, pakiet Canexpolu z dopisanym `companies` i `COMPANIES_ROLES=client,supplier,carrier,producer`.
- `make e2e`: 26 zaliczonych, 1 nieudany (paletyzacja), 1 pominięty; ścieżka Firm 5/5.
- Vitest Firm: 36/36. Próby na czerwono: 7 mutacji w `apps/companies/web`, po każdej przywrócony kod.
- Własny spec eksploracyjny Playwright (iPad/WebKit) na danych z dodatkowego seeda: konta pracownik (user),
  administrator Firm (admin), dane podstawowe (master data), konto bez roli; firmy: dostawca z wersjami dokumentów,
  klient i dostawca, producent, przewoźnik, firma do kosza, 20 firm bez NIP-u do łączenia, 62 firmy na liście.
  Każdy krok zapisywał tekst ekranu, zrzut i wynik axe.
- Widoki 768 px (tablet) i 390 px (telefon): lista, karta, dodawanie, dokumenty, historia.

## Błędy i uwagi

| Nr | Waga | Ekran / reguła | Kroki | Oczekiwane | Faktyczne | Zrzut |
|---|---|---|---|---|---|---|
| B1 | średnia | Dodawanie firm | Pracownik: Dodaj firmę, nazwa „T98 Podwojny Klik”, rola klient, dwukrotne szybkie kliknięcie „Dodaj firmę” | jedna firma | **dwie firmy** (id 67 i 68, zapis 30 ms po sobie); przycisk blokuje się dopiero po odświeżeniu stanu `busy`, serwer nie odrzuca powtórki | — (stan bazy) |
| B2 | średnia | Historia zmian (obserwacja 4) | Karta „E2E Transport Wyłączony” › Historia zmian; karta „T98 Klient i Dostawca” po zdjęciu i nadaniu roli | etykiety po polsku, imię osoby, data `DD.MM.RRRR GG:MM`, role po polsku | „deactivationRequest: powód: …, requestedAt: 2026-12-18T21:49:43.871092+00:00, requestedBy: a5d9eb7b-…”; „role: client → client, supplier”; przy dokumencie „file: ankieta.pdf, rodzaj: t98-ankieta, variants: —”; autor „companies.register” | 03, 04 |
| B3 | średnia | Testy karty (BR-FIR-037, kosz tylko u niezweryfikowanej) | Mutacja M3: „Poproś o dezaktywację” zawsze; M4: „Przenieś do kosza” zawsze; vitest | co najmniej jeden test na czerwono | 36/36 zielone przy obu mutacjach | — |
| B4 | niska, do decyzji | Dokumenty po odebraniu roli (3.6, BR-FIR-023) | „T98 Klient i Dostawca”: odznacz dostawca, Zapisz, Dokumenty | „Ankieta dostawcy” (rodzaj tylko dla dostawcy) ukryta do czasu przywrócenia roli, jak mówi podpowiedź pod rolami: „Dokumenty i opiekunowie zostają zapisani i wracają razem z rolą” | lista dalej pokazuje „Ankieta dostawcy”; w oknie „Dodaj dokument” jest już tylko certyfikat. Lista nie filtruje dokumentów po rolach ani w serwerze, ani we froncie | 07 (opiekunowie), notatka testu |
| B5 | niska | Lista (obserwacja 1) | Wejście na Firmy przy wolniejszej odpowiedzi | samo „Wczytywanie…” | naraz „Wczytywanie…” i „Nic tu nie ma.”, kafle „Wszystkie 0 / Z uwagami 0” | 01 |
| B6 | niska | Lista, szukanie (obserwacja 2) | Wpisz w Szukaj 7 znaków | kafle i wiersze zostają do nowej odpowiedzi, jedno zapytanie po przerwie w pisaniu | przy każdym znaku kafle spadają do „Wszystkie 0 / Z uwagami 0” i miga „Nic tu nie ma.”; 8 zapytań na 7 znaków | 02 |
| B7 | niska | Lista, kafle (spec 3.6) | Lista po wczytaniu | „Klienci, Dostawcy, Przewoźnicy, Producenci” | „klient 58, dostawca 3, przewoźnik 1, producent 1” | 12 |
| B8 | niska | Konto bez roli | Wejdź na `/app/companies/slowniki` i `/app/companies/nowa` | „Nie masz dostępu do Firm”, jak na liście, karcie i łączeniu | słowniki: „Podgląd… Słownik jest pusty.”; dodawanie: pełny formularz (pole Role bez opcji). Wysłanie kończy się „Nie udało się dodać. Nie masz dostępu do Firm.” (serwer chroni) | 08, 09, 10 |
| B9 | niska | Karta, kopia robocza | Zmień Komentarz, nie zapisuj, kliknij „Firmy” w menu, wróć na kartę | ostrzeżenie o niezapisanych zmianach albo zachowana kopia | wyjście bez pytania, zmiana przepada (licznik „1 zmiana do zapisania” był widoczny) | 06 |
| B10 | niska, do decyzji | Firma w koszu, pracownik | Admin przenosi firmę do kosza, pracownik otwiera jej adres | komunikat, że firma została usunięta (bez szczegółów kosza) | „Nie ma takiej firmy. Adres jest błędny albo firma nigdy nie istniała” (serwer daje 404 tym, którzy nie widzą kosza; zgodne z decyzją „kosz w historii widzi admin”, ale zdanie „nigdy nie istniała” wprowadza w błąd) | 11 |
| B11 | drobna | Prośba o dezaktywację | Powód zakończony kropką | „Powód: … zamknęła działalność.” | „Powód: ….. działalność..” (szablon dokłada drugą kropkę) | 16 |

W konsoli przeglądarki przy koszu i koncie bez roli są wpisy „Failed to load resource: 410/403”. To oczekiwane
statusy API, ekran obsługuje je poprawnie; nie zgłaszam jako błędu.

## Obserwacje koordynatora

| Nr | Obserwacja | Rozstrzygnięcie |
|---|---|---|
| 1 | Naraz „Wczytywanie…” i „Nic tu nie ma.” | **Potwierdzona** (B5). Lista renderuje tabelę z pustym komunikatem w czasie ładowania. |
| 2 | Tylko kafle Wszystkie i „Z uwagami” | **Zrzut z chwili ładowania.** Po wczytaniu są kafle wszystkich ról z liczbami (Wszystkie 62, klient 58, dostawca 3, przewoźnik 1, producent 1, Z uwagami 60). Prawdziwy problem to miganie przy każdym znaku i filtrze (B6) oraz etykiety (B7). |
| 3 | Brak „Firmy” w menu na zrzucie 01 | **Nie jest błędem PR-B2.** Po załadowaniu menu „Firmy” jest u pracownika, administratora i master data, także po 1,2 s opóźnienia; zrzut 01 zrobiono przed wczytaniem menu. Konto bez roli nie ma „Firm” w menu (poprawnie). |
| 4 | Surowy wpis deactivationRequest / requestedBy uuid | **Potwierdzona, szersza niż na zrzucie** (B2). Kształt danych daje serwer (słownik z `requested_by` uuid i `requested_at` ISO, autor `companies.register`), ale formatowanie robi front (`labels.ts`): nie zna `requested_by` i `requested_at`, nie tłumaczy ról ani pól dokumentu. Poprawka w PR-B2: etykiety, imię osoby zamiast uuid (serwer może dołożyć nazwę), data po polsku, autor techniczny jako „system matka”. |

## Ekran × rola

| Ekran | Pracownik | Administrator Firm | Master data | Bez roli |
|---|---|---|---|---|
| Lista | kafle, filtr „Z uwagami” w adresie, 50 wierszy, „Strona 1 z 2”, znaczniki stanu | jak pracownik | jak pracownik | „Nie masz dostępu do Firm”, brak w menu |
| Karta niezweryfikowana | edycja w kopii z licznikiem, brak kosza i łączenia | + „Połącz z inną firmą”, „Przenieś do kosza” | jak pracownik | odmowa |
| Karta zweryfikowana | nazwa i NIP zablokowane, „Poproś o dezaktywację” | bez kosza (poprawnie) | „Poproś o dezaktywację” | odmowa |
| Karta zgłoszona | znacznik i komunikat, bez przycisku prośby | jak pracownik | jak pracownik | — |
| Dokumenty | jedna lista, znacznik i filtr „Tylko certyfikaty”, „Pokaż poprzednie wersje” (aria-expanded), stany tekstem: wygasa, nie wpisano daty, bez terminu, zastąpiony | jak pracownik | — | — |
| Opiekunowie | „Przypisz mnie / Wybierz osobę” | jak pracownik | — | — |
| Dodawanie | wiele wierszy, podobna nazwa, link przy zajętym NIP-ie, wynik na wiersz (dodana / już jest / odrzucona z powodem) | — | — | formularz zamiast odmowy (B8) |
| Łączenie | „Łączyć firmy może administrator Firm”, brak przycisku na karcie | podgląd, powód wymagany, okno potwierdzenia, przejście na zachowaną firmę, historia „wchłonięta firma” | jak pracownik | odmowa |
| Stary adres po łączeniu | „Firma została połączona…”, karta zachowanej | jak pracownik | — | — |
| Kosz | 404 „Nie ma takiej firmy” (B10) | „Ta firma jest w koszu… przez Adela Administratorka”, „Przywróć firmę” działa, firma znika z wyszukiwania | — | — |
| Słowniki | „Podgląd. Słowniki zmienia administrator Firm” | dodaj, zmień, wyłącz / włącz, 0 przycisków usuwania | jak pracownik | „Słownik jest pusty” (B8) |
| Dzwonek | „Firma … jest już w WAPRO Mag” | — | „Prośba o dezaktywację: …” | — |

## Szczegóły z kryteriów zlecenia

- **Prośba o dezaktywację:** okno z wymaganym powodem, „Wyślij prośbę” nieaktywny bez powodu; po wysłaniu znacznik
  „zgłoszona do dezaktywacji” i powiadomienie u master data.
- **Kosz:** tylko u administratora i tylko u niezweryfikowanej; okno „T98 Do Kosza zniknie z listy. Kontakty,
  dokumenty i historia zostaną przy firmie”, bez daty usunięcia (zgodnie z decyzją PM).
- **Dodawanie:** 5 wierszy naraz, przycisk „Dodaj firmy (5)”; „Tylko w Intranecie” puste przed rolą, zaznacza się
  po wyborze producenta, odznaczone ręcznie zostaje odznaczone po dodaniu kolejnej roli; zły NIP i brak roli
  odrzucone z powodem; zajęty NIP daje „Otwórz istniejącą firmę”. axe: 0 naruszeń.
- **Karta:** kopia robocza zostaje po przełączeniu zakładki, zapis pokazuje „Zapisane. Zmiany są w karcie i w historii
  firmy.” i zostaje po przeładowaniu; odebranie roli zapisuje się w historii, zakładki zostają, bo certyfikat
  i opiekunowie pasują do każdej roli (zgodne z odstępstwem 5).
- **Słowniki:** zaznaczenie „certyfikat” zaznacza termin, termin da się odznaczyć; nowy rodzaj „Halal (test)” wyłączony
  zmienia stan na „wyłączony” z przyciskiem „Włącz”. axe: 0 naruszeń.
- **Dostępność:** axe bez naruszeń na liście, karcie, dodawaniu i słownikach; kolejność Tab zaczyna się od
  „Przejdź do treści”; okna zamyka Esc.
- **Tablet i telefon:** 768 px i 390 px bez poziomego przewijania na liście, karcie, dodawaniu, dokumentach
  i historii (zrzuty 21, 22).

## Na czerwono (vitest Firm, 36 testów)

| Mutacja | Co zepsute | Wynik |
|---|---|---|
| M1 | „Słowniki” widoczne dla każdego | złapana: „offers the dictionaries to the administrator only” |
| M2 | producent nie zaznacza „Tylko w Intranecie” | złapana: „ticks "Tylko w Intranecie" with the producer role…” |
| M3 | „Poproś o dezaktywację” zawsze (`deactivationAvailable` → true) | **niezłapana** (B3) |
| M4 | „Przenieś do kosza” zawsze (`canDelete` → true) | **niezłapana** (B3) |
| M5 | certyfikat nie włącza terminu | złapana: „adds a document kind: a certificate ticks its validity date…” |
| M6 | wersje zastąpione w głównej tabeli | złapana: „keeps one list, marks certificates…” |
| M7 | brak komunikatu pustej tabeli | **niezłapana** (dopisać razem z B5) |

Wymóg „co najmniej 3 testy na czerwono” spełniony (4 z 7). Po próbach `git status` czysty.

## E2E paletyzacji

W `make e2e` na PR-B2 pada jeden test paletyzacji („Nowe wyliczenie”, limit czasu 120 s). PR nie zmienia
paletyzacji (diff tylko `apps/companies/` i `changelog/`), a aplikacja paletyzacji pochodzi z pakietu wdrożenia.
**Na czystym `main` (4156220) z pakietem Canexpolu bez `companies` pada ten sam test w tym samym miejscu**
(„Nowe wyliczenie”, limit 120 s; 21 zaliczonych, 1 nieudany, 1 pominięty). Błąd jest niezależny od PR-B2;
należy do paletyzacji (aplikacja „wkrótce”) albo do jej ścieżki e2e.

## Uwagi do odstępstw programisty

| Nr | Odstępstwo | Ocena |
|---|---|---|
| 1 | Przebieg konektora robi seed, nie przeglądarka | Uzasadnione: przeglądarka nie powinna mieć drzwi do konektora; ścieżka sprawdza efekt na ekranie. |
| 2 | Adres w nagłówku z danych karty źródłowej | Uzasadnione; firma bez systemu matki pokazuje „Adres brak” (sprawdzone). |
| 3 | Opiekun tylko „Przypisz mnie” i osoby z karty | Uzasadnione kodem API PR-B1 (brak wyszukiwarki pracowników dla Firm); pełny wybór osoby to osobne zadanie API. |
| 4 | Kosz bez daty usunięcia | Zgodne z decyzją PM. |
| 5 | Zakładki według zapisanych ról, bez „Wymagań klienta” | Zgodne (PR-C poza zakresem). Uwaga B4: zakładki zostają słusznie, ale dokumenty odebranej roli dalej widać na liście. |
| 6 | `schema-typed-modules.json` bez zmian | Uzasadnione; typy ze wspólnego `schema.d.ts`, przebieg opisu API nietknięty. |
| 7 | Pełne e2e Firm tylko z pakietem Canexpolu | Uzasadnione; CI z pakietem FEBO nie uruchamia ścieżki Firm, dopóki FEBO nie ma `companies`. Ryzyko: regresje Firm nie wyjdą w CI, tylko w e2e Canexpolu na lab. |

Uwagi programisty: potwierdzam brak `/app/files` w obrazie api (świeży wolumen należy do roota; obszedłem tak samo).

## Do pakietu wdrożenia Canexpolu (poza PR)

`DEFAULT_ROLES` w Firmach to „client, supplier, carrier”, a pakiet Canexpolu nie ustawia `COMPANIES_ROLES`.
Bez tego rola producent (decyzja ZAD-070) nie jest dostępna: dodanie producenta kończy się „Ta rola nie jest
włączona w tym wdrożeniu: producent”. Przy włączaniu Firm u Canexpolu trzeba dopisać `COMPANIES_ROLES`
z `producer`.

## Zrzuty (`08-zrzuty/`)

| Plik | Co pokazuje |
|---|---|
| 01, 02 | wczytywanie listy i miganie przy pisaniu (B5, B6) |
| 03, 04 | surowa historia: dezaktywacja i zmiana ról (B2) |
| 05 | wynik dodawania 5 wierszy |
| 06 | kopia robocza z licznikiem (B9) |
| 07 | karta po odebraniu roli dostawca |
| 08–10 | konto bez roli: słowniki, formularz dodania, odmowa po wysłaniu (B8) |
| 11 | pracownik pod adresem firmy w koszu (B10) |
| 12–14 | lista pracownika, karta administratora, zweryfikowana u administratora |
| 15 | dokumenty z rozwiniętymi wersjami |
| 16 | prośba o dezaktywację, podwójna kropka (B11) |
| 17, 18 | potwierdzenie łączenia, stary adres po łączeniu |
| 19 | okno przeniesienia do kosza |
| 20 | słowniki po dodaniu i wyłączeniu rodzaju |
| 21, 22 | telefon 390 px: karta i lista |

Środowisko testu (kontenery, wolumeny i obrazy `cnx-zad074t`, pomocnicza kopia `main` i pliki testu na lab) usunięte po teście.
