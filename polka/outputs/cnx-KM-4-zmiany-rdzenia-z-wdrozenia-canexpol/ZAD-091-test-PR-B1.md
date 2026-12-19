<!--
opis: Niezależny test PR-B1 (serwer Firm): werdykt do poprawki (B1 łączenie odwraca wersje dokumentów), oba make check, 11 sprawdzeń na czerwono, ocena reguł, odstępstw i pytań
rodzaj: wynik
zadanie: ZAD-091
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 18.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, companies, PR-B1, test, BR-FIR, make check, łączenie firm, kosz
instancja: canexpol
-->

# Test PR-B1: serwer aplikacji Firmy

Gałąź zadania ZAD-074, commity 55875eb, 26895dd i cb9fd55 na bazie ee9e5bc (`main`). Wszystkie trzy podpisane
„Portal Canexpol <portal@canexpol.redai.pl>”, tytuły „Canexpol ZAD-074: …”. Testy na lab w osobnej kopii
`~/pr/zad074-test` (projekt compose `cnx-zad074t`, wdrożenie Canexpol z kopii `~/pr/zad074-test-wdr`).

## 1. Werdykt: do poprawki

Rdzeń wspólny z FEBO jest bezpieczny. Bez `companies` w `apps.json` `make check` jest zielony, a liczba testów rdzenia
jest taka sama jak na `main` (1817). Poza `apps/companies` zmieniła się jedna linia w `api/tests/db_cleanup.py`
i plik w `changelog/`. Z Firmami lint, mypy, vitest i tools są zielone. W pytest padł tylko test wydajności rdzenia,
który osobno przechodzi 3 razy na 3. Migracje działają w obie strony, schemat `app_companies` jest osobny, a klucze
obce prowadzą tylko do `core_*`.

Do poprawki przed PR jest **B1**: po ręcznym łączeniu firm bieżącą wersją dokumentu zostaje starszy, wygasły
dokument firmy wchłoniętej, a ważny dokument firmy zachowanej staje się „zastąpiony”. Firma trafia wtedy na listę
„wygasłe”. To łamie BR-FIR-005 i BR-FIR-017, a w dokumentacji GMP to błąd merytoryczny. Poprawka jest mała
i dotyczy tylko `apps/companies`. B2–B4 nie blokują: można je poprawić razem z B1 albo przyjąć jako znane
(B2 wymaga decyzji PM).

## 2. Błędy

### B1. Łączenie firm odwraca kolejność wersji dokumentów · ważny (blokuje PR)

- **Reguła / punkt API:** BR-FIR-005, BR-FIR-017; `POST companies/{id}/merge/` → `api._move()`.
- **Kroki:**
  1. firma z systemu matki „Hurtownia Lipa” (zachowana) i ta sama firma dodana w Intranecie bez NIP-u (wchłaniana);
  2. rodzaj dokumentu „gmp” oznaczony jako certyfikat;
  3. pracownik dodaje u wchłanianej certyfikat ważny do 08.12.2026 (dziś minus 10 dni);
  4. później dodaje u zachowanej certyfikat ważny do 14.10.2027;
  5. administrator Firm łączy obie firmy.
- **Oczekiwane:** bieżący jest certyfikat ważny do 14.10.2027 (dodany później), a starszy ma stan „zastąpiony”.
  Firma nie ma uwagi „wygasłe”.
- **Faktyczne:** wersja 2 to certyfikat z 08.12.2026 w stanie „wygasły”, a wersja 1 to certyfikat z 14.10.2027
  w stanie „zastąpiony”. Filtr listy `flag=expired` zwraca zachowaną firmę.
- **Przyczyna:** `_move` dopisuje dokumenty wchłoniętej jako wersje `top+1…` po wersjach zachowanej, bez względu
  na datę dodania.
- **Dowód:** test `t02` w `~/pr/zad074-test/t-tester-testy.py.txt`, wynik w `t-brzeg.log`:
  `T02 docs [(2, 'expired', '2026-12-08', …), (1, 'superseded', '2027-10-14', …)]`. Powtórzenie z wypisanym
  identyfikatorem potwierdziło, że filtr „wygasłe” zwraca zachowaną firmę.
- **Luka w testach:** `test_br_fir_005` łączy firmy bez dokumentów tego samego rodzaju po obu stronach.

### B2. Firma i dokument w koszu co noc zgłaszane jako nieudane usunięcie · ważny (nie blokuje, decyzja PM)

