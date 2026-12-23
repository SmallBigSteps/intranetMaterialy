<!--
opis: Ocena po scaleniu PR #361 (aplikacja Firmy, serwer 1/2) ze stanem poprawek na 20.12.2026: PR #364 scalony, druga partia na gałęzi zad-398-b2-implies gotowa do scalenia.
rodzaj: wynik
zadanie: ZAD-397
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-397 AplikacjaFirm
zmiana: 20.12.2026, ZAD-397 AplikacjaFirm
status: do akceptacji
slowa: PR-361, Firmy, companies, BR-COC-025, everyone_sees_all, schema, CI, przegląd po scaleniu
instancja: febo
-->

# Ocena PR #361 po scaleniu — „Canexpol ZAD-074: aplikacja Firmy, serwer (1/2)”

PR: https://github.com/SmallBigSteps/intranet/pull/361 (scalony, commit `4156220`)
Oceniane: zmiany w rdzeniu (`api/core/cockpit/manifests.py`, `registry.py`), kontrakty, CI (`ci.yml`, `Makefile`, `tools/checks/schema_apps.py`, `schema_types.py`).
Podstawa: przegląd kodu po scaleniu i porównanie `api/schema.yaml` przed PR (`335508a`) i po nim. Testów nie uruchamialiśmy ponownie.

## Werdykt

**Przyjmujemy po fakcie, nie trzeba niczego cofać.** W działaniu FEBO nic się nie zmienia. Potwierdzamy, że Firm nie ma w `apps.json` FEBO, a opis API zmienił się tylko o dopisane elementy: 152 → 171 ścieżek i 378 → 429 komponentów. Żadna wspólna ścieżka ani komponent się nie zmieniły. Uwagi z punktów 2 i 3 trzeba poprawić, zanim jakakolwiek aplikacja z decyzją `everyone_sees_all` trafi na test albo prod.

| Punkt | Ocena |
|---|---|
| 1. BR-COC-025 | OK, dwie drobne uwagi |
| 2. Zasięg decyzji | OK dziś, do zabezpieczenia |
| 3. Wycofanie decyzji | do poprawki |
| 4. CI „schema” | OK, jedna drobna uwaga |
| 5. Odmowa w `schema_types.py` | OK |

## 1. BR-COC-025: nazwana decyzja w manifeście

Konstrukcja jest dobra. Ochrona rdzenia zostaje, a furtka jest jawna: widać ją w diffie manifestu i w śladzie uprawnień. Na plus to, że rdzeń odmawia decyzji przy roli, która jej nie potrzebuje, i decyzji z pustym polem.

Uwagi:
- **a.** `reference="ZAD-074 (decyzja P4 z 18.12.2026)"`. W backlogu intranet2.0 ZAD-074 to zupełnie inne zadanie (test Płatności), a administrator FEBO czyta ten tekst w przeglądarce śladu. Odnośnik powinien mówić, z którego projektu jest decyzja, np. `canexpol:ZAD-074`.
- **b.** Ślad zapisuje decyzję tylko przy poszerzeniu zakresu. Gdy rola zostaje szeroka, a w manifeście zmieni się treść decyzji („kto”, „dlaczego”), ślad tego nie zapisze i administrator dalej czyta starą decyzję.

## 2. Zasięg decyzji: audyt, wyszukiwarka, zadania

Potwierdzone w kodzie. Zakres jest cechą roli, a nie miejsca użycia, więc `all` przy `companies.user` działa wszędzie, gdzie rdzeń czyta `accounts.data_scope`:

