<!--
opis: Test commitów 9f292b5, e561800, b7e6ed0: BR-COC-025, historia Firm, wspólny opis API i CI, scalenie, make check; werdykt gotowe do PR, drobny D1 do decyzji PM
rodzaj: wynik
zadanie: ZAD-096
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 18.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, companies, PR-B1, BR-COC-025, everyone_sees_all, opis API, schema, CI, FEBO, rdzeń, b7e6ed0
instancja: canexpol
-->

# Test zmian rdzenia, historii i opisu API (b7e6ed0)

Zlecenie Z-207 · ZAD-096 (część ZAD-074) · Tester · 18.12.2026 · wejścia: raport `05-rdzen-historia-opis-API.md`, wcześniejsze `02` i `04`

## Werdykt: gotowe do PR

- **Rdzeń:** bez błędów.
  - Ochrona BR-COC-025 działa we wszystkich wariantach. Testy programisty łapią każde z 4 celowych zepsuć.
  - Istniejące manifesty przechodzą bez zmian.
- **Opis API:**
  - `make schema` odtwarza pliki z commita bajt w bajt;
  - diff wobec `origin/main` nie usuwa ani jednej linii;
  - kontrole i ratchet zielone.
- **Scalenie z main:** niczego nie zgubiło.
- **`make check` bez Firm:** zielony.
- **Jeden drobny rozjazd w Firmach (D1)**, bez wpływu na rdzeń:
  - pracownik nie widzi w historii usunięcia ani przywrócenia firmy, admin je widzi;
  - proponuję wpisać to do „Znanych ograniczeń” opisu PR, obok kosza (ZAD-094);
  - poprawka przed PR nie jest potrzebna, chyba że PM zdecyduje inaczej.
- **Wdrożenie bez `companies` w `apps.json` (FEBO):**
  - nowe pole manifestu jest opcjonalne;
  - odmowa roli „wszyscy widzą wszystko” bez decyzji działa jak dotąd, z tym samym początkiem komunikatu;
  - inne zadania CI dalej używają wdrożenia FEBO.

## Jak testowałem

- **Kopia `zad074` w portalu:** tylko odczyt (`git diff`, `git show`, `git archive`, ratchet przez `git show`). Bez `git fetch`, `git status` czysty, HEAD = b7e6ed0.
- **Kopia testera na lab `~/pr/zad074-test`:**
  - odświeżona z `git archive b7e6ed0`, drzewo `10cb1ea…` identyczne z b7e6ed0;
  - projekt Compose `cnx-zad074t`;
  - dwa pakiety wdrożenia Canexpolu: z `companies` i bez.
- **Pliki tymczasowe testera:** 2 pliki testów i próby na czerwono. Po teście usunięte, `git status` czysty.
- **Sprzątanie:** kontenery, wolumeny i obraz `cnx-zad074t` usunięte. Sprawdzone: 0 sztuk każdego.
- **Logi na lab:** `t-check96-bez.log`, `t96-coc-bez.log`, `t96-coc-z.log`, `t96-tools-*.log`, `t96-czerwono.log`, `t96-schema.log`.

| Przebieg | Bez Firm | Z Firmami |
|---|---|---|
| `make check` (pełny) | **zielony**: pytest 2412 passed / 6 skipped, pokrycie rdzenia 93%, vitest 1292/1292, tools 317, 18 min | nie powtarzałem (zlecenie: jeden wariant) |
| `test_coc.py` + testy testera BR-COC-025 | 31 passed | w jednym przebiegu z Firmami: 106 passed |
| `apps/companies` (73 programisty + 2 testera) | n/d | w tym 106 |
| `tools/tests` | 317 passed | 317 passed |

Różnica wobec 2406 u programisty (bez Firm) wynika ze środowiska. Pakiet Canexpolu na lab ma jeszcze lokatorów `controlling` i `paletyzacja`, a ich testy wchodzą do przebiegu.

## 1. Ochrona rdzenia BR-COC-025

Kod: `manifests._everyone_sees_all` sprawdza manifest, a `registry._everyone_sees_all` pisze ślad uprawnień.

