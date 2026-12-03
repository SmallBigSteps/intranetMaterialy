<!--
opis: Opisy dwóch PR ZAD-351 (wdrożenie i rdzeń), kolejność scalania i wynik sprawdzenia odbioru na dev.
rodzaj: wynik
zadanie: ZAD-351
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-351 Makiety FEBO poza rdzeniem
zmiana: 30.11.2026, ZAD-351 Makiety FEBO poza rdzeniem
status: do akceptacji
slowa: makiety, logtms, optima, wdrożenie, pull request
-->

# ZAD-351 — opisy pull requestów

Kolejność scalania: **najpierw PR 1 (wdrożenie), potem PR 2 (rdzeń)**. CI rdzenia pobiera
najnowszy `main` wdrożenia, więc przed scaleniem PR 1 joby rdzenia z wdrożeniem nie przejdą.
PR 1 jest zgodny wstecz: obecny `main` rdzenia działa z nim bez zmian.

---

## PR 1 — febo-intranet-wdrozenie, gałąź `zad-351-makiety-febo`

Utwórz: https://github.com/feboLogisticGit/febo-intranet-wdrozenie/pull/new/zad-351-makiety-febo

**Tytuł:** ZAD-351: makiety LogTMS i Optima we wdrożeniu FEBO

**Opis:**

Makiety systemów źródłowych FEBO przechodzą z rdzenia do wdrożenia.

- `dev/compose.yml`: usługi `logtms-mock` i `optima-mock` (schematy w `docker/`).
- `dev/seed`, `dev/p6`, `dev/logtms-mock-reset`, `dev/checks`, `dev/ci-services`: rdzeń woła je przez `make seed`, `make p6` i `make check`.
- `dev/checks.json`: nazwy źródeł, moduły łączników i bazy, których pilnują kontrole rdzenia (B3, B6, R9, W5, W14).
- `src/febo_deployment/fixtures/`: generatory danych LogTMS i Optima (nowe `optima.py`, `common.py`).
- `srodowisko.env.example`: zmienne `LOGTMS_*` i `OPTIMA_*` dla test i prod.
- `docs/contract/makiety.contract.md`: interfejs `dev/` między rdzeniem a wdrożeniem.
- README: na prod potrzebna kopia tego repozytorium; `git pull --ff-only` przed `make deploy`.
- Test drzwi LogTMS deklaruje `source:logtms` wprost (przykładowy lokator rdzenia nie nazywa już prawdziwego źródła).

**Jak sprawdzić:** na dev z rdzeniem z PR 2: `make seed` ładuje LogTMS, `make p6` kończy się „P6: PASSED”, testy wdrożenia: 278 zaliczonych, 2 pominięte.

---

## PR 2 — intranet (rdzeń), gałąź `zad-351-makiety-poza-rdzeniem`

Utwórz: https://github.com/SmallBigSteps/intranet/pull/new/zad-351-makiety-poza-rdzeniem

**Tytuł:** ZAD-351: makiety FEBO poza rdzeniem

**Opis:**

Rdzeń nie zawiera makiet LogTMS i Optima ani ich danych. Bez wdrożenia ich nie startuje, nie sprawdza i nie zna ich nazw.

- Makefile: usługi dev z `dev/compose.yml` wdrożenia; `make seed`, `make p6` i reset makiety idą do skryptów wdrożenia. Usunięte `seed-optima` i `logtms-mock-reset`.
- `docker-compose.dev.yml`, `.env.example`, `deploy/`: bez makiet i bez zmiennych `LOGTMS_*` i `OPTIMA_*`.
- Kontrole czytają nazwy źródeł z `dev/checks.json` wdrożenia (`tools/checks/deployment.py`). Usunięte `layer_independence.py`.
- Testy i dane testowe rdzenia używają neutralnych nazw (`source:tms`, `erp`). Usunięte `api/core/fixtures/domain.py`, `logtms.py`, `sql.py`.
- R9 nie sprawdza katalogu `tests/` aplikacji.
- CI, job ścieżek (e2e): stos składany z `dev/compose.yml` wdrożenia, tak jak w Makefile. Bez tego migracja nie dostaje konta LogTMS i kończy się błędem.
- Kontrakty: hooks 2.5, core-sources 2.2, permissions 2.3, fixtures 2.4. Notka: `docs/decisions/makiety-we-wdrozeniu-zad351.decisions.md`.

**Sprawdzenie odbioru (dev, 30.11.2026):**

1. `compose config --services` bez wdrożenia: brak makiet.
2. `git grep -i -E "logtms|optima"` w `api/core`, `tools/`, `docker/`, Makefile, `docker-compose*.yml`, `.env.example` i `deploy/`: zwraca tylko stare migracje (wyjątek opisany w notce).
3. `make check` z wdrożeniem: 2394 zaliczone. Wszystkie pozostałe błędy to usterki sprzed zmiany, odtworzone na `main`: ZAD-355 (testy Płatności a deklaracje źródeł) i ZAD-356 (testy plików Compose w `make test`).
   `make check` bez wdrożenia: 1631 zaliczonych. Nie przechodzą 4 testy ZAD-356 oraz test czasu panelu kolejki (`test_jobs_health`, próg 300 ms). Ten ostatni zachowuje się niestabilnie na dev: w trzech powtórkach przeszedł dwa razy, raz pokazał 325 ms. Zmiana nie dotyka jego kodu, w module kolejki zmieniła tylko komentarz.
4. `make seed` ładuje LogTMS, `make p6` kończy się „P6: PASSED”. Bez wdrożenia `make p6` mówi, że nie ma źródeł do sprawdzenia.

**Po scaleniu:** `make deploy` na dev, potem `make seed` i `make p6`.
