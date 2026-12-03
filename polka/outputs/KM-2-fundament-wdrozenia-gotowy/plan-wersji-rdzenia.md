<!--
opis: Plan wersji rdzenia Intranet: wersja rdzenia oddzielona od wersji wdrożenia, vX.Y.Z, kryteria i przebieg wydania, lista zmian, wsparcie 30 dni, styk z wdrożeniem Canexpol.
rodzaj: wynik
zadanie: ZAD-025
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad025PlanWersjiRdzenia
zmiana: 03.12.2026, zad025PlanWersjiRdzenia
status: do akceptacji
slowa: wersja, wydanie, tag, rdzeń, changelog, lista zmian, semver, przypięcie, aktualizacja, wycofanie, FEBO, intranet2.0
instancja: canexpol
-->
# Plan wersji rdzenia Intranet

Rdzeń Intranet (`SmallBigSteps/intranet`) jest wspólny dla FEBO i Canexpolu. Na `main` trafia około 130 PR
miesięcznie, a repozytorium nie ma ani jednego tagu. Plan ustala, jak rdzeń dostaje numerowane wydania
i jak wdrożenia świadomie je przyjmują. Wszystkie decyzje podjął Paweł Mazek (PM) 02–03.12.2026.

## 1. Zakres

| W tym planie (strona rdzenia) | Poza planem (strona wdrożenia Canexpol) |
|---|---|
| numeracja, kryteria i przebieg wydania | przypięcie rdzenia w pakiecie: intranetWdrozenieCanexpol ZAD-013 |
| lista zmian (opis PR, `CHANGELOG.md`) | próba aktualizacji i wycofania na dev: intranetWdrozenieCanexpol ZAD-012 |
| wsparcie starszych linii | procedura aktualizacji test i prod: intranetWdrozenieCanexpol ZAD-014 |
| zmiany w rdzeniu potrzebne do oddzielenia wersji | |

Wytyczne dla intranet2.0 (ZAD-026) dostają gotowe polecenie: `prompt-febo-wydania-rdzenia.md`.

## 2. Stan wyjściowy (03.12.2026)

- 0 tagów, brak listy zmian i szablonu opisu PR; `main` ok. 1140 zmian, w listopadzie 324.
- `deploy/wdroz.sh <test|prod> <tag>` buduje z **tagu rdzenia** i bierze najnowszy `main` pakietu wdrożenia
  i aplikacji. Tag rdzenia oznacza więc całe wdrożenie („nowa wersja aplikacji = nowy tag”).
- `.github/workflows/release.yml` reaguje na tagi `v*` i buduje obraz z pakietem **FEBO**
  (`febo-intranet-wdrozenie`). Dla innego wdrożenia nie działa.
- `deploy/wycofaj.sh` wraca do poprzedniego tagu: cofa obrazy, nie cofa bazy.
- Dev Canexpol (lab) stoi na `main` z 01.12.2026 (`000bb2f`), bez pakietu wdrożenia.

## 3. Zasada główna: wersja rdzenia to nie wersja wdrożenia

| Tag | Gdzie | Co oznacza |
|---|---|---|
| `vX.Y.Z` | `SmallBigSteps/intranet` | tylko rdzeń; wspólny dla wszystkich wdrożeń |
| `vX.Y.Z` | repozytorium pakietu wdrożenia (np. `canexpol/intranetWdrozenieCanexpolDev`) | to, co działa u firmy: rdzeń z pliku `rdzen.wersja` + pakiet + aplikacje |

Każde wdrożenie wskazuje swoją wersję rdzenia w pliku `rdzen.wersja` w katalogu głównym repozytorium pakietu:

```
tag=v1.0.0
commit=<pełny skrót commita, 40 znaków>
```

Budowanie sprawdza, że tag rdzenia wskazuje ten commit i leży na `main`; przy niezgodności się zatrzymuje.
Skrypty `deploy/` rdzenia przyjmują od tej zmiany **tag pakietu wdrożenia**, nie tag rdzenia (sekcja 8).

## 4. Numeracja

Numer semantyczny `vX.Y.Z`:

| Część | Rośnie, gdy | Co musi zrobić wdrożenie |
|---|---|---|
| X (główna) | zmiana łamiąca zgodność: nowe obowiązkowe ustawienie, zmiana formatu pakietu lub aplikacji, migracja bez powrotu, usunięta funkcja | przeczytać „Wpływ na wdrożenia” i wykonać instrukcje |
| Y (funkcje) | nowe funkcje zgodne wstecz | nic obowiązkowego |
| Z (poprawki) | same poprawki, bez nowych funkcji | nic |