- **Audyt** (`core/audit/visibility.py`): każdy pracownik widzi wszystkie wpisy kategorii „operacja na danych” i „dostęp do danych wrażliwych” z kluczem `companies.user`, także w przeglądarce dziennika powłoki, nie tylko w historii karty firmy. Wpisy Firm mają w `changes` wartości przed i po, w tym dane osób kontaktowych. To te same dane, które każdy widzi na karcie, więc dziś jest to spójne.
- **Wyszukiwarka** (`core/search/visibility.py`): każdy znajdzie każdy wpis indeksu z kluczem `companies.user`. Firmy dziś niczego nie indeksują.
- **Zadania** (`core/tasks/visibility.py`, `role_condition`): zadanie skierowane do `companies.user` trafia do każdego pracownika bez względu na `scope_owner`. Od ZAD-374 ten sam warunek buduje „Moje”, więc takie zadanie pojawi się w „Moje” u wszystkich. Firmy dziś nie kierują zadań do tej roli (zadania tożsamości idą do `companies.admin`).

Dziś nic nie wycieka: Firmy mają `max_data_class=INTERNAL`, zapisują tylko operacje na danych, nie indeksują i nie tworzą zadań do roli dla każdego. Ryzyko pojawi się przy kolejnej zmianie, np. w PR-B2, PR-C albo w innej aplikacji z taką decyzją. Rdzeń powinien to blokować sam, a nie zostawiać tego uwadze recenzenta.

## 3. Usunięcie decyzji blokuje aplikację, ale nie zwęża roli

Potwierdzone. Manifest bez decyzji jest odrzucany, rejestr robi `_skip` i aplikacja dostaje `manifest_valid=False`. Wiersz roli w `RoleRegistry` zostaje jednak z `auto_grant=True` i `data_scope="all"`, a `accounts.resolve` nie sprawdza, czy aplikacja roli jest poprawnie zarejestrowana. Skutek:

- aplikacja jest zablokowana, a każdy pracownik dalej widzi jej wpisy w dzienniku audytu powłoki, w wyszukiwarce i w zadaniach roli;
- wycofanie decyzji nie zostawia żadnego wpisu w śladzie uprawnień.

Przed PR taki stan był niemożliwy, bo rdzeń nigdy nie przyjmował roli „dla każdego” z zakresem `all`. To jedyna uwaga, którą traktujemy jako błąd do poprawki.

Przy okazji: jawne zwężenie (manifest bez decyzji i z węższym zakresem) przechodzi, bo `update_or_create` nadpisze zakres. Ono też nie zostawia wpisu w śladzie.

## 4. CI „schema”: opis API ze wszystkich aplikacji repozytorium

Kierunek jest dobry. CI i każdy laptop piszą ten sam plik, a zadanie „schema” nie potrzebuje już repozytorium wdrożenia FEBO ani klucza `DEPLOYMENT_SSH_KEY`. Nasze porównanie potwierdza deklarację z decyzji: dopisane są tylko ścieżki `/api/v1/app/companies/…` (19) i komponenty `Companies*` (51). Duży diff `schema.yaml` (+5245/−3220) to tylko przesunięcia kolejności. Typy Firm w `schema.d.ts` u nas akceptujemy: to same typy, bez tras i migracji.

Uwaga:
- **a.** `described_apps` rozpoznaje aplikację z repozytorium po tym, że nie ma w niej `.git`. `make apps-fetch` klonuje przez `git clone`, więc dziś to działa. Folder z `pyproject.toml` bez `.git` i spoza repozytorium (kopia, rozpakowane archiwum) trafi jednak do opisu i laptop da inny plik niż CI. Pewniej jest rozpoznawać aplikację po pliku śledzonym w git (`git ls-files apps/<klucz>/pyproject.toml`).

## 5. Nowa odmowa w `schema_types.py`

OK, zgodne z punktem 4: front aplikacji z własnego repozytorium nie może aliasować typów, których opis nie zawiera. Dziś na liście są tylko `apps/directory/web` i `apps/standards/web`, obie aplikacje żyją w repozytorium. Drobiazg: aplikacja w repozytorium, która zgubi `pyproject.toml`, dostanie komunikat „nie żyje w tym repozytorium”, który wprowadza w błąd.

## Poprawki do osobnego PR (propozycja kolejności)