- **Reguła:** BR-FIR-015 i BR-FIR-021 (kosz bez usuwania na stałe); kosz rdzenia `recycle.purge_due`.
- **Kroki:** administrator przenosi niezweryfikowaną firmę do kosza; nocne zadanie `recycle.purge` biegnie
  po terminie kosza (+40 dni), a potem kolejnej nocy (+41 dni).
- **Oczekiwane:** firma zostaje w koszu (to się dzieje), a nocne zadanie nie zgłasza błędu.
- **Faktyczne:** firma zostaje, ale każdej nocy jej pozycja trafia do `failed` w wyniku zadania, bo model
  `_Permanent` rzuca ProtectedError. Każda pozycja Firm w koszu będzie tam co noc bez końca. Komunikat karty
  „Firma jest w koszu. Do {purge_at} może ją przywrócić…” obiecuje termin, który nie obowiązuje.
- **Dowód:** test `t06`: `PurgeRun(... failed=['5d5b45c5-…'])` w obu przebiegach. `test_br_fir_021` woła
  `purge_due` (+3650 dni), ale nie sprawdza `failed`.
- **Uwaga:** rdzeń zna klucz manifestu `hard_delete`, ale `purge_due` go nie czyta. Czysta poprawka wymaga
  zmiany w rdzeniu: pomijać pozycje aplikacji z `hard_delete: False` albo nie nadawać im `purge_at`. To zmiana
  wspólna z FEBO, więc decyduje PM: osobne zadanie albo znane ograniczenie. Sam komunikat z datą można poprawić
  w Firmach od razu.

### B3. Luki w testach reguł · drobny

| Reguła | Czego test nie łapie | Dowód |
|:---|:---|:---|
| BR-FIR-002 | Warunek „już zweryfikowana” w `_settle_verification`. Po jego usunięciu test przechodzi, a zweryfikowana firma dostaje powiadomienie przy każdej zmianie karty (3 zamiast 1). | R10 i `t12` |
| BR-FIR-003 | NIP ze spacjami i z „PL” (działa poprawnie, ale bez testu) | `t03` |
| BR-FIR-005 | Konflikt wersji dokumentów i opiekunów przy łączeniu | B1, `t02` |
| BR-FIR-007 | Rola master data nie występuje w macierzy uprawnień | `t01` (28 tras poprawnie) |
| BR-FIR-015 | Przywrócenie z kosza z danymi: uwaga, kontakty, opiekunowie, dokumenty (działa) | `t07` |

### B4. Opiekun usunięty przy łączeniu nie zostawia widocznego śladu · drobny

- **Reguła:** BR-FIR-005 („opiekunowie przechodzą do zachowanej”), BR-FIR-025.
- **Faktyczne:** przy konflikcie rodzaju opiekuna `_move` usuwa opiekuna wchłoniętej na stałe. Ślad trafia tylko do
  kontekstu zdarzenia `company_merged`, a API historii zwraca `changes` bez kontekstu. W historii widać jedynie
  „wchłonięto firmę X”, bez informacji o utraconym opiekunie.
- **Dowód:** `t02`: po łączeniu został jeden „handlowiec” (opiekun zachowanej), a zdarzenie w historii nie zawiera
  usuniętego opiekuna.

## 3. `make check`

| Przebieg | Wynik | Testy serwera | Czas |
|:---|:---|:---|:---|
| bez Firm | zielony | 2404 passed, 6 skipped | 17 min 52 s |
| z Firmami | 1 test zawodny | 2473 passed, 1 failed, 6 skipped | 16 min 43 s + 2 min 19 s |

- **Bez Firm** (`apps.json` jak w repozytorium wdrożenia), log `~/pr/zad074-test/t-check-bez.log`:
  - lint i mypy bez uwag;
  - pytest 832,8 s, pokrycie 93,09%;
  - vitest 1285 testów w 91 plikach, tools 298 testów;
  - `check: zielone`.
- **Z Firmami** (`companies` w `apps.json`), log `t-check-z.log`:
  - lint bez uwag, mypy rdzeń 470 plików, aplikacje 100 plików;
  - pytest 910 s, pokrycie 93,10%;
  - padł `tests/test_jobs_health.py::test_the_panel_aggregates_a_hundred_thousand_runs_in_under_three_hundred_ms`
    (mediana 357 ms przy progu 300 ms). To test wydajności rdzenia, niezwiązany z Firmami, i osobno przeszedł
    3 razy na 3. Lab był wtedy obciążony testami innych zadań.
  - Make przerwał po pytest, więc vitest i tools uruchomiłem osobno z tym samym wdrożeniem
    (log `t-reszta-z.log`): vitest 1285 w 91 plikach, tools 298, wszystko zielone.