- Pierwsze wydanie: `v1.0.0`.
- Wyższa część zeruje niższe (`v1.4.2` → `v1.5.0` → `v2.0.0`).
- Wydanie z co najmniej jedną zmianą łamiącą to zawsze X, niezależnie od reszty.
- Tag jest trwały: nie przesuwa się go ani nie usuwa. Błąd w wydaniu naprawia kolejne wydanie Z.

## 5. Kiedy wydanie

Wydania na żądanie, z górnym limitem czasu. Wydanie robi się, gdy zajdzie którekolwiek z poniższych:

| Kryterium | Wydanie | Termin |
|---|---|---|
| poprawka bezpieczeństwa albo błąd blokujący pracę na produkcji któregoś wdrożenia | Z | od razu |
| wdrożenie potrzebuje funkcji scalonej na `main` | Y | gdy ta strona jej potrzebuje |
| na `main` scalono zmianę łamiącą zgodność | X | osobnym wydaniem, bez dokładania innych zmian |
| na `main` leżą niewydane zmiany | Y albo Z | najpóźniej 2 tygodnie od poprzedniego wydania |

- Wydanie robi **strona, która go potrzebuje** (intranet2.0 w portalu FEBO albo projekt intranet w portalu Canexpol).
  Numeracja jest jedna dla obu stron.
- Warunki: tag tylko na commicie z `main` z zielonym `make check`; przed nadaniem numeru pobranie najnowszych
  tagów (`git fetch --tags`), żeby obie strony nie wzięły tego samego numeru; lista zmian domknięta.

## 6. Lista zmian

**Opis PR.** Repozytorium rdzenia dostaje szablon `.github/pull_request_template.md` z układem z zasad PR
Canexpolu (ZAD-027) i rodzajem zmiany. Obowiązuje każdy PR, z obu stron:

```
## Co i dlaczego
## Wpływ na wdrożenia
- Rodzaj: łamiąca / funkcja / poprawka
- Łamie zgodność: tak/nie (<co przestaje działać po staremu>)
- Co musi zrobić wdrożenie: nic / <ustawienie, zmiana pakietu, krok przy aktualizacji>
- Migracja bazy: tak/nie (odwracalna: tak/nie)
- Nowe lub zmienione ustawienia: tak/nie (<nazwy>)
## Przegląd drugiej strony
## make check
## Jak sprawdzić
```

**`CHANGELOG.md`** w katalogu głównym rdzenia, po polsku:

- na górze sekcja **„Niewydane”**: każdy PR dopisuje w niej jedną linię w swojej grupie, z numerem PR;
- jedna sekcja na wydanie: `## v1.2.0 · DD.MM.RRRR`, w trzech grupach:
  „Zmiany łamiące” (każda z instrukcją dla wdrożeń), „Nowe funkcje”, „Poprawki”;
- ta sama treść trafia do opisu wydania na GitHubie (Release).

Konflikty w „Niewydane” przy scalaniu rozwiązuje autor gałęzi, scalając `origin/main` do swojej gałęzi
(tak jak w zasadach PR, ZAD-027).

## 7. Przebieg wydania

| Krok | Co | Kto |
|---|---|---|
| 1 | Sprawdzenie kryterium (sekcja 5) i numeru: rodzaje zmian w „Niewydane” od ostatniego tagu | rozmowa strony, która potrzebuje wydania |
| 2 | Porównanie „Niewydane” z opisami PR scalonymi od ostatniego tagu; brakujące pozycje dopisane | rozmowa |
| 3 | Gałąź `wydanie/vX.Y.Z` od najnowszego `main`: „Niewydane” przeniesione pod numer i datę, pusta sekcja „Niewydane” na nowo; `make check` zielony | rozmowa |
| 4 | Link do PR i gotowy opis (sekcja wydania z listy zmian) | rozmowa podaje Pawłowi |
| 5 | Założenie i scalenie PR | Paweł Mazek |
| 6 | Tag `vX.Y.Z` na commicie scalenia i wysłanie tagu | Paweł Mazek (człowiek) |
| 7 | Release na GitHubie z sekcją listy zmian | Paweł Mazek albo automat po tagu |

Rozmowy nie zakładają PR, nie scalają i **nie wysyłają tagów**: tag `v*` uruchamia automat wydania z akceptacją
produkcyjną.

## 8. Zmiany w rdzeniu potrzebne do oddzielenia wersji

