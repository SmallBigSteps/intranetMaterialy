<!--
opis: Test PR-A (ZAD-061): make check zielony na ccbd91d, werdykt do poprawki — blokująca B1 (po łączeniu nocny przebieg kart może stanąć), 2 drobne uwagi.
rodzaj: wynik
zadanie: ZAD-071
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad061aplikacjaogolnafirmyTester
zmiana: 15.12.2026, zad061aplikacjaogolnafirmyTester
status: do akceptacji
slowa: PR-A, test, Firmy, core.contractors, merge, make check, kontrakt 1.5
instancja: canexpol
-->

# Test PR-A: rejestr kontrahentów dla Firm

**Gałąź:** `canexpol/zad-061-firmy`, testowany commit **`ccbd91d`** (ostatni na gałęzi, kopia na lab identyczna, bez zmian lokalnych)
**Data:** 15.12.2026

## Werdykt

**Do poprawki: jedna uwaga blokująca (B1).** Reszta jest zgodna ze specyfikacją i zasadami PR. Dla wdrożeń, które nie używają nowych funkcji (FEBO), nic się nie zmienia. Po poprawce B1 wystarczy ponowne uruchomienie testów rejestru i `make check`.

## make check (dev Canexpol, lab)

Uruchomione przez Testera: `~/pr/zad061/sprawdz.sh`, start 12:27:47, koniec 12:44:16, kod wyjścia 0.

| Etap | Wynik |
|---|---|
| ruff | All checks passed |
| mypy | bez błędów: 449 + 73 pliki |
| pytest api | **2239 passed, 6 skipped**, pokrycie 92,99% (próg 80%) |
| testy web (vitest) | **1077 passed**, 84 pliki |
| pytest tools | zielone |

Liczby są takie same jak w opisie PR od Programisty. Log: `~/pr/zad061/check.log`, log Programisty zachowany w `~/pr/zad061/check-programista.log`.

## Odpowiedzi na punkty 1–6

