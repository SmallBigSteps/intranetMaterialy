<!--
opis: Protokół uruchomienia rdzenia Intranetu na dev Canexpol (lab): składniki, make check, logowanie, zasoby, porównanie wersji z dev FEBO.
rodzaj: wynik
zadanie: ZAD-030
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad030RdzenUruchomionyNaDev
zmiana: 01.12.2026, zad030RdzenUruchomionyNaDev
status: zaakceptowany
slowa: rdzeń, intranet, dev, docker compose, make check, wersje, febo, lab, protokół
-->
# Rdzeń Intranetu uruchomiony na dev Canexpol

**Data:** 30.11.2026 · **Maszyna:** lab (canexpol-lab, 4 vCPU, 8 GB RAM, 80 GB) · **Rdzeń:** `SmallBigSteps/intranet`, `main`, commit `000bb2f` (01.12.2026; uruchomienie 30.11 na `da9dd7a`)

## Wynik w skrócie

| Kryterium odbioru | Stan |
|---|---|
| Zestaw jak dev FEBO (`docker-compose.dev.yml`, `make install/up`) | spełnione |
| Makiety LogTMS i Optima wyłączone | spełnione: od 01.12 rdzeń ich nie ma (intranet2.0 ZAD-351, zgłoszenie ZAD-035) |
| Makieta WAPRO | poza zadaniem, intranetwdrozeniecanexpol:ZAD-008 |
| `make check` zielony | przyjęte 01.12 z jednym znanym wyjątkiem: 4 testy padają przez usterkę rdzenia (ZAD-036) |
| Tabela wersji porównana z dev FEBO | spełnione: zgodne poza poprawkami z ruchomych tagów i celowymi różnicami |
| Pakiet wdrożenia Canexpol | brak; powłoka startuje bez aplikacji (zgodnie z opisem zadania) |

## Co działa

- Kontenery projektu `canexpol-intranet`: postgres, redis, api, worker (Procrastinate), nginx, clamav w stanie healthy, migracje zakończone.
- Adres tylko lokalny na lab: `http://127.0.0.1:8080`, bez wystawienia na zewnątrz. `/healthz` 200, `/` 200, API pod `/api/v1/`.
- Logowanie: konto testowe `test-zad030@canexpol.redai.pl` („TEST ZAD-030 dev”) z rolą `shell.admin_tech`. Logowanie 200, `/api/v1/accounts/me/` 200, błędne hasło 403.
  Hasło nie jest zapisane. Gdy będzie potrzebne, ustawia się je na nowo w kontenerze api. Rdzeń nie usuwa kont, więc konto znika dopiero z bazą dev.
- Administrator techniczny z migracji rdzenia (`pawel.mazek@smallbigsteps.pl`) istnieje w stanie „zaproszony”. Poczta dev idzie na konsolę, nic nie wychodzi na zewnątrz.
- 8 aplikacji lab (porty 8001–8008) i app1 na :80 odpowiadają tak samo jak przed Dockerem.
- Strefa czasu kontenerów: Europe/Warsaw (punkt z protokołu ZAD-029).

## Jak to jest złożone

| Element | Miejsce na lab | Po co |
|---|---|---|
| Kopia rdzenia | `/srv/intranet-dev/rdzen` (gałąź `dev-canexpol` = `main` da9dd7a) | kod bez zmian |
| Nakładka compose | `/srv/intranet-dev/canexpol/compose.canexpol.yml` | nazwa projektu `canexpol-intranet`, TZ |
| `GNUmakefile` | w katalogu rdzenia, wyłączony z gita | zwykłe `make up/check` bierze nakładkę |
| `.env` | w katalogu rdzenia, prawa 600 | z `make env` + ustawienia dev Canexpol, puste `INTRANET_DEPLOYMENT_DIR` |
| Logi | `/srv/intranet-dev/canexpol/*.log` | install, up, check |

Od `000bb2f` makiety LogTMS i Optima przeszły do pakietu wdrożenia FEBO; rdzeń bez wdrożenia ich nie zna i nakładka nie musi ich wyłączać. `COMPOSE_PROFILES=antivirus` włącza ClamAV.

## make check

- Czas: `make install` 1 min 29 s, `make up` 4 min 15 s, `make check` 8 min 56 s.
- Lint i typy: bez błędów. Testy api: 1640 przeszło, 1 pominięty, 4 nieudane. Pokrycie 90,02% (próg 80%).
- Te 4 testy czytają pliki z korzenia repozytorium (`docker-compose.dev.yml`, `docker-compose.srodowisko.yml`, `api/config/settings/prod.py`).
  `make test` montuje do kontenera tylko `api` i `docs`, więc w kontenerze ich nie ma. W CI pytest działa na runnerze i przechodzi.
  Sprawdzone: z zamontowanym całym repozytorium te same testy przechodzą (30 z 30 w obu plikach).
- Usterka dotyczy każdego dev, także FEBO. Zgłoszenie: **ZAD-036** (KM-4). Środowisko Canexpol nie wymaga poprawki.

## Zasoby lab (rdzeń + 8 aplikacji)

| Pomiar | Wartość |
|---|---|
| RAM używany (bez pamięci podręcznej) | ok. 2,1 GB z 8 GB, dostępne ok. 6 GB |
| Kontenery rdzenia | ok. 1,3 GB, w tym ClamAV 0,95 GB |
| Swap / zabite procesy (OOM) | 0 / 0 |
| Dysk | 12 GB z 80 GB; obrazy 2,4 GB, pamięć budowania 3 GB (1,9 GB do odzyskania) |
| CPU | obciążenie 0,5–1,5 na 4 rdzeniach |