- **Różnica przebiegów:** 70 testów aplikacji Firmy (2474 − 2404). Rdzeń main i gałęzi zbiera po 1817 testów
  (`--collect-only`), a `diff` katalogów `api/` różni się tylko w `tests/db_cleanup.py`.
- **Inne sprawdzenia:**
  - opis API (`spectacular --validate`): 0 błędów, 9 ostrzeżeń, w tym jedno z Firm (kolizja `operationId` listy
    i karty, taka sama jak w Standardach, Spisie osób i rdzeniu);
  - `makemigrations --check`: bez zmian;
  - migracje na nowej, pustej bazie (log `t-migracje.log`): `migrate` → `migrate companies zero` (0 tabel, schemat
    usunięty) → `migrate` (6 tabel);
  - klucze obce z `app_companies` prowadzą do `core_accounts.user`, `core_contractors.contractor`,
    `core_files.file_record` i do własnych tabel (niezmiennik 11 spełniony); tabel Firm poza schematem brak.

## 4. Sprawdzenia „na czerwono”

Każde sprawdzenie psuje warunek, uruchamia test reguły i cofa zmianę (`git checkout`). Po każdym `git diff` jest
pusty. Skrypt `t-czerwono.sh`, log `t-czerwono.log`.

| Nr | Reguła | Zepsucie | Wynik |
|:---|:---|:---|:---|
| R01 | 007 | łączenie dla `companies.user` | padły 2 testy (reguła i macierz) |
| R02 | 015 | do kosza także firma z kartą | padł test reguły |
| R03 | 018 | usuwanie wersji zastąpionej bez 409 | padł test reguły |
| R04 | 017 | najnowsza wersja liczona jako najstarsza | padł test reguły |
| R05 | 031 | producent bez „tylko w Intranecie” | padł test reguły |
| R06 | 032 | odwrócony filtr firm z uwagami | padł test reguły |
| R07 | 037 | zmiana `localOnly` u zweryfikowanej | padł test reguły |
| R08 | 016 | próg „wygasa” 31 dni zamiast 30 | padł test reguły |
| R09 | 020 | limit pliku 40 MB zamiast 20 MB | padł test reguły |
| R10 | 002 | bez warunku „już zweryfikowana” | **test przeszedł** (luka B3); mój `t12` pada |
| R11 | 013 | prośba o dezaktywację bez master data | padł test reguły |

10 z 11 sprawdzeń złapały testy programisty, a R10 złapał dopiero mój test `t12`.

## 5. Reguły BR-FIR

Każda reguła ma jeden test `test_br_fir_<nr>` (34 testy na 34 reguły).

| Reguła | Ocena |
|:---|:---|
| 001, 004, 006, 008–012, 014, 019, 022, 024, 026, 027, 033–036 | zgodne; testy sprawdzają regułę |
| 002 | działa; luka w teście (B3, R10) |
| 003 | działa także dla spacji, „PL” i małych liter (`t03`); brak testu wariantów |
| 005 | **błąd B1**; drobny B4 |
| 007 | zgodne; master data w macierzy dodałem w `t01` (28 tras poprawnie) |
| 013 | zgodne; bez master data 409 z komunikatem (`t10`, R11) |
| 015 | zgodne (R02); przywrócenie z danymi działa (`t07`); B2 |
| 016, 018, 020, 031, 032, 037 | zgodne, potwierdzone na czerwono |
| 017 | zgodne w zwykłym dodawaniu (R04, inny wariant zastępuje poprzedni, `t09`); przy łączeniu B1 |
| 021 | zgodne; B2 (co noc w `failed`) |
| 023 | zgodne na danych (opiekunowie); ukrywanie zakładek należy do PR-B2 |
| 025 | zgodne; wyjątek B4 |

**Przypadki brzegowe ze zlecenia:**

| Przypadek | Wynik |
|:---|:---|
| wiersze mieszane | jeden wsad: 2 utworzone, 2 „exists”, 4 odmowy, każda z powodem; powstały 3 firmy (`t04`, `t04b`) |
| NIP z myślnikami i spacjami | rozpoznany jako ten sam (`t03`) |
| rola spoza `COMPANIES_ROLES` | odmowa wiersza z powodem (`t04`) |
| `localOnly` bez systemu matki | przy dodaniu po cichu pominięte, zmiana na karcie 400 z polem `localOnly` (`t05`) |
| dokument bez wariantu | odmowa (test BR-FIR-019) |
| plik ponad 20 MB i zły format | odmowa (test BR-FIR-020, R09) |
| 409 dla wersji zastąpionej | jest (R03); po usunięciu nowszej poprzednia znów jest bieżąca i można ją usunąć, a numeracja idzie dalej (`t08`) |
| łączenie dwóch NIP-ów | odmowa (test BR-FIR-006) |
| 301 dla wchłoniętego | karta odpowiada 301; dokumenty, kontakty i historia działają na zachowanej (`resolve_id` idzie za połączeniem, `t11`) |
| nocny przebieg dwa razy | bez drugiego powiadomienia (test BR-FIR-002) |
| dezaktywacja bez master data / bez systemu matki | 409 z komunikatem; przyczyna na karcie (`t10`) |