**1. Gałąź i zakres: OK.**
- `origin/main` = `ad98fba` (PR #335, sprawdzone `git ls-remote`) i jest przodkiem HEAD.
- Poza main są 3 commity, wszystkie z tytułem „Canexpol ZAD-061: …” (`e514389`, `a58bf48`, `ccbd91d`).
- Zmienionych jest 11 plików, tylko `api/core/contractors/*`, `api/tests/{sources_kit,test_contractors}.py`, kontrakt, open-gaps i changelog. Nie ma `apps/companies`, pakietów wdrożeń ani nazw WAPRO, RSPO czy R&D.
- Odniesienia „canexpol ZAD-061” w komentarzach pojawiają się tak samo, jak „canexpol ZAD-067” na main.

**2. make check: zielony** na `ccbd91d` (tabela wyżej).

**3. Przegląd diffu i próby własne.** Testerskie próby (plik tymczasowy w kopii na lab, usunięty po uruchomieniu, `git status` czysty) przeszły 6 z 6:

| Obszar | Wynik | Dowód |
|---|---|---|
| `merge` w transakcji | OK: odbiorca `contractor_merged`, który rzuca wyjątek, cofa wszystko (karty zostają, brak `merged_into`, brak audytu, zadanie dalej NEW) | próba P2 |
| Odmowa przy dwóch NIP-ach | OK | `identity.py` (merge, warunek `keep.tax_id and absorb.tax_id`), test `..._is_refused[two tax ids]` |
| Łańcuch A→B→C, `resolve_id` | OK: `resolve_id(A)` i `resolve_id(B)` dają C, `by_source` karty A daje C, łączenie z A odrzucone | próba P1 |
| Wyszukiwania pomijają wchłonięte | OK (`by_tax_id`, `by_tax_digits`, `search`); `by_source` prowadzi do firmy zachowanej | `api.py`, próba P1 |
| Wycofanie zadań `contractor-merge-*` / `contractor-duplicate-*` | działa zgodnie ze spec., ale skutek dla kolejnych przebiegów: **B1** | próby P5, P6 |
| Audyt z osobą i powodem | OK: `contractor_merged` ma `actor` i `context.reason`, `task_withdrawn` ma tę samą osobę | próba P3 |
| Migracja 0004 odwracalna | OK: dwa `AddField` z null, test w obie strony | `test_the_merge_migration_goes_both_ways` |
| Sygnały przy identycznym przebiegu | OK: drugi identyczny przebieg nie wysyła nic, także po łączeniu (0 × `card_attached`, 0 × `contractor_merged`) | test `..._comes_and_goes`, próba P1 |

**4. Zgodność FEBO: OK.**
- Bez `declare_identity_role` zadania idą do `shell.admin_biz` (próba P3: zadanie `contractor-merge` ma `target_role=shell.admin_biz`).
- Istniejące testy rejestru są bez zmian (w `test_contractors.py` zmieniona jest tylko jedna linia importu, reszta to dopisane testy).
- Role `client` i `carrier` działają po staremu. Nowych ustawień nie ma (0 odwołań do `settings`/`environ` w diffie).
- Nowe kolumny są null, a sygnały bez odbiorców nic nie robią.
- Zastrzeżenie: `make check` szło z pakietem Canexpolu. Z pakietem FEBO nie było uruchamiane, bo na lab go nie ma.

**5. Kontrakt 1.5: zgodny z kodem.**
- §3.3 opisuje łączenie tak, jak działa `merge`.
- §4: jedna karta na rolę.
- §7.1: `merged_into`, `merged_at`.
- §7.5: rola tożsamości i `IdentityRoleRefusedError`.
- §8: sygnały z argumentami jak w `signals.py`, konwencja `payload["address"]`.
- §9, §10, §13 i §14 (wersja 1.5).
- Wpis w `docs/decisions/open-gaps.md` (trasy HTTP z §8) i `changelog/canexpol-zad-061-firmy.md` są na miejscu i w formacie z `changelog/README.md`.

**6. „Różnice wobec specyfikacji”: żadna nie jest błędem.**
- R1 już na main (0004, kontrakt 1.5, wymiar `supplier`): wynika z kolejności scaleń, jest świadoma i poprawna.
- R2: dwie firmy tymczasowe bez NIP-u. Zgadza się z BR-FIR-004 (firmy bez NIP-u nigdy nie łączą się same) i opisem w §4.
- R5: brak „przepięcia” w `upsert` to prawda, bo `resolve` przy istniejącej karcie zawsze zwraca jej firmę. Przepięcie robi tylko `merge`, a ono wysyła `contractor_merged`. Firmy (PR-B) muszą więc słuchać obu sygnałów, warto to dopisać do zadań PR-B.
- R3: firma tymczasowa przejmuje NIP firmy wchłanianej i staje się potwierdzona. Rozsądne rozstrzygnięcie, ale ta ścieżka wywołuje drugi przypadek B1 (próba P5).

## Uwagi

### B1 (blokująca): po łączeniu nocny przebieg całej tabeli kart może stanąć na stałe

**Gdzie:** `api/core/contractors/identity.py`, `merge` → `_withdraw_identity_tasks` (wycofuje też zadania `contractor-duplicate-{keep}-…` i `contractor-merge-{keep}`) w połączeniu z `raise_duplicate_task` / `raise_merge_task`, które wołają `tasks.create` z tym samym kluczem.

**Mechanizm:**
- `core/tasks/api.py` `create` odmawia (`TaskRefusedError`), gdy zadanie o tym kluczu jest już w stanie końcowym.
- `TaskRefusedError` nie jest łapany per wiersz w `core/sources/sync.py` `_write`, bo łapane są tylko `ValueError`, `TypeError`, `KeyError`, `DataError` i `IntegrityError`.
- Cały przebieg kończy się więc stanem `failed` z powodem „przebieg przerwany nieprzewidzianym błędem”. Nic się nie zapisuje do końca tabeli i nic nie jest dezaktywowane.
- Tak dzieje się co noc, aż ktoś ręcznie ruszy zadanie.

**Kroki (próby na lab, commit `ccbd91d`):**
- **P6:** w tabeli klientów firma K ma dwie karty z NIP-em X, więc ma otwarte zadanie duplikatu. Do K łączymy firmę tymczasową (`merge(K, P)`).
  - Zadanie duplikatu K przechodzi w `withdrawn`, choć duplikat u źródła nadal istnieje.
  - W źródle pojawia się trzecia karta z NIP-em X → `run.state=failed`, `rows_failed=0`, powód: „Zadanie shell/contractor-duplicate-…-klienci jest już wycofane — rozstrzygniętego zadania nie wystawia się ponownie…”.
- **P5:** ścieżka z różnicy R3 (`merge(tymczasowa, potwierdzona)`). Zachowana firma przejmuje NIP, a jej zadanie `contractor-merge-{keep}` zostaje wycofane. Gdy u źródła karta tej firmy zmieni NIP → `run.state=failed`, powód: „Zadanie shell/contractor-merge-… jest już wycofane…”.

**Oczekiwane:** przebieg przechodzi, a nowa sprawa dostaje zadanie albo przynajmniej jest jednym złym wierszem.
**Faktyczne:** przebieg całej tabeli jest przerwany.

**Uwagi do poprawki:**
- Pułapka „klucz zadania w stanie końcowym” istnieje na main także dla zadań rozstrzygniętych przez człowieka. `merge` wytwarza ją jednak systematycznie przy każdym łączeniu.
- FEBO jej nie odczuje, dopóki nie woła `merge`. Canexpol odczuje ją od pierwszego łączenia w Firmach.

**Propozycja (do wyboru przez Programistę lub koordynatora):**
- (a) `raise_duplicate_task` i `raise_merge_task` nie wywracają przebiegu, gdy zadanie o tym kluczu jest zamknięte, np. klucz z kolejnym numerem albo pominięcie z wpisem w `SyncError`. To naprawia też analogię z main.
- (b) Dodatkowo `_withdraw_identity_tasks` wycofuje zadania duplikatu tylko strony wchłoniętej. Duplikat kart zachowanej firmy dalej jest faktem u źródła, a wycofanie go chowa przed ludźmi.
  - To odejście od zdania specyfikacji R3 („…obu stron”), więc wymaga decyzji koordynatora.
- Do tego test regresji na P5 i P6.

### D1 (drobna): `merge` przyjmuje pusty powód
`identity.py` `merge(..., reason: str)`: próba P4 z `reason=""` przechodzi i audyt dostaje pusty powód. Specyfikacja mówi o audycie z osobą i powodem. Proponuję odmowę `MergeRefusedError` przy pustym albo samych spacjach albo przynajmniej wymóg po stronie Firm w PR-B.

### D2 (drobna): opis PR według starszego wzoru
`PR-A-opis.md` ma układ z zasad PR (ZAD-027), a repozytorium ma nowszy `.github/pull_request_template.md`. W opisie brakuje:
- linii „Rodzaj: funkcja”,
- linii „Co musi zrobić wdrożenie: nic”,
- przy migracji dopisku „(odwracalna: tak)”.

Nagłówek „Przegląd FEBO” ma w szablonie nazwę „Przegląd drugiej strony”, a stopka zadania brzmi „Zadanie: canexpol ZAD-061”. Warto dopasować przed założeniem PR.

### D3 (informacyjna): role po łączeniu liczą się tylko z żywych kart
`sync._refresh_contractor` kończy się bez zmian, gdy firma nie ma żywej karty. Łączenie firmy, której karty zniknęły, nie dopisuje więc jej ról do zachowanej. To spójne z zasadą rejestru (role = suma żywych kart, spec. R2), nie błąd. Warto o tym pamiętać w ekranie łączenia w PR-B.

### D4 (informacyjna): blokady w kolejności keep → absorb
`merge` blokuje `select_for_update` najpierw `keep`, potem `absorb`. Dwa równoczesne łączenia tej samej pary w odwrotnych kierunkach mogą skończyć się zakleszczeniem, które Postgres przerwie błędem. Jest to mało prawdopodobne, bo łączy jeden administrator. Można blokować w kolejności `pk`.

## Co sprawdzone, czego nie

- Sprawdzone: `make check` na `ccbd91d`, przegląd całego diffu rdzenia, kontraktu, open-gaps i changelogu, 6 prób własnych na bazie testowej lab.
- Nie sprawdzone: `make check` z pakietem FEBO (brak na lab) i zachowanie pod równoczesnym obciążeniem.
