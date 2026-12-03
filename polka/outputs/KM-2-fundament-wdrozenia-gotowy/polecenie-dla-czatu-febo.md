<!--
opis: Polecenie dla czatu FEBO ze skryptem, który wypisuje wersje składników dev Intranetu, do porównania dev FEBO z dev Canexpol.
rodzaj: wynik
zadanie: ZAD-030
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad030RdzenUruchomionyNaDev
zmiana: 02.12.2026, zad030RdzenUruchomionyNaDev
status: do akceptacji
instancja: canexpol
-->
Proszę o tabelę wersji składników dev Intranetu do porównania z dev Canexpol (zadanie ZAD-030 w Canexpol). Tylko odczyt, nic nie zmieniaj.
Na maszynie dev FEBO, w katalogu kopii rdzenia SmallBigSteps/intranet, przy działających kontenerach, zapisz poniższy skrypt jako /tmp/wersje-skladnikow.sh i uruchom: bash /tmp/wersje-skladnikow.sh
Jeśli dev FEBO używa innego polecenia compose niż "docker compose -f docker-compose.dev.yml", podaj je w zmiennej COMPOSE.
Odeślij cały wynik (tabelę) bez zmian i dopisz jednym zdaniem, czy coś odbiegało.

```bash
#!/usr/bin/env bash
# opis: Wypisuje wersje składników dev Intranetu (rdzeń SmallBigSteps/intranet) jako wiersze tabeli md,
#       ten sam skrypt na dev Canexpol i dev FEBO, żeby porównać obie strony 1:1. Tylko odczyt.
# zadanie: ZAD-030
# rozmowa: zad030RdzenUruchomionyNaDev
# zmiana: 30.11.2026, Paweł Mazek
# Uruchomienie: w katalogu kopii rdzenia, przy działających kontenerach (make up).
# Gdy dev używa nakładki compose, podaj ją w COMPOSE, np. COMPOSE="docker compose -f a.yml -f b.yml".
C=${COMPOSE:-docker compose -f docker-compose.dev.yml}
w() { printf '| %s | %s |\n' "$1" "$(echo "$2" | tr -d '\r' | head -1)"; }
x() { $C exec -T "$@" 2>&1; }
echo "| Składnik | Wersja |"; echo "|---|---|"
w "Commit rdzenia" "$(git log -1 --format='%h %cd %s' --date=format:%d.%m.%Y | cut -c1-70)"
w "Gałąź" "$(git rev-parse --abbrev-ref HEAD)"
w "Docker / Compose" "$(docker version -f '{{.Server.Version}}') / $(docker compose version --short)"
w "PostgreSQL" "$(x postgres postgres --version | grep -o '[0-9][0-9.]*' | head -1)"
w "pgvector (dostępny / włączony)" "$(x postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -tAc "select coalesce(default_version,chr(45))||chr(32)||chr(47)||chr(32)||coalesce(installed_version,chr(45)) from pg_available_extensions where name=chr(118)||chr(101)||chr(99)||chr(116)||chr(111)||chr(114)"')"
w "Redis" "$(x redis redis-server --version | grep -o 'v=[^ ]*' | cut -c3-)"
w "Python (api)" "$(x api python --version | cut -d' ' -f2)"
w "Django / DRF / Procrastinate" "$(x api python -c 'import importlib.metadata as m;print(" / ".join(m.version(p) for p in ("django","djangorestframework","procrastinate")))')"
w "psycopg / gunicorn" "$(x api python -c 'import importlib.metadata as m;print(" / ".join(m.version(p) for p in ("psycopg","gunicorn")))')"
w "nginx" "$(x nginx nginx -v | grep -o '[0-9][0-9.]*')"
w "Node (budowa web)" "$(grep -m1 -o 'FROM node:[^ ]*' docker/nginx/Dockerfile | cut -d: -f2)"
w "ClamAV" "$(x clamav clamscan --version | cut -d/ -f1 | cut -d' ' -f2)"
w "Strefa czasu api" "$(x api date +%Z)"
w "Usługi uruchomione" "$($C ps --format '{{.Service}}' | sort | tr '\n' ' ')"
$C ps --format '{{.Service}} {{.Image}}' | sort | while read -r s i; do w "Obraz $s" "$i $(docker image inspect -f '{{.Id}}' "$i" | cut -d: -f2 | cut -c1-12)"; done
```