| Przypadek | Oczekiwane | Wynik | Test |
|---|---|---|---|
| `auto_grant` + `all`, bez decyzji | odmowa | odmowa, komunikat „to rozstrzyga człowiek…” + nazwa pola | programisty `no-decision` |
| decyzja z pustymi częściami (`""`, `" "`, `"\t"`) | odmowa z listą braków | „nie mówi: kto zdecydował, gdzie decyzja jest zapisana, dlaczego”; rola nie trafia do rejestru, brak wpisu | programisty + t01 |
| decyzja przy roli nie-szerokiej: `auto_grant` + `own` / `department` / pusty zakres, bez `auto_grant` + `all` / `own` | odmowa | odmowa we wszystkich 5 wariantach („decyzja bez potrzeby…”) | programisty (2) + t02 (5) |
| role nie-szerokie bez decyzji | rejestracja bez zmian | rejestrują się, brak wpisu | t03 (4 warianty) |
| z decyzją, 3 starty | rejestracja, 1 wpis | 1 wpis `role_everyone_sees_all`, kategoria PERMISSIONS, kontekst kto/gdzie/dlaczego | programisty |
| poszerzenie z `own` na `all` | 1 wpis ze stanem „przed” | `data_scope: own → all`, kolejne starty bez wpisu | t04 |
| zwężenie do `own`, potem znów `all` | drugi wpis | 2 wpisy | t06 |
| zmiana treści decyzji przy roli już szerokiej | (brak w specyfikacji) | **brak nowego wpisu** | t05, uwaga F2 |
| usunięcie decyzji przy kolejnym wdrożeniu | odmowa | manifest odrzucony, aplikacja zablokowana; **wiersz roli w rejestrze zostaje `auto_grant` + `all`** | t07, uwaga F3 |
| `None` w polu decyzji (wbrew typowi) | (typ to `str`) | przechodzi, bo `str(None)` = „None” | t08, uwaga F5 |

**Istniejące aplikacje:**
- Manifesty `directory`, `standards`, `companies` (i lokatorów `controlling`, `paletyzacja`) przechodzą regułę bez uwag. Szeroką rolę ma tylko `companies.user`.
- Pełne `problems()`: puste dla aplikacji z repozytorium.
- Lokatorzy mają „brakuje adresu właściciela procesu”. To dotychczasowy stan pakietu testowego (adres podaje wdrożenie), niezwiązany z PR.

**Manifest FEBO:**
- Wdrożenia FEBO nie ma na lab (prywatne repozytorium), więc oceniłem je z kodu.
- Pole `everyone_sees_all` ma domyślnie `None`, a dla roli bez `auto_grant` + `all` funkcja zwraca pustą listę. Manifest FEBO bez tego pola daje więc ten sam wynik co przed zmianą.
- Rola szeroka bez decyzji była odrzucana i nadal jest odrzucana.

### Na czerwono

Każde zepsucie w kopii testowej, potem `git checkout -- api`, `git status` czysty.

| Zepsucie | Padają testy programisty | Padają testy testera |
|---|---|---|
| M1: bez sprawdzenia brakujących części decyzji | `…named_decision[decision-without-a-place-and-a-reason]` | t01 |
| M2: bez odmowy decyzji przy roli nie-szerokiej | `[own-scope]`, `[not-for-all]` | t02 ×5 |
| M3: wpis przy każdym starcie (bez porównania z „przed”) | `…lands_in_the_permissions_trail` | t04, t05 |
| M4: bez odmowy roli szerokiej bez decyzji | `[no-decision]` | t07 |

Wszystkie 4 warunki pilnują testy programisty. Moje testy nie wykryły niczego, czego tamte by nie złapały.

## 2. Historia Firm (decyzja P4)

- **Pracownik bez zmian w firmie widzi to samo co admin.** Test programisty `test_br_fir_025` (kolega, który nic nie zmieniał) i mój h01 dają tę samą listę zdarzeń co admin, łącznie ze zmianami innej osoby.
- **Bez dostępu do Firm nie ma historii:**
  - konto z odebraną rolą `companies.user`: **403**;
  - bez logowania: **403**.

**D1 (drobny, Firmy, nie rdzeń): pracownik nie widzi w historii kosza.**

Kroki (h02):
1. Pracownik dodaje firmę i dokument.
2. Admin usuwa firmę i ją przywraca.
3. Historię otwierają admin i drugi pracownik.

