<!--
opis: Tabela wersji składników dev FEBO do porównania z dev Canexpol (canexpol ZAD-030)
rodzaj: wynik
zadanie: ZAD-354
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-354 Środowisko
zmiana: 30.11.2026, ZAD-354 Środowisko
status: do akceptacji
slowa: dev, wersje, składniki, docker, postgresql, canexpol, porównanie
-->
# Wersje składników dev FEBO (30.11.2026)

Pomiar skryptem `wersje-skladnikow.sh` (canexpol ZAD-030) na dev FEBO (dev.febo.redai.pl), w kopii rdzenia,
przy działających kontenerach, polecenie compose domyślne (`docker compose -f docker-compose.dev.yml`). Tylko odczyt.

| Składnik | Wersja |
|---|---|
| Commit rdzenia | 50f20fe 24.11.2026 Merge pull request #294 from SmallBigSteps/zad-340- |
| Gałąź | main |
| Docker / Compose | 29.1.3 / 2.40.3+ds1-0ubuntu1 |
| PostgreSQL | 17.11 |
| pgvector (dostępny / włączony) | 0.8.6 / - |
| Redis | 7.4.10 |
| Python (api) | 3.12.14 |
| Django / DRF / Procrastinate | 5.2.19 / 3.18.3 / 3.12.0 |
| psycopg / gunicorn | 3.3.9 / 27.0.1 |
| nginx | 1.27.5 |
| Node (budowa web) | 22-slim |
| ClamAV | "clamav" |
| Strefa czasu api | UTC |
| Usługi uruchomione | api logtms-mock nginx optima-mock postgres redis worker  |
| Obraz api | febo-intranet-api b02d2a3d805b |
| Obraz logtms-mock | mysql:8.4 b3b90af2a655 |
| Obraz nginx | febo-intranet-nginx a35ff100a06a |
| Obraz optima-mock | mcr.microsoft.com/mssql/server:2022-latest ba4c8329f48f |
| Obraz postgres | pgvector/pgvector:pg17-trixie 724a4041afdb |
| Obraz redis | redis:7-alpine e7723ff73d96 |
| Obraz worker | febo-intranet-worker 0c138575e5cd |

## Odstępstwa

- Dev FEBO stoi na 50f20fe (24.11.2026), bez wystawiania bieżącego main (decyzja PM). Między 50f20fe a main
  nie zmieniły się `docker/`, `docker-compose*.yml` ani zależności api i web, więc składniki są porównywalne.
- ClamAV: wiersz zawiera komunikat błędu, nie wersję. Usługa ma profil `antivirus` i nie jest uruchomiona (obraz w compose: `clamav/clamav:1.4`).
- Działają makiety FEBO (logtms-mock, optima-mock); po ZAD-351 nie będą częścią rdzenia.