1. **Wycofanie decyzji zwęża rolę** (pkt 3). Gdy manifest zostaje odrzucony, a rola w rejestrze jest „dla każdego” z zakresem `all`, rejestr zwęża ją do `own` i zapisuje w śladzie `role_everyone_sees_all_withdrawn`. Jawne zwężenie w manifeście też zostawia wpis. Reguła z testem (BR-COC-026).
2. **Zadanie do roli „dla każdego” z zakresem `all` jest odrzucane** przy tworzeniu albo deklaracji typu zadania (pkt 2). Inaczej trafia do „Moje” u wszystkich.
3. **Decyzja tylko przy danych do klasy `INTERNAL`.** Manifest z `everyone_sees_all` i `max_data_class` powyżej `INTERNAL` jest odrzucany (pkt 2), a kontrakt `core-cockpit` §2.4 mówi wprost, że decyzja obejmuje dziennik audytu, wyszukiwarkę i zadania roli.
4. **Odnośnik decyzji z nazwą projektu:** `canexpol:ZAD-074` (pkt 1a).
5. **Zmiana treści decyzji zostawia wpis w śladzie** (pkt 1b).
6. Opcjonalnie: `described_apps` po plikach śledzonych w git (pkt 4a) i dokładniejszy komunikat w `schema_types.py` (pkt 5).

Poprawki 1–3 powinny wejść przed PR-B2 i zanim Firmy zostaną włączone w jakimkolwiek wdrożeniu poza dev.

## Pytanie do PM

Czy poprawka 1 ma działać tylko dla decyzji `everyone_sees_all` (wąsko, jak wyżej), czy szerzej: rdzeń w ogóle pomija role aplikacji z `manifest_valid=False`? Szerszy wariant zmienia zachowanie wszystkich zablokowanych aplikacji, np. ich zadania znikną z list do czasu naprawy manifestu.

## Stan poprawek (20.12.2026)

Poprawki zrealizował zespół agentów w ZAD-398, a każdą rundę sprawdził tester (ZAD-399–403).

1. **Poprawki 1–6 z listy wyżej** oraz uwagi testera B1 i B3–B6 są w `main`: PR #364 (merge `75ba684`). Pytanie do PM rozstrzygnięto wariantem wąskim: zwężenie dotyczy tylko decyzji `everyone_sees_all`.
2. **Druga partia** leży na gałęzi `zad-398-b2-implies` (commity `09fafb0`, `fcb00db`, `a73dea6`, `527680b`, `d2511a3`):
   - **B2 (decyzja P3 = A):** zasięg roli „dla każdego” liczony po łańcuchu `implies`, w BR-COC-025 i w zadaniach do roli (BR-TSK-033);
   - **N2 (P4 = A):** wycofanie aplikacji (RETIRED) zwęża jej rolę;
   - **N3:** czytelny błąd gita;
   - **N4 (P5 = A):** zasięg ról liczony z ról wszystkich aplikacji zarejestrowanych w danym starcie, bez wpisów z pustymi zmianami;
   - **C1, C2:** manifest odrzucony w tym samym starcie nie blokuje innych aplikacji, a zamknięta droga zostawia wpis wycofania.
   - Kontrakty: core-cockpit 3.37, rules 3.55.
   - Werdykt testera: gotowe do scalenia. Pełne testy zielone: api 1870 (1 pominięty), aplikacje 399, tools 324, bramki czyste.
3. **Przyjęte jako znane ograniczenia:**
   - N1;
   - P6: po wycofaniu osoba bez nazwanych nadań traci rolę pośrednią łańcucha w całości (zdanie w §2.4);
   - U1 (P7 = A): decyzja działa dalej przez rolę aplikacji osieroconej (zdanie w §2.4).
4. **Osobne zadanie:** U2, czyli komunikat odmowy przy wzajemnym poszerzeniu ról dwóch aplikacji. Jest bezpieczny, ale wskazuje drogę, której nie ma w rejestrze.