| Kto czyta | Zdarzenia w historii |
|---|---|
| admin | `object_restored`, `object_deleted`, `document_added`, `company_added` |
| pracownik | `document_added`, `company_added` |

- **Oczekiwane** (P4, „każdy pracownik widzi całą historię firmy”): pracownik widzi też usunięcie i przywrócenie.
- **Przyczyna:**
  - kosz rdzenia zapisuje zdarzenie z `permission_key=companies.admin` (`api.py`, `recycle.soft_delete` dla firmy i dokumentu);
  - historia filtruje `visible_to`;
  - tak samo działa usunięcie dokumentu (usuwa je tylko admin; pracownik dostaje 403).
- **Dlaczego nie da się tego zmienić samym kluczem:** przy `companies.user` kosz rdzenia pozwoliłby pracownikowi przywracać, wbrew BR-FIR.
- **Do wyboru PM:**
  - (a) wpis w „Znanych ograniczeniach” PR obok kosza (ZAD-094), wraz z decyzją P7;
  - (b) w Firmach historia dokłada zdarzenia kosza tej firmy i jej dokumentów niezależnie od `visible_to` (zmiana w `apps/companies`, bez rdzenia).
- **Rekomendacja:** (a) teraz, (b) razem z ZAD-094.

## 3. Wspólny opis API

| Sprawdzenie | Wynik |
|---|---|
| `make schema` na kopii z b7e6ed0 (po `apps-fetch`, w `apps/` są też `controlling` i `paletyzacja` z własnym `.git`) | `git status` czysty; SHA-256 `api/schema.yaml` `f5371eac…` i `schema.d.ts` `e116546a…` = pliki w b7e6ed0 (**bajt w bajt**) |
| `schema_apps.py keys` | `companies`, `directory`, `standards`: aplikacje z własnym `.git` pominięte |
| pakiet `.schema/` | tylko te 3 klucze; `.schema/` w `.gitignore` |
| `git diff --histogram --numstat origin/main b7e6ed0` | `schema.yaml` +2025/−0, `schema.d.ts` +1886/−0, `schema-bodies-baseline.json` +104/−0, `schema-fields-baseline.json` +970/−0 |
| `schema_bodies.py check` / `schema_fields.py check` | zielone (669/669 ciał, 4834 pola, bez zmian łamiących) |
| ratchet obu list wobec `origin/main` | zielony |
| `schema_types.py` (nowy warunek: front aplikacji spoza repozytorium) | zielony w `make check`; lista typowanych frontów: `apps/directory/web`, `apps/standards/web` |

Zero usuniętych linii przy `--histogram` oznacza, że opis wspólnych ścieżek nie zmienił się po przejściu z wdrożenia FEBO na pakiet bez ustawień. `configure()` FEBO niczego w opisie nie zmieniał.

## 4. Scalenie 9f292b5

