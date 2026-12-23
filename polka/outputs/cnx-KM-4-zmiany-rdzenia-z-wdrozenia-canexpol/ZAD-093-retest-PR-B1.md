<!--
opis: Ponowny test PR-B1 (serwer Firm) po poprawkach 6cc2fec: B1–B4 naprawione z dowodem, brak nowych błędów, werdykt gotowe do PR.
rodzaj: wynik
zadanie: ZAD-093
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 18.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, companies, PR-B1, retest, łączenie firm, kosz, BR-FIR-002, BR-FIR-005, 6cc2fec
instancja: canexpol
-->

# Ponowny test PR-B1 po poprawkach (6cc2fec)

Zlecenie Z-205 · ZAD-093 (część ZAD-074) · Tester · 18.12.2026 · wejścia: `02-test-PR-B1.md`, `03-poprawki-PR-B1.md`

## Werdykt: gotowe do PR

- B1–B4 są naprawione. Każdy potwierdziłem uruchomieniem na nowym kodzie.
- Nie znalazłem nowych błędów.
- Jest jedna drobna uwaga do opisu PR (niżej). Nie blokuje PR.
- Rdzeń (`api/core/`) bez zmian: diff `cb9fd55..6cc2fec` dotyka tylko 5 plików w `apps/companies/`. Zachowanie dla wdrożeń bez `companies` w `apps.json`, w tym FEBO, się nie zmienia.

## Jak testowałem

- Kopia testera na lab `~/pr/zad074-test` odświeżona archiwum `git archive 6cc2fec`.
  - Różnica względem poprzedniej kopii (cb9fd55): dokładnie te same 5 plików co w diffie. Kopia odpowiada commitowi.
  - Projekt Compose `cnx-zad074t`, pakiet wdrożenia Canexpolu z `companies` w `apps.json`.
- Kopia `zad074` w portalu: tylko odczyt (`git log`, `git diff`, `git archive`). Bez `git fetch`, `git status` czysty.
- Commity podpisane „Portal Canexpol <portal@canexpol.redai.pl>”, tytuły „Canexpol ZAD-074: …”. Zgodne z decyzją PM.
- Po teście usunąłem kontenery, wolumeny i obraz `cnx-zad074t`; sprawdzone, zostało 0 sztuk każdego. Pliki testów tymczasowych usunięte z drzewa.
- Logi na lab: `t-firmy-r.log`, `t-retest.log`, `t-retest2.log`, `t-czerwono-r.log`.

| Przebieg | Wynik |
|---|---|
| `pytest apps/companies` (testy programisty) | **73 passed** (było 70, doszły 3) |
| Nowe testy brzegowe testera R01–R07 | **7 passed** |
| Dawne testy brzegowe t01–t12 | wszystkie zielone poza t06; t06 to znane ograniczenie rdzenia (B2) |

Pełnego `make check` nie powtarzałem, zgodnie ze zleceniem. Programista ma 2470 passed; jedyny czerwony to zawodny test wydajności rdzenia `test_jobs_health`.

## Ocena B1–B4

| Błąd | Naprawiony | Dowód z uruchomienia |
|---|---|---|
| **B1** łączenie odwraca wersje | **tak** | R01 / t02: po łączeniu `[(nowy, v2, valid), (stary, v1, superseded)]`; `flag=expired` i `flag=flagged` nie zwracają zachowanej firmy. R02 (najnowszy we wchłoniętej): ten sam poprawny układ. |
| **B2** data w koszu (część Firm) | **tak** | R07: usunięcie firmy i dokumentu daje komunikat bez daty i `binEntry.purgeAt = null`. Karta firmy w koszu (410) też ma `purgeAt = null`. Część rdzenia bez zmian: `purge_due` +40 dni daje 2 pozycje w `failed`, firma i dokument zostają w bazie. To znane ograniczenie, nie błąd. |
| **B3** luki w testach | **tak** | Psucie R10 (bez warunku „już zweryfikowana”) wywraca `test_br_fir_002_parent_card_with_same_tax_id_joins`, 1 failed. Wcześniej łapał je tylko mój t12. Programista sprawdził na czerwono pozostałe dopisane testy (003, 015, macierz danych podstawowych). |
| **B4** opiekun znika bez śladu | **tak** | R01: API historii zachowanej firmy, zdarzenie `company_merged`, `changes.droppedCaretakers.before = [{kind: handlowiec, kindName: Handlowiec, user: <pracownik>}]`, `after: null`. Na karcie zostaje opiekun zachowanej firmy. |

