<!--
opis: Weryfikacja ZAD-036: usterka make test naprawiona w rdzeniu (intranet2.0 ZAD-356, main 62de582), testy zielone na dev Canexpol.
rodzaj: wynik
zadanie: ZAD-036
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad036MakeTestBezPlikow
zmiana: 01.12.2026, zad036MakeTestBezPlikow
status: do akceptacji
slowa: make test, make check, rdzeń, testy, REPO_ROOT, /repo, ZAD-356, dev, lab
-->
# ZAD-036: make test bez plików korzenia — weryfikacja

## Wynik

Usterka jest usunięta w rdzeniu. Poprawka weszła jako **ZAD-356 intranet2.0**: commit `0eca01e`,
PR #304 scalony 01.12.2026 o 11:52, `main` = `62de582`. Własny PR Canexpolu nie był potrzebny.

## Co zmienił rdzeń

- `make test` montuje do kontenera tylko do odczytu pod `/repo` pliki z korzenia: `docker-compose.dev.yml`,
  `docker-compose.srodowisko.yml` i `deploy/` (tak samo jak `docs/` pod `/docs`).
- Nowy `api/tests/repository_kit.py` szuka pliku obok `api/`, a potem w `/repo`. Brak pliku kończy test
  błędem z powodem, a nie pominięciem.
- `prod.py` jest czytany względem `api/`, bez montowania.
- Zmiana odpowiada wariantowi uzgodnionemu w ZAD-036 (montowanie tylko do odczytu, jedno miejsce wyznaczania
  korzenia, CI bez zmian). Różnica: zamiast zmiennej `REPO_ROOT` stała ścieżka `/repo`.

## Sprawdzenie na dev Canexpol (lab, 01.12.2026)

Kod `main` 62de582 w osobnej kopii, obraz api dev Canexpol, polecenie testów jak w `make test`, bez pakietu wdrożenia.
Środowisko dev (`/srv/intranet-dev/rdzen`, 000bb2f) nie było zmieniane.

| Sprawdzenie | Wynik |
|---|---|
| 4 testy z ZAD-036 (oba pliki w całości) | 33 z 33 przeszły |
| Cała część api (`pytest` z pokryciem) | 1636 przeszło, 1 pominięty, 0 nieudanych |
| Pokrycie | 92,81% (próg 80%) |

Nie uruchamiano w tej próbie: lint, typy, testy web i `tools`. Zmiana rdzenia ich nie dotyczy (tylko `Makefile`
i `api/tests`). Pełny `make check` przejdzie razem z aktualizacją dev do nowego wydania (ZAD-031).

## Do wiadomości

- Usterka dotyczyła także dev FEBO; poprawka jest w rdzeniu, więc obejmuje oba wdrożenia.
- Decyzja PM z 01.12.2026: zmiany rdzenia z wdrożenia Canexpol idą odtąd jako PR do `SmallBigSteps/intranet`
  (gałąź wysyła rozmowa z portalu, PR zakłada, akceptuje i scala Paweł Mazek). Zmiana instrukcji projektu czeka
  w skrzynce zmian.