- **Pliki poza Firmami:** `git diff --stat origin/main..b7e6ed0 -- . ':!apps/companies'` daje dokładnie 22 pliki z tabeli raportu 05. Brak usunięć i przemianowań wobec main.
- **Sam commit scalenia:** poza Firmami różni się od main tylko w `db_cleanup.py` (+1) i changelogu (+2).
- **Pliki zmienione i w main (#354–#360), i w PR:** trzy (Makefile, `core-cockpit.contract.md`, `rules.contract.md`). W każdym diff wobec main to same dopiski PR (BR-COC 24→25, licznik reguł 259→260, wersje), a zmiany main zostały.
- **Gałąź:** `origin/main` (335508a) jest przodkiem HEAD.
- **Commity:** podpisane „Portal Canexpol <portal@canexpol.redai.pl>”, tytuły „Canexpol ZAD-074: …”.

## 5. Zadanie CI „schema”

Wszystkie zmiany `ci.yml` wobec main leżą w zadaniu `schema` (linie 377–452).

| Pytanie | Ocena |
|---|---|
| Czy zadziała bez sekretu wdrożenia? | **Tak.** Zadanie nie czyta już `DEPLOYMENT_SSH_KEY` ani nie pobiera repozytorium FEBO:<br>• instaluje `api[dev]` i aplikacje z `schema_apps.py keys`;<br>• składa pakiet w `$RUNNER_TEMP`;<br>• generuje opis z `INTRANET_DEPLOYMENT=shell_description`.<br>Ten sam mechanizm odtworzyłem przez `make schema` (zielony, bajt w bajt). W GitHub Actions nie uruchamiałem, bo bez wysyłki gałęzi się nie da. |
| Czy usunięto coś, z czego korzystają inne zadania? | **Nie.** Usunięte kroki (sekret, checkout FEBO, `--drop-external`) działały tylko w tym zadaniu. Zadanie nie wystawia artefaktów, a `image` nadal ma `needs: [..., schema, ...]`. |
| Czy pozostałe zadania dalej używają FEBO? | **Tak.** `api`, `web`, `e2e` i `checks` mają `INTRANET_DEPLOYMENT: febo_deployment` i krok z `DEPLOYMENT_SSH_KEY` bez zmian. |
| Ratchet w CI | `git fetch --depth=1` gałęzi main, jak dotąd. |

Drobne: `make schema` woła `python3` na hoście (`schema_apps.py`). `make check` już tego wymaga (`tools.checks.stamp`, `schema_types.py`), więc nowej zależności nie ma.

## Uwagi dla przeglądu FEBO (co może kwestionować)

- **F1. Zasięg `all` dla roli nadawanej wszystkim.** Każdy pracownik z `companies.user` widzi wpisy z kluczem tej roli wszędzie, gdzie rdzeń filtruje po roli i zakresie: w przeglądarce audytu (operacje na danych i dostęp do danych wrażliwych z `permission_key=companies.user`), w wyszukiwarce i w zadaniach kierowanych do tej roli. Wynika to z odczytu `core/audit`, `core/search` i `core/tasks/visibility.py`; uruchomieniem sprawdzony jest tylko audyt (test programisty BR-COC-025). To zamierzone (P4), ale FEBO powinno wiedzieć, że decyzja w manifeście działa szerzej niż ekran historii Firm.
- **F2. Ślad tylko przy poszerzeniu zakresu.** Zmiana osoby, odnośnika albo powodu przy roli już szerokiej nie daje nowego wpisu (t05). Śladem zostaje wtedy tylko diff manifestu w repozytorium. FEBO może chcieć wpisu także przy zmianie treści decyzji.
- **F3. Wycofanie decyzji nie zwęża roli.**
  - Po usunięciu decyzji z manifestu aplikacja jest blokowana (`entry_allowed = False`), ale wiersz roli w rejestrze zostaje `auto_grant` + `all`, dopóki manifest nie wróci poprawiony (t07).
  - Tak działa każdy odrzucony manifest, to nie nowość tego PR.
  - Warto jednak jednym zdaniem zaznaczyć w opisie, że wycofanie zgody wymaga zmiany zakresu, a samo usunięcie pola nie wystarczy.
- **F4. Opis API obejmuje Firmy także dla FEBO.**
  - `schema.yaml` i `schema.d.ts` FEBO mają teraz 19 ścieżek i 51 typów Firm, choć FEBO Firm nie wdraża.
  - Zmiana jest tylko dopisana, bez usunięć.
  - Opis przestał zależeć od ustawień wdrożenia: ewentualny przyszły `configure()` FEBO, który zmieniałby API, nie będzie już widoczny w opisie.
- **F5. Pusta wartość wbrew typowi.** `None` w polu decyzji przechodzi walidację (t08), bo sprawdzenie robi `str(value).strip()`. Typ `str` pilnuje mypy w `make check`, więc ryzyko jest małe. Uwaga kosmetyczna.
- **F6. Nowy warunek w `schema_types.py`.** Wpis frontu aplikacji z własnym repozytorium w `web/schema-typed-modules.json` jest teraz błędem. U FEBO nie ma dziś takich wpisów, ale lokator FEBO, który dopisałby się tam, dostanie czerwony wynik z instrukcją, żeby trzymać listę u siebie.

## Co zostało

- Decyzja PM o D1: znane ograniczenie albo poprawka w Firmach.
- Wysłanie gałęzi, link do PR i przegląd FEBO: po stronie koordynatora i PM.