Dodatkowe sprawdzenie na czerwono: stary kod z cb9fd55 w nowym drzewie testów.

- Stary `api.py`: 5 testów programisty pada. Są to oba warianty kolejności wersji, opiekun w historii oraz kosz bez daty (015 i 021).
- Stary `views.py`: padają 2 testy (015 i 021, komunikat z datą).
- Testy więc pilnują wszystkich czterech poprawek. Po każdej próbie kod przywrócony, `git status` czysty.

## Przegląd diffu cb9fd55..6cc2fec

Nowa funkcja `_renumber` przy łączeniu:

1. Bierze wersje danego rodzaju dokumentu z obu firm (także te w koszu) w kolejności `uploaded_at`, a przy remisie `pk`.
2. Przenosi je ponad dotychczasowe maksimum.
3. Potem numeruje je od 1.

Ograniczenie unikalności `(company, kind, version)` nie pęka po drodze.

| Obszar | Ocena | Dowód |
|---|---|---|
| Warianty dokumentów | bez szkody. Model (BR-FIR-017) mówi, że nowszy dokument tego samego rodzaju zastępuje starszy bez względu na wariant, więc numeracja po rodzaju jest właściwa. Warianty każdego dokumentu zostają. | R03: 4 dokumenty przeplatane (kremy / balsamy / oba / kremy) dostają v1–v4 według daty dodania. Bieżący jest ostatni, warianty bez zmian. |
| Dokumenty bez daty ważności | bez szkody. Numeracja nie zależy od `valid_until`, a stan liczy się od nowa. | R04: nowszy certyfikat bez daty staje się bieżący ze stanem `no_date`, a firma trafia do filtra `no_date`. Rodzaj bez terminu (`umowa`) daje v2 `valid`, v1 `superseded`. |
| Dokument w koszu w chwili łączenia | poprawnie | R05: w bazie v1 (wchł.), v2 (zach.), v3 (wchł., w koszu); na liście bieżący v2 `valid`, bez flagi „wygasłe”. Po przywróceniu v3 wraca jako bieżący, ze stanem `expired`, tak jak przed łączeniem. |
| Ten sam czas dodania; rodzaj tylko po jednej stronie | poprawnie | R06: remis `uploaded_at` rozstrzyga `pk` bez błędu bazy. Rodzaj tylko u zachowanej ma numery bez zmian. Rodzaj tylko u wchłoniętej przechodzi jako v1. |
| Historia (`_merge_changes`) | poprawnie | Pole `dropped_caretakers` pojawia się tylko przy konflikcie, a kontekst zdarzenia jest bez zmian. |
| Kosz (`entry_shape`, `views.py`) | poprawnie, tylko Firmy | `purge_at: None` w kształcie Firm. Rdzeń nietknięty. |

Uwagi bez wagi błędu:

- Funkcja `_renumber` przenumerowuje także rodzaje, w których wchłonięta ma dokumenty tylko w koszu. To zamierzone: przywrócony dokument ma trafić na właściwe miejsce (R05).
- Liczba aktualizacji rośnie liniowo z liczbą wersji (dwie aktualizacje na wiersz). Przy realnych liczbach wersji na firmę to pomijalne.

## Nowe błędy

Brak.

**Uwaga do opisu PR (drobna, nie blokuje):** wspólny kosz powłoki dalej pokazuje datę usunięcia dla pozycji Firm.

- `GET /api/v1/recycle/` zwraca dla firmy i dokumentu `purgeAt: "2027-01-17"`, bo kształt rdzenia bierze `purge_at` z pozycji (R07).
- Ekran kosza powłoki obieca więc termin, którego nie będzie. Firmy pokazują już puste pole, ale wspólny kosz nie.
- To ta sama część rdzenia co wpis w `failed` (B2, decyzja PM, osobne zadanie), więc nie traktuję tego jako błędu PR-B1.
- Proponuję dopisać jedno zdanie w „Znanych ograniczeniach” opisu PR: „ekran kosza powłoki pokazuje dla pozycji Firm datę usunięcia, której nie będzie”. Do tego samego zadania rdzenia warto dołożyć ukrycie tej daty przy `hard_delete: False`.

## Co zostało

- Decyzja PM o części B2 w rdzeniu (`purge_due` i data w koszu powłoki): osobne zadanie albo znane ograniczenie.
- Wysłanie gałęzi i link do PR: po stronie koordynatora i PM.