Zasoby wystarczają. Prośba do redAi o więcej nie jest potrzebna.

## Wersje: Canexpol i dev FEBO

Obie strony z tego samego skryptu `wersje-skladnikow.sh` (tylko odczyt).

| Składnik | Canexpol (lab) | FEBO (dev) | Zgodne |
|---|---|---|---|
| Commit rdzenia | da9dd7a 30.11.2026 Merge pull request #300 from SmallBigSteps/zad-346- | 50f20fe 24.11.2026 (#294) | nie: FEBO 24 commity wstecz, bez zmian w plikach Docker, compose i zależności |
| Gałąź | dev-canexpol | main | tak (nasza = main) |
| Docker / Compose | 29.10.1 / 5.8.1 | 29.1.3 / 2.40.3 (pakiet Ubuntu) | nie: bez wpływu na rdzeń |
| PostgreSQL | 17.12 | 17.11 | poprawka: ruchomy tag obrazu |
| pgvector (dostępny / włączony) | 0.8.7 / - | 0.8.6 / - | poprawka: ruchomy tag obrazu |
| Redis | 7.4.12 | 7.4.10 | poprawka: ruchomy tag obrazu |
| Python (api) | 3.12.16 | 3.12.14 | poprawka: obraz bazowy z innego dnia |
| Django / DRF / Procrastinate | 5.2.19 / 3.18.3 / 3.12.0 | 5.2.19 / 3.18.3 / 3.12.0 | tak |
| psycopg / gunicorn | 3.3.9 / 27.0.1 | 3.3.9 / 27.0.1 | tak |
| nginx | 1.27.5 | 1.27.5 | tak |
| Node (budowa web) | 22-slim | 22-slim | tak |
| ClamAV | 1.4.7 | nie działa | nie: FEBO bez profilu antivirus |
| Strefa czasu api | CET | UTC | nie: Canexpol ustawia Europe/Warsaw |
| Usługi uruchomione | api clamav nginx postgres redis worker | api logtms-mock nginx optima-mock postgres redis worker | nie: celowo (makiety FEBO, ClamAV) |
| Obraz api | canexpol-intranet-api fd8a63590efd | febo-intranet-api b02d2a3d805b | budowany lokalnie |
| Obraz clamav | clamav/clamav:1.4 55e069d518bf | brak | nie: ClamAV wyłączony w FEBO |
| Obraz nginx | canexpol-intranet-nginx f1fd36dcd60a | febo-intranet-nginx a35ff100a06a | budowany lokalnie |
| Obraz logtms-mock | – | mysql:8.4 b3b90af2a655 | celowo tylko FEBO |
| Obraz optima-mock | – | mssql/server:2022-latest ba4c8329f48f | celowo tylko FEBO |
| Obraz postgres | pgvector/pgvector:pg17-trixie 89947206f52e | pgvector/pgvector:pg17-trixie 724a4041afdb | nie: ten sam tag, inne pobranie |
| Obraz redis | redis:7-alpine 7f7d30b7fdd0 | redis:7-alpine e7723ff73d96 | nie: ten sam tag, inne pobranie |
| Obraz worker | canexpol-intranet-worker d9b0a7875cc7 | febo-intranet-worker 0c138575e5cd | budowany lokalnie |

Wynik dev FEBO: 30.11.2026, z czatu dev FEBO, ten sam skrypt.

**Różnice:**
- Warstwa aplikacji jest zgodna: Django, DRF, Procrastinate, psycopg, gunicorn, nginx i Node w tych samych wersjach.
- PostgreSQL, pgvector, Redis i Python różnią się tylko numerem poprawki. Rdzeń używa ruchomych tagów obrazów (`pg17-trixie`, `7-alpine`, `3.12-slim`), więc każda maszyna dostaje wersję z dnia pobrania. Główne wersje są te same.
- FEBO stoi 24 commity za `main` (50f20fe z 24.11). Między nimi nie zmieniły się pliki Docker, compose, `Makefile`, `.env.example`, `api/pyproject.toml` ani `web/package*.json`.
- Celowe różnice Canexpolu: bez makiet LogTMS i Optima, z ClamAV i ze strefą Europe/Warsaw.
- Wersja Compose na FEBO (2.40 z pakietu Ubuntu) i na lab (5.8) nie wpływa na wynik.

## Aktualizacja 01.12.2026

- Rdzeń przeniesiony z `da9dd7a` na `000bb2f` (m.in. ZAD-351 „makiety FEBO poza rdzeniem”). Kopia stanu sprzed zmiany (nakładka, `.env`, zrzut bazy dev): `~/kopie/20261201-przed-zad351` na lab.
- Z `.env` usunięte hasło makiety Optima, z nakładki wyłączanie LogTMS. Migracje nowej wersji przeszły, usługi healthy, `/healthz` 200.
- `make check` na `000bb2f` (7 min 11 s): lint i typy bez błędów, 1632 testy przeszły, 1 pominięty, pokrycie 92,80%. Nie przeszły te same 4 testy co 30.11 (ZAD-036), innych błędów nie ma.

## Otwarte

- Nakładka compose i `GNUmakefile` leżą tylko na lab. Przeniesienie do repozytorium wdrożenia Canexpol: ZAD-009 projektu 86 (KM-3); nakładka staje się `dev/compose.yml` pakietu wdrożenia, który Makefile rdzenia dołącza sam, a `GNUmakefile` znika.
- `make check` będzie w pełni zielony po ZAD-036 (przekazuje Paweł Mazek do intranet2.0).
