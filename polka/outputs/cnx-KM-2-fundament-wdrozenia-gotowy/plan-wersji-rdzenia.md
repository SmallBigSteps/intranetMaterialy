<!--
opis: Plan wersji rdzenia dopasowany do wprowadzenia w rdzeniu (intranet2.0 ZAD-368): tag pakietu vRRRR-MM-DD.n, changelog/, przebieg z docs/wydania.md, v1.0.0 do nadania.
rodzaj: wynik
zadanie: ZAD-025
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad025PlanWersjiRdzenia
zmiana: 04.12.2026, zad025PlanWersjiRdzenia
status: do akceptacji
slowa: wersja, wydanie, tag, tag pakietu, rdzeń, changelog, rdzen.wersja, lista zmian, semver, przypięcie, aktualizacja, wycofanie, FEBO, intranet2.0
instancja: canexpol
-->
# Plan wersji rdzenia Intranet

Rdzeń Intranet (`SmallBigSteps/intranet`) jest wspólny dla FEBO i Canexpolu. Na `main` trafia około 130 PR
miesięcznie, a repozytorium nie ma ani jednego tagu. Plan ustala, jak rdzeń dostaje numerowane wydania
i jak wdrożenia świadomie je przyjmują. Wszystkie decyzje podjął Paweł Mazek (PM) 02–03.12.2026.

