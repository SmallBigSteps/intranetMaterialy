<!--
opis: Zgłoszenie dla projektu intranet2.0: usunięcie makiet LogTMS i Optima z rdzenia SmallBigSteps/intranet i przeniesienie ich do pakietu wdrożenia FEBO.
rodzaj: wynik
zadanie: ZAD-035
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad030RdzenUruchomionyNaDev
zmiana: 02.12.2026, zad030RdzenUruchomionyNaDev
status: do akceptacji
slowa: logtms, optima, makieta, rdzeń, wdrożenie, febo, compose, zgłoszenie
instancja: canexpol
-->
# Makiety FEBO poza rdzeniem

**Zgłasza:** wdrożenie Canexpol (projekt intranet, intranet:ZAD-035), Paweł Mazek
**Stan rdzenia:** `SmallBigSteps/intranet`, `main`, commit `da9dd7a` (30.11.2026)

## Cel

Rdzeń Intranetu nie zawiera makiet systemów źródłowych FEBO (LogTMS i Comarch Optima) ani danych do nich.
Makiety, ich schematy, generatory danych i kontrole przechodzą do pakietu wdrożenia FEBO
(`feboLogisticGit/febo-intranet-wdrozenie`). Rdzeń bez wdrożenia FEBO nie startuje ich, nie sprawdza i nie zna ich nazw.

## Dlaczego

- Decyzja „Intranet jako produkt przenośny” (09.10.2026) mówi: „LOG TMS i Optima przestają być częścią powłoki”.
  Łączniki wyszły do wdrożenia w ZAD-130, makiety i ich otoczenie zostały w rdzeniu.
- Drugie wdrożenie (Canexpol) przy `make up` dostaje kontener `logtms-mock` (MySQL, do 768 MB RAM), choć FEBO go nie dotyczy.
  Canexpol nie używa LogTMS ani Optimy; jego system źródłowy (WAPRO) podepnie własny pakiet wdrożenia.

## Co jest dziś w rdzeniu (do przeniesienia albo usunięcia)

| Obszar | Miejsca |
|---|---|
| Compose dev | usługi `logtms-mock` (startuje bez profilu) i `optima-mock` (profil `sources`), wolumeny `logtms`, `optima` |
| Makiety | `docker/logtms-mock/`, `docker/optima-mock/` (schematy `init.sql`) |
| Makefile | `seed` (część LogTMS), `logtms-mock-reset`, `seed-optima`, `p6` |
| Generatory danych | `api/core/fixtures/logtms.py` (generator LogTMS), `domain.py` (dane Optimy), `sql.py` (`render_optima`), `profiles.py` (wolumeny Optimy), polecenie `seed_dev` (plik `optima.sql`) |
| Atrapy i dane testowe | `api/core/fixtures/stubs.py` (domyślna nazwa `logtms`, zakres `source:logtms`, `source:optima`), `tenants.py` |
| Kontrole | `tools/checks/layer_independence.py` (P6 na kontach makiet), `blocking.py` (`core.logtms`, `core.optima`, migracje na bazach `logtms`/`optima`), `analytical.py` (`INTEGRATION_MODULES`) |
| Model danych | domyślne `source_system="logtms"` w `registries` i `contractors`, wybór `logtms`/`optima` w migracji `registries/0001` |
| Konfiguracja | `.env.example` (sekcje makiet i `LOGTMS_*`, `OPTIMA_DSN`), `deploy/srodowisko.env.example` (`LOGTMS_*`), `docker-compose.srodowisko.yml` (`LOGTMS_*`) |
| CI | usługa `logtms` i kroki ładowania makiety w `ci.yml` i `mutation.yml` |
| Testy | ok. 21 plików `api/tests`, 4 w `tools/tests`, kilka w `web/` używa `logtms`/`optima` jako przykładowych nazw |
| Dokumentacja | `CLAUDE.md`, `START.md`, `00-INDEKS.md`, kontrakty w `docs/contract/` opisujące stan bieżący |

## Zakres

1. Makiety, ich schematy i generatory danych przechodzą do pakietu wdrożenia FEBO.
2. Rdzeń dostaje jeden ogólny sposób, w jaki wdrożenie dokłada swoje usługi dev (np. plik compose w `INTRANET_DEPLOYMENT_DIR`
   dołączany przez Makefile, gdy istnieje) i swoje dane do `make seed`. Rozwiązanie wybiera intranet2.0.
3. Kontrole `blocking` i `analytical` sprawdzają łączniki zarejestrowane przez wdrożenie, a nie nazwy `logtms`/`optima`.
   Test niezależności warstw (P6) na kontach makiet przechodzi do testów wdrożenia FEBO albo działa na łączniku, który wdrożenie zgłasza.
4. Domyślna wartość `source_system="logtms"` znika z modeli nową migracją; istniejących migracji się nie przepisuje.
5. Zmienne `LOGTMS_*` i `OPTIMA_*` przechodzą do przykładowego pliku środowiska wdrożenia FEBO.
6. Testy rdzenia używają neutralnych nazw systemów źródłowych.
7. Kontrakty i `CLAUDE.md` opisują stan po zmianie; historyczne decyzje zostają bez zmian.

## Poza zakresem

- Łączniki LogTMS i Optima (są już we wdrożeniu FEBO od ZAD-130).
- Treść procedur w `apps/standards` (dane aplikacji, nie rdzeń).
- Makieta albo łącznik WAPRO dla Canexpol (pakiet wdrożenia Canexpol).

## Odbiór

1. Bez wdrożenia: `docker compose -f docker-compose.dev.yml config --services` nie pokazuje `logtms-mock` ani `optima-mock`,
   a `make up` nie startuje żadnego kontenera makiety.
2. `git grep -i -E "logtms|optima"` w `api/core`, `tools/`, `docker/`, `Makefile`, `docker-compose*.yml`, `.env.example`
   i `deploy/` nic nie znajduje (albo zwraca tylko wyjątki wypisane w notce zadania z uzasadnieniem).
3. `make check` zielony bez wdrożenia; z wdrożeniem FEBO wynik taki sam jak przed zmianą.
4. Dev FEBO po zmianie: makieta LogTMS (i Optima z profilem) startuje z pakietu wdrożenia, `make seed` ładuje dane, P6 przechodzi.
5. CI zielone w obu zadaniach („Backend” z wdrożeniem FEBO i „Backend without a deployment”).