**Uprawnienia:** pracownik, administrator i konto bez roli są w macierzy programisty (`test_api_shapes`), a master
data sprawdziłem w `t01`. Master data ma uprawnienia pracownika: 403 na łączeniu, kandydatach do łączenia, koszu,
przywracaniu i zmianie słowników. Prośbę o dezaktywację odbiera jako rola, a nie dostaje szerszego dostępu.

## 6. Odstępstwa i pytania programisty

| Nr | Odstępstwo | Ocena |
|:---|:---|:---|
| 1 | historia: pracownik widzi swoje wpisy | uzasadnione rdzeniem: `core/cockpit/manifests.py:654` odrzuca `auto_grant` z `data_scope="all"`; pełna historia dla każdego to decyzja człowieka (pytanie 1) |
| 2 | doc i xls w formatach | uzasadnione, dokumenty klientów bywają w Wordzie i Excelu; limit i format działają (R09) |
| 3 | łącznik testowy zamiast WAPRO i Optimy | uzasadnione w PR rdzenia; prawdziwe łączniki są we wdrożeniach |
| 4 | usuwanie tylko firm z Intranetu bez karty | ostrzejsze niż specyfikacja, zgodne z BR-FIR-015 |
| 5 | NIP zmieniony na cudzy daje 400 `taxId` | uzasadnione, spójne z odmowami pól |
| 6 | kontakt usuwany na stałe | uzasadnione: historia zapisuje pełne dane kontaktu sprzed usunięcia; patrz pytanie 2 |
| 7 | klucze powiadomień bez przedrostka | zgodne z konwencją Standardów (`procedure_published`) |
| 8 | BR-FIR-023 na opiekunach | wystarczy dla serwera; zakładki sprawdzi PR-B2 |
| 9 | 301 dla wchłoniętego | zgodne z niezmiennikiem 14; podtrasy rozwiązują identyfikator do zachowanej |
| 10 | słowniki czyta każdy | uzasadnione, formularze potrzebują rodzajów |
| 11 | pola odmów w camelCase | zgodne ze standardem 4.1 (JSON w camelCase) |

**Pytania do PM** (oceniam merytorycznie, to nie błędy):

1. **Historia dla każdego:** rdzeń nie pozwala dać jej manifestem; wymaga to nadania zakresu przez administratora.
   Wariant programisty jest bezpieczny.
2. **Kontakt do kosza:** nie jest potrzebny, bo historia zachowuje dane sprzed usunięcia. Te dane widzi jednak tylko
   administrator i autor wpisu, nie zwykły pracownik.
3. **Typy dla PR-B2:** opis API przechodzi walidację, a `schema_types` w `make check` jest zielone, więc typy można
   wygenerować w PR-B2 bez zmian w PR-B1.

## 7. Uwagi informacyjne

- Specyfikacja §3.2 wymienia `task_types` `companies.identity`, a kod korzysta z typu rdzenia `contractor_identity`
  przez `declare_identity_role`. Rozjazd do poprawienia w specyfikacji, nie w kodzie.
- Etykiety bez gettext, tak jak w części rdzenia (`core/tasks/groups.py`).
- `localOnly` przy dodaniu bez systemu matki jest pomijane po cichu, a na karcie daje 400. Warto ujednolicić
  w PR-B2 (ekran i tak nie pokaże przełącznika).
- Zawodne testy rdzenia przy obciążeniu: `test_jobs_health` (ten test) i `test_br_job_015` (zgłoszony przez
  programistę). Kandydaci na osobne zadanie w intranet2.0.
- Gałąź scala się bez konfliktów z najnowszym `origin/main` (335508a).
- Podczas rozpoznania przez pomyłkę wykonałem `git fetch` w kopii programisty na lab (`~/pr/wdrozenie-zad074`)
  i w kopii `zad074` w portalu. Zmieniły się tylko referencje zdalne, bez zmian w plikach i gałęziach.
- Po teście usunąłem kontenery, wolumeny i obraz projektu `cnx-zad074t`. Kopia `~/pr/zad074-test` z logami
  i moimi testami (`t-tester-testy.py.txt`) zostaje na lab.