**Stan na 04.12.2026:** plan jest wprowadzony do rdzenia (intranet2.0 ZAD-368, PR #315 i #316, scalone 03.12.2026).
Obowiązujący opis procesu leży w repozytorium: `docs/wydania.md` (wersja 1.1). Przy wprowadzaniu PM zmienił dwie rzeczy
i ten plan jest do nich dopasowany: tag pakietu ma postać `vRRRR-MM-DD.n` (sekcja 3), a niewydane zmiany leżą
jako osobne pliki w katalogu `changelog/` zamiast sekcji „Niewydane” (sekcja 6). Przy rozbieżności rozstrzyga `docs/wydania.md`.

## 1. Zakres

| W tym planie (strona rdzenia) | Poza planem (strona wdrożenia Canexpol) |
|---|---|
| numeracja, kryteria i przebieg wydania | przypięcie rdzenia w pakiecie: intranetWdrozenieCanexpol ZAD-013 |
| lista zmian (opis PR, `CHANGELOG.md`) | próba aktualizacji i wycofania na dev: intranetWdrozenieCanexpol ZAD-012 |
| wsparcie starszych linii | procedura aktualizacji test i prod: intranetWdrozenieCanexpol ZAD-014 |
| zmiany w rdzeniu potrzebne do oddzielenia wersji | |

Wytyczne dla intranet2.0 (ZAD-026) dostały polecenie `prompt-febo-wydania-rdzenia.md`; intranet2.0 wykonało je w ZAD-368 (sekcja 8).

## 2. Stan wyjściowy (03.12.2026)

- 0 tagów, brak listy zmian i szablonu opisu PR; `main` ok. 1140 zmian, w listopadzie 324.
- `deploy/wdroz.sh <test|prod> <tag>` buduje z **tagu rdzenia** i bierze najnowszy `main` pakietu wdrożenia
  i aplikacji. Tag rdzenia oznacza więc całe wdrożenie („nowa wersja aplikacji = nowy tag”).
- `.github/workflows/release.yml` reaguje na tagi `v*` i buduje obraz z pakietem **FEBO**
  (`febo-intranet-wdrozenie`). Dla innego wdrożenia nie działa.
- `deploy/wycofaj.sh` wraca do poprzedniego tagu: cofa obrazy, nie cofa bazy.
- Dev Canexpol (lab) stoi na `main` z 01.12.2026 (`000bb2f`), bez pakietu wdrożenia.

Po wprowadzeniu (04.12.2026): szablon opisu PR, `CHANGELOG.md`, katalog `changelog/`, `docs/wydania.md` i skrypty
pod tag pakietu są na `main` (`b6ffd49`). Tagów rdzenia nadal 0: pierwsze wydanie `v1.0.0` czeka (sekcja 11).

## 3. Zasada główna: wersja rdzenia to nie wersja wdrożenia

| Tag | Gdzie | Co oznacza |
|---|---|---|
| `vX.Y.Z` | `SmallBigSteps/intranet` | tylko rdzeń; wspólny dla wszystkich wdrożeń |
| `vRRRR-MM-DD.n` | repozytorium pakietu wdrożenia (np. `canexpol/intranetWdrozenieCanexpolDev`) | to, co działa u firmy: rdzeń z pliku `rdzen.wersja` + pakiet + aplikacje; np. `v2026-12-03.1`, drugi tego dnia `.2` |

Każde wdrożenie wskazuje swoją wersję rdzenia w pliku `rdzen.wersja` w katalogu głównym repozytorium pakietu:

```
tag=v1.0.0
commit=<pełny skrót commita, 40 znaków>
```

Inny kształt tagu pakietu niż `vX.Y.Z` sprawia, że nie da się go pomylić z tagiem rdzenia.
`deploy/wdroz.sh <env> <tag pakietu>` stawia pakiet na tagu (tag musi leżeć na `main` repozytorium wdrożenia),
czyta `rdzen.wersja`, sprawdza, że tag rdzenia wskazuje ten commit i leży na `main` albo na gałęzi `wydanie/X.x`,
i dopiero wtedy buduje; przy niezgodności się zatrzymuje. Tag pakietu jest też tagiem obrazów. Środowisko bez pakietu
(czysta powłoka) wdraża się tagiem rdzenia. Aplikacje z osobnych repozytoriów nadal przychodzą z najnowszego `main`;
pakiet przypina tylko rdzeń.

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

**Niewydane zmiany:** każdy PR dodaje jeden plik `changelog/<gałąź>.md` (`/` w nazwie gałęzi zamienione na `-`):
linia `rodzaj: łamiąca|funkcja|poprawka`, jedno zdanie z zadaniem (`canexpol ZAD-xxx`), a przy zmianie łamiącej linia
`wdrożenie:` z tym, co musi zrobić wdrożenie. Numeru PR się nie wpisuje (dopisuje go rozmowa wydania). Format: `changelog/README.md`.

**`CHANGELOG.md`** w katalogu głównym rdzenia, po polsku:

- jedna sekcja na wydanie: `## v1.2.0 · DD.MM.RRRR`, w trzech grupach:
  „Zmiany łamiące” (każda z instrukcją dla wdrożeń), „Nowe funkcje”, „Poprawki”;
- ta sama treść trafia do opisu wydania na GitHubie (Release).

Osobny plik na PR zamiast wspólnej sekcji „Niewydane” (zmiana PM z 03.12.2026): równoległe PR nie mają konfliktu
w jednym miejscu pliku, a numeru PR nie trzeba znać w chwili pisania. CI na razie nie sprawdza ani sekcji „Wpływ
na wdrożenia”, ani pliku w `changelog/`; pilnuje ich przegląd PR i rozmowa wydania.

## 7. Przebieg wydania

| Krok | Co | Kto |
|---|---|---|
| 1 | Kryterium (sekcja 5), `git fetch --tags` i numer z rodzajów w `changelog/` (łamiąca → X, funkcja → Y, inaczej Z) | rozmowa strony, która potrzebuje wydania |
| 2 | Gałąź `wydanie/vX.Y.Z` od `main`: pliki z `changelog/` złożone w sekcję `## vX.Y.Z — DD.MM.RRRR` w `CHANGELOG.md`, numery PR dopisane, przeniesione pliki usunięte | rozmowa |
| 3 | Porównanie sekcji z PR scalonymi od ostatniego tagu; brakujące lub niezgodne pozycje poprawione | rozmowa |
| 4 | `make check` zielony, gałąź wysłana, link do PR i gotowy opis | rozmowa podaje Pawłowi |
| 5 | Założenie i scalenie PR wydania | Paweł Mazek |
| 6 | Tag `vX.Y.Z` na commicie scalenia w `main`; Release z sekcji `CHANGELOG.md` zakłada `release.yml` (bez sekcji zatrzymuje się z nazwaną przyczyną) | człowiek |
| 7 | Każde wdrożenie u siebie: nowy `rdzen.wersja`, zmiany łamiące według instrukcji, nowy tag pakietu, `deploy/wdroz.sh test <tag pakietu>` | wdrożenia |

Rozmowy nie zakładają PR, nie scalają i **nie wysyłają tagów**. Tag rdzenia nie buduje już obrazu żadnej firmy.

## 8. Zmiany w rdzeniu (zrobione 03.12.2026)

Wprowadziło je intranet2.0 w ZAD-368 według polecenia `prompt-febo-wydania-rdzenia.md`:

| PR | Co weszło |
|---|---|
| #315 proces wydań | szablon opisu PR, `CHANGELOG.md`, katalog `changelog/` z opisem formatu, `docs/wydania.md`, wpis w `00-INDEKS.md`, zasada dla agentów w `CLAUDE.md` rdzenia |
| #316 tag pakietu | `deploy/wdroz.sh` i `wycofaj.sh` na tagu pakietu z odczytem `rdzen.wersja`; zapis wersji podaje też rdzeń; `release.yml` zakłada Release rdzenia i nie buduje obrazu firmy; instrukcje wdrożenia i testy skryptów (`tools/tests/test_deploy_versions.py`) |

Zostało po stronie każdej firmy: plik `rdzen.wersja` i pierwszy tag pakietu w jej repozytorium wdrożenia oraz, jeśli
firma chce, automat budujący obraz po tagu pakietu (do tego czasu obraz buduje `deploy/wdroz.sh test`).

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
| wersja wdrożenia | tag pakietu `vRRRR-MM-DD.n`; każda nowa wersja u firmy (nowy rdzeń, aplikacja albo zmiana pakietu) to nowy tag | ZAD-013 |
| zmiana rdzenia | tylko PR do pakietu z wycinkiem `CHANGELOG.md` między wersjami i wynikiem z dev; scala PM | ZAD-013 |
| kolejność | dev → test → prod; na prod tylko wersja, która przeszła test | ZAD-014 |
| próba | dev na wydaniu N → N+1 → wycofanie do N, protokół | ZAD-012 |
| wycofanie | skrypt cofa obrazy, nie bazę; migracja bez powrotu (zawsze wydanie X) wymaga kopii przed aktualizacją i decyzji człowieka o powrocie z kopii | ZAD-014 |

Do poprawy w ZAD-013: założenie `zalozenia/instalacja-aplikacji-z-osobnego-repozytorium.md` (półka wdrożenia)
mówi „zawsze najnowszy `main` (…) tak jak powłoki”; po tym planie dotyczy to tylko aplikacji, nie rdzenia.

## 11. Ryzyka i otwarte sprawy

- **Pierwsze wydanie `v1.0.0`:** PR #315 jest scalony, więc wydanie można przygotować już teraz (przebieg z sekcji 7,
  jedno zdanie „Pierwsze wydanie: stan rdzenia na <data>”). Do tego czasu dev Canexpol zostaje na obecnym commicie,
  a ZAD-013 nie ma czego wpisać do `rdzen.wersja`.
- **Kontrola w CI:** sekcji „Wpływ na wdrożenia” i pliku w `changelog/` nikt automatycznie nie sprawdza. Brakujące
  pozycje wyłapie dopiero rozmowa wydania (krok 3). Kontrolę w CI można dodać osobnym PR, gdy proces się ułoży.
- **Pilnowanie limitu 2 tygodni:** dziś ręcznie (PM). Gdy wydania zaczną się spóźniać, warto dodać kontrolę
  daty ostatniego tagu w porannym przeglądzie projektu.