Do zrobienia przez intranet2.0 (polecenie w `prompt-febo-wydania-rdzenia.md`, dwa PR):

**PR 1 — proces wydań:** szablon opisu PR, `CHANGELOG.md` z „Niewydane”, `docs/wydania.md` (ten plan w wersji
dla repozytorium), wpis w `00-INDEKS.md`, zasada dla agentów w `CLAUDE.md` rdzenia (każdy PR wypełnia
„Wpływ na wdrożenia” i dopisuje linię w „Niewydane”).

**PR 2 — skrypty pod tag pakietu wdrożenia:**

- `deploy/wdroz.sh <test|prod> <tag-pakietu>`: przełącza kopię pakietu na tag, czyta `rdzen.wersja`, przełącza
  kopię rdzenia na wskazany tag i sprawdza commit oraz to, że tag leży na `main`; obrazy dostają tag pakietu;
- `deploy/wycofaj.sh` wraca do poprzedniego tagu pakietu (bez zmiany zasady: cofa obrazy, nie bazę);
- `release.yml`: tag rdzenia nie buduje już obrazu z pakietem FEBO; budowanie obrazu firmy przechodzi
  do repozytorium jej pakietu (FEBO: `febo-intranet-wdrozenie` z własnym `rdzen.wersja`);
- `docs/wdrozenie-test-prod.md`: krok 5 („wersja do wdrożenia”) opisuje tag pakietu; „nowa wersja aplikacji
  = nowy tag pakietu”.

PR 2 zmienia ścieżkę produkcyjną FEBO, więc wymaga oceny „bez uwag” od obu stron i wejścia na test FEBO
przed scaleniem kolejnego wydania produkcyjnego.

## 9. Starsze wydania

- Wspierane jest **tylko najnowsze wydanie**. Poprawki trafiają na `main` i wychodzą w kolejnym wydaniu.
- Wyjątek: poprawka bezpieczeństwa albo błąd blokujący produkcję u wdrożenia, które stoi na poprzedniej
  wersji głównej. Wtedy powstaje gałąź `wydanie/X.x` od ostatniego tagu tej linii; poprawka idzie tam i na `main`,
  a z tej gałęzi wychodzi wydanie Z (np. `v1.6.1`).
- Starą linię utrzymujemy **30 dni** od wydania nowej wersji głównej. Potem poprawek do niej już nie ma.

## 10. Styk z wdrożeniem Canexpol

Strona wdrożenia realizuje to w projekcie intranetWdrozenieCanexpol:

| Temat | Zasada | Zadanie |
|---|---|---|
| przypięcie | `rdzen.wersja` w pakiecie; dev na lab też na tej wersji, nie na `main` | ZAD-013 |
| wersja wdrożenia | tag `vX.Y.Z` pakietu; X przy X rdzenia albo zmianie wymagającej działań na serwerze, Y nowy rdzeń, aplikacja albo funkcja pakietu, Z poprawki | ZAD-013 |
| zmiana rdzenia | tylko PR do pakietu z wycinkiem `CHANGELOG.md` między wersjami i wynikiem z dev; scala PM | ZAD-013 |
| kolejność | dev → test → prod; na prod tylko wersja, która przeszła test | ZAD-014 |
| próba | dev na wydaniu N → N+1 → wycofanie do N, protokół | ZAD-012 |
| wycofanie | skrypt cofa obrazy, nie bazę; migracja bez powrotu (zawsze wydanie X) wymaga kopii przed aktualizacją i decyzji człowieka o powrocie z kopii | ZAD-014 |

Do poprawy w ZAD-013: założenie `zalozenia/instalacja-aplikacji-z-osobnego-repozytorium.md` (półka wdrożenia)
mówi „zawsze najnowszy `main` (…) tak jak powłoki”; po tym planie dotyczy to tylko aplikacji, nie rdzenia.

## 11. Ryzyka i otwarte sprawy

- **Zgoda FEBO na PR 2.** Zmienia skrypty i automat, z których FEBO wdraża test i prod. Bez niego tag rdzenia
  dalej oznacza całe wdrożenie, a numeracja się miesza. Decyzja po stronie intranet2.0.
- **Pierwsze wydanie `v1.0.0`:** po scaleniu PR 1, na ówczesnym `main`. Do tego czasu dev Canexpol zostaje na obecnym commicie.
- **Pilnowanie limitu 2 tygodni:** dziś ręcznie (PM). Gdy wydania zaczną się spóźniać, warto dodać kontrolę
  daty ostatniego tagu w porannym przeglądzie projektu.
