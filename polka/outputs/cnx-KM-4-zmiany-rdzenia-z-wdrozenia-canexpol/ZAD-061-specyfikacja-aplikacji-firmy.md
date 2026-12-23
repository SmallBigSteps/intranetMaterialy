<!--
opis: Specyfikacja aplikacji ogólnej Firmy w produkcie Intranet i zmian rdzenia w rejestrze kontrahentów: role, weryfikacja z systemem matką, łączenie, uprawnienia, certyfikaty, dezaktywacja przez master data, 36 reguł BR-FIR, podział na PR-A/B/C. Zaakceptowana przez PM 15.12.2026.
rodzaj: wynik
zadanie: ZAD-066
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad061AplikacjaOgolnaFirmy
zmiana: 20.12.2026, zad119FirmyPowiazanieDostawcaProducent (powiązanie dostawca–producent, §3.8, BR-FIR-042…047); 15.12.2026, zad070PotwierdzicProducentaZMikolajem (producent jako rola, stan „tylko w Intranecie”, R7; termin ważności dokumentów, BR-FIR-035; certyfikat jako dokument, BR-FIR-036); 15.12.2026, zad061AplikacjaOgolnaFirmy
status: do akceptacji
slowa: firmy, companies, powiązanie dostawca–producent, producenci_dostawcy, kontrahenci, core.contractors, NIP, niezweryfikowana, producent, tylko w Intranecie, master data, certyfikaty, WAPRO, Optima
instancja: canexpol
-->

# Firmy: specyfikacja aplikacji ogólnej i zmian rdzenia

Stan kodu: `main` w wersji v1.1.0 (commit fd2f0cc). Źródła: decyzje PM z 15.12.2026 (także odpowiedzi
na pytania pierwszej wersji), założenia Z1–Z5 z planu zespołu, makieta Firm (K13, Z007), kod
`api/core/contractors/`, `api/core/notify/` i kontrakt `docs/contract/core-contractors.contract.md` 1.3.

## 1. Cel i zakres

**Cel.** Jedno miejsce w Intranecie, w którym pracownik znajduje firmę, z którą pracujemy (klient, dostawca,
przewoźnik), widzi jej dane z systemu matki, opiekunów po naszej stronie, kontakty, dokumenty (w tym certyfikaty),
a dla klienta jego wymagania. Firmy to trzecia aplikacja ogólna produktu (obok Struktury `apps/directory`
i Standardów `apps/standards`). Kod jest w produkcie, a wdrożenie ustawia nazwę, role, słowniki i system matkę, a administrator
przypisuje osoby do ról aplikacji (w tym master data).

**PR-A: rdzeń.** Zmiany R1–R6 (sekcja 2) z kontraktem rejestru 1.4. Scalany przed aplikacją.

**PR-B: aplikacja Firmy**
- lista firm z wyszukiwaniem, kaflami i filtrem nieaktywnych, karta z zakładkami, historia zmian;
- role klient, dostawca, przewoźnik, producent: wdrożenie wybiera, które włącza, a pracownik może nadać firmie
  z systemu matki rolę, której system matka nie zna;
- dostęp automatyczny dla każdego pracownika;
- dodanie firmy spoza systemu matki, status „niezweryfikowana” w jednym z dwóch stanów: „czeka na <system matkę>”
  (liczy się do uwag) albo „tylko w Intranecie” (bez uwag; producent domyślnie, inne role ręcznie), automatyczne
  łączenie po NIP-ie, ręczne łączenie firm bez NIP-u przez administratora Firm;
- prośba o dezaktywację w systemie matce zamiast usuwania; kosz tylko dla firm niezweryfikowanych;
- opiekunowie, kontakty Intranetu, dokumenty z wersjami i ważnością, certyfikat jako dokument z oznaczeniem rodzaju (oznaczenie „wygasa”
  bez powiadomień), zastąpione wersje zostają na stałe, kosz dokumentów;
- słowniki: rodzaje opiekunów, rodzaje dokumentów (oznaczenie „certyfikat”, warianty, termin ważności), zmieniane
  przez administratora Firm w każdej chwili, bez wdrożenia.

**PR-C: wymagania klientów**
- katalog wymagań ustawiany przez wdrożenie i administratora (kategoria, grupa, wymaganie, mechanizm);
- wymagania włączone przy kliencie z parametrami;
- punkt zaczepienia dla INCI z usługi Surowców (bez implementacji).

**Poza zakresem**
- osobna kartoteka producentów w Surowcach: producent jest rolą w Firmach, a Surowce wskazują firmę z tą rolą
  (decyzja PM 15.12.2026 po odpowiedzi Mikołaja Piętki, ZAD-070; pytanie 1);
- usuwanie firm w Intranecie (decyzja PM: firma znika przez dezaktywację w systemie matce);
- powiadomienia o wygasaniu dokumentów i certyfikatów (decyzja PM: tylko oznaczenie);
- łączniki kontrahentów WAPRO i Optimy (praca pakietów wdrożeń, sekcja 5); zapis czegokolwiek do systemu matki;
- trasy HTTP samego rejestru z kontraktu §8 (R6); scalanie firm z dwoma różnymi NIP-ami (kontrakt §9).

## 2. Zmiany rdzenia (PR-A)

Zasada: rdzeń dostaje tylko to, co ma sens dla każdej firmy. Nazwy Canexpolu (WAPRO, R&D, RSPO) nie trafiają do kodu.

### R1. Rola „dostawca” w rejestrze
- **Pliki:** `api/core/contractors/models.py` (klasa `ContractorRole`: dochodzi `SUPPLIER = "supplier"`,
  etykieta „dostawca”), nowa migracja `api/core/contractors/migrations/0003_…py` (zmiana `choices` pola
  `ContractorSource.role`, bez SQL na danych), kontrakt §4 i §7.2, `api/tests/sources_kit.py`
  (karty dostawców do testów).
- **Dlaczego:** decyzja PM, trzy role standardowe. Dziś enum zna tylko `client` i `carrier`.
- **Wymiary zadań:** `api/core/tasks/dimensions.py` bez zmian; wymiar `contractor` obejmuje każdą firmę.
- **FEBO:** istniejące wartości się nie zmieniają, migracji danych nie ma.

### R2. Wiele ról jednej kartoteki: bez zmiany modelu
- **Decyzja projektowa:** kartoteka systemu matki, która jest odbiorcą i dostawcą, trafia do rejestru jako
  **dwie karty** z tym samym `source_id` i różną tabelą (np. `kontrahent.client`, `kontrahent.supplier`).
- Pozwalają na to: unikalność (system, tabela, id) w `ContractorSource`, wykrywanie duplikatów „w tym samym
  pliku” w `identity.resolve` i `sync._refresh_contractor`, które liczy role jako sumę ról żywych kart.
- Pole z listą ról wymagałoby migracji danych FEBO i zmian w `Card`, `upsert`, `_ensure_role`.
- Kontrakt §4 dostaje zdanie: „Jedna kartoteka w kilku rolach = jedna karta na rolę”.

### R3. Scalanie tożsamości firmy bez NIP-u
- **Pliki:**
  - `api/core/contractors/identity.py`: nowa funkcja `merge(keep, absorb, *, actor, reason)` i sygnał `contractor_merged`;
  - `models.py`: `Contractor.merged_into` (FK do samego siebie, null) i `merged_at`, w migracji 0003;
  - `api.py`: `by_tax_id`, `by_source`, `by_tax_digits`, `search` pomijają wchłonięte; nowa `resolve_id(uuid)` idzie za `merged_into`;
  - kontrakt §3.2, §7.1, §9, §13.
- **Dlaczego:** dziś `identity.py` tylko zakłada zadanie `contractor-merge-…`. Nie ma funkcji, która wykona
  decyzję człowieka, a decyzja PM każe administratorowi Firm łączyć firmy bez NIP-u.
- **Działanie:**
  - co najmniej jedna strona ma `identity_confirmed=False`; dwa różne NIP-y to odmowa `MergeRefusedError`;
  - przenosi karty `ContractorSource` (z kontaktami) i atrybuty profilu; przy konflikcie zostaje wartość `keep`,
    różnica idzie do audytu;
  - wchłonięty rekord nie jest kasowany (jego UUID mają zadania i lokatorzy); dostaje `merged_into`, `merged_at`, `is_active=False`;
  - w jednej transakcji: `_refresh_contractor(keep)`, audyt synchroniczny (niezmiennik 5), sygnał dla lokatorów,
    wycofanie otwartych zadań `contractor-merge-*` i `contractor-duplicate-*` obu stron (`core.tasks.api.withdraw`).
- **FEBO:** pola puste, wyszukiwanie jak dziś, sygnał bez odbiorców.

### R4. Adresat zadań tożsamości
- **Pliki:** `api/core/contractors/api.py` (punkt rozszerzenia `declare_identity_role(role_key)`, wołany przez
  lokatora w `AppConfig.ready()`), `identity.py` (`raise_duplicate_task`, `raise_merge_task` biorą rolę
  z rejestru zamiast stałej `shell.admin_biz`).
- **Dlaczego:** firmy bez NIP-u łączy administrator Firm, a nie administrator powłoki.
- Domyślnie `shell.admin_biz`. Druga deklaracja innej roli zatrzymuje start (jak `declare_attribute`).
- **FEBO:** bez Firm zadania dalej idą do `shell.admin_biz`.

### R5. Sygnał o zmianie karty
- **Plik:** `api/core/contractors/sync.py`: sygnał `card_attached(contractor, link, created)` z `upsert`
  po zapisie nowej karty, po przepięciu karty i po zmianie `active_at_source`. Ten sam sygnał wysyła `deactivate_unseen`.
- **Dlaczego:** w tej samej transakcji nocnego przebiegu Firmy muszą zauważyć:
  - że firma dodana w Intranecie dostała kartę systemu matki: weryfikacja, audyt, powiadomienie;
  - że system matka wyłączył firmę zgłoszoną do dezaktywacji: zdjęcie oznaczenia.
  Bez sygnału trzeba by co noc skanować cały rejestr.
- **FEBO:** sygnał bez odbiorców.

### R6. Kontrakt 1.4 i luki
- **Pliki:** `docs/contract/core-contractors.contract.md` (wersja 1.4: R1–R5, konwencja adresu), `docs/decisions/open-gaps.md`.
- **Adres:** rejestr nie ma kolumny adresu (kontrakt §13). Konwencja: łącznik kładzie adres
  w `payload["address"]` (linie tekstu), a Firmy pokazują go z żywej karty dostawcy wiodącego.
- **Trasy HTTP z §8** (`GET /api/v1/contractors/…`) nie istnieją w kodzie. Firmy ich nie potrzebują,
  bo mają własne API (3.5). Rozbieżność trafia do `open-gaps.md`.

### R7. Rola „producent” w rejestrze (osobny PR po PR-A)
- **Decyzja PM 15.12.2026 (ZAD-070):** producent to osobna rola firmy, nie powiązanie w Surowcach.
  Producent zwykle nie jest w systemie matce, nie ma NIP-u ani opiekunów, ale ma dokumenty i certyfikaty.
  Ta sama firma bywa dostawcą i producentem.
- **Pliki:** `api/core/contractors/models.py` (`ContractorRole.PRODUCER = "producer"`, etykieta „producent”),
  migracja `0004_…py` (`choices` pola `ContractorSource.role`, bez SQL na danych), kontrakt §4 i §7.2,
  `api/tests/sources_kit.py` (karta producenta do testów).
- **Dlaczego w rdzeniu:** karty ról nadanych w Firmach (`company.<rola>`) zapisują rolę w rejestrze; producent
  (wytwórca) ma sens dla każdej firmy, tak jak dostawca.
- **Kiedy:** osobny mały PR po scaleniu PR-A, przed PR-B, żeby PR-A i jego test nie wracały do poprawki.
- **FEBO:** istniejące wartości się nie zmieniają, migracji danych nie ma.

### Migracja danych i zgodność wstecz
| Zmiana | Dane | FEBO |
|---|---|---|
| R7 | migracja 0004: nowe `choices` | bez zmian |
| R1, R3 | migracja 0003: dwa pola null i nowe `choices` | bez zmian |
| R2, R6 | brak | bez zmian |
| R4, R5 | brak | domyślne zachowanie, bez odbiorców |
| Firmy (PR-B) | schemat `app_companies` tylko przy włączonej aplikacji | aplikacja niewłączona |

PR-A dotyka danych wspólnych, więc przed scaleniem potrzebna jest ocena „bez uwag” od rozmowy intranet2.0.

## 3. Aplikacja Firmy (PR-B, wymagania PR-C)

### 3.1. Klucz i miejsce w repozytorium
- Klucz `companies`; pakiet `apps/companies/` (`pyproject.toml`, `src/apps/companies/`, `web/`, `RULES.md`),
  układ jak `apps/standards`.
- Schemat `app_companies` (`SCHEMA = "app_companies"`, tabele przez `core.db.qualified`).
- Klucze obce tylko do `core_*` (niezmiennik 11): `core_contractors.contractor`, konta, `core_files`.
- Włączenie wpisem `"companies"` w `apps.json` wdrożenia (Z5).
- Adres obiektu: `/app/companies/company/<uuid kontrahenta>`. Każdą firmę z systemu matki da się otworzyć,
  zanim ktoś cokolwiek do niej dopisze.

### 3.2. Manifest (`manifest.py`)
- `name` z `COMPANIES_NAME` (domyślnie „Firmy”), `entry_url="/app/companies/"`,
  `rules_document="apps/companies/RULES.md"`, `business_rules` z BR-FIR (sekcja 4).
- **Role:**
  - `companies.user`, `auto_grant=True` (decyzja PM): przegląda, dodaje firmy, uzupełnia kontakty, opiekunów
    i dokumenty, prosi o dezaktywację;
  - `companies.master_data`: osoby, które aktualizują kontrahentów w systemie matce; dostają prośby
    o dezaktywację; bez `auto_grant`, przypisuje ją administrator (powłoki albo Firm);
  - `companies.admin`, `implies=["companies.user"]`: łączy firmy bez NIP-u, kosz i przywracanie, słowniki.
- **Kafle:** `entry` „Firmy” oraz `value` „Firmy z uwagami” (metryka `companies.flagged`: dokument
  po terminie albo wygasający, firma czekająca na system matkę albo zgłoszona do dezaktywacji;
  firma „tylko w Intranecie” się nie liczy).
- **document_types:**
  - `companies.certificate` i `companies.document`: `is_versioned=True`, PDF/Word/Excel/obraz, 20 MB,
    klasyfikacja `internal`;
  - bez `retention_months`: dla `internal` `core.files.periods.default_months` daje brak terminu,
    więc pliki zostają na stałe (decyzja PM: GMP).
- **notifications:**
  - `companies.verified`: dla osoby, która dodała firmę;
  - `companies.deactivation_request`, `urgency: "urgent"`: do roli `companies.master_data` przez
    `core.notify.api.send_to_role`; dzwonek zawsze, a mail na konto osoby według jej ustawień kanałów
    w powłoce (pilne nie czeka na zbiorcze podsumowanie). Bez zmian rdzenia.
- **audit_events:** `company_added`, `company_verified`, `company_merged`, `role_changed`,
  `deactivation_requested`, `deactivation_done`, `contact_changed`, `caretaker_changed`, `document_added`,
  `object_deleted`, `object_restored`, `dictionary_changed`.
- **recycle:** `{"document": {"hard_delete": False}, "company": {"hard_delete": False}}`.
  Typ `company` przyjmuje tylko firmy niezweryfikowane.
- **task_types:** `companies.identity` (zadania tożsamości z R4). **consumes** (PR-C): usługa INCI Surowców,
  gdy Surowce ją wystawią.
- **AppConfig.ready():**
  - `providers.register(Provider("companies", "Intranet: Firmy", kind="tenant"))`;
  - `declare_identity_role("companies.admin")` (R4);
  - odbiorniki `contractor_merged` i `card_attached`;
  - `recycle.register(...)`.

### 3.3. Ustawienia wdrożenia
Aplikacja czyta je sama: ustawienie z `configure()` wdrożenia, inaczej zmienna przez `core.env.optional`.
`base.py` powłoki nie dostaje nowych kluczy.

| Klucz | Znaczenie | Domyślnie |
|---|---|---|
| `COMPANIES_NAME` | nazwa w menu i nagłówkach | „Firmy” |
| `COMPANIES_ROLES` | włączone role, po przecinku (dostępne: `client`, `supplier`, `carrier`, `producer`) | `client,supplier,carrier` |
| `COMPANIES_EXPIRY_DAYS` | ile dni przed końcem ważności jest „wygasa” | 30 |
| `CONTRACTORS_LEADING_SOURCE` | system matka (już istnieje) | puste |

- Etykieta systemu matki („WAPRO”, „Optima”) pochodzi z `providers.get(leading()).label`.
- Bez dostawcy wiodącego nie ma statusu „niezweryfikowana” (ani wyboru „tylko w Intranecie”) ani prośby o dezaktywację.
- Prośba o dezaktywację jest też ukryta, gdy nikt nie ma roli `companies.master_data` (BR-FIR-013).
- Słowniki startowe wgrywa pakiet wdrożenia idempotentną funkcją `companies.api.seed_dictionaries(...)`.
  Potem prowadzi je administrator Firm.

### 3.4. Model danych (schemat `app_companies`)

**`company`**: wpis Intranetu o firmie, zakładany przy pierwszym zapisie albo przy dodaniu firmy.
- `id` bigint (to `source_id` kart lokatora), `contractor` FK unikalny, `origin` (`intranet` | `register`);
- `name_entered`, `tax_id_entered`: tylko to, co wpisał człowiek, zanim firma przyszła z systemu matki;
- `roles_entered`: role nadane w Intranecie;
- `local_only` (bool): firma świadomie poza systemem matką („tylko w Intranecie”); przy dodaniu domyślnie prawda,
  gdy wśród ról jest producent, przy innych rolach fałsz, chyba że pracownik zaznaczy; znaczenie ma tylko
  u niezweryfikowanej (po weryfikacji pole zostaje, ale nie działa);
- `comment`, `added_by`, `added_at`;
- `deactivation_requested_by`, `deactivation_requested_at`, `deactivation_reason`;
- `deleted_at`: kosz, tylko dla niezweryfikowanych.

Nazwa, NIP, adres, aktywność i role na ekranie pochodzą z rejestru (`Contractor`, żywa karta dostawcy wiodącego).

**Karty lokatora w rejestrze**
- **Rola nadana w Intranecie** (także firmie z systemu matki, BR-FIR-012): jedna karta na rolę,
  `sync.publish("companies", Card(...))`, `source_table="company.<rola>"`, `source_id=company.id`, nazwa,
  NIP (gdy jest) i `active`.
- **Przed weryfikacją** `active=True`.
- **Po weryfikacji** karty są publikowane ponownie z `active=False`: zostają żywe, więc rola zostaje,
  a aktywność firmy wynika wyłącznie z systemu matki. Firma zweryfikowana dostaje karty od razu z `active=False`.
- **Odebranie roli:** `sync.withdraw` tej karty (rekord oznaczony, nie usunięty).
- **Kosz firmy niezweryfikowanej:** `withdraw` wszystkich jej kart; przywrócenie publikuje je ponownie.

**Dezaktywacja:** oznaczenie trwa, dopóki `Contractor.is_active` jest prawdą. Gdy system matka wyłączy
kartę (`active_at_source=False` albo karta znika), rejestr oznacza firmę jako nieaktywną. Odbiornik
`card_attached` zapisuje wtedy `deactivation_done` w historii i czyści pola prośby.

**Pozostałe tabele**
- `company_contact`: `company` FK, `name` (wymagane), `position`, `email`, `phone`, `comment`, `is_primary`
  (najwyżej jeden na firmę, indeks częściowy). Kontakty z systemu matki (`ContractorContact`) są obok, tylko do podglądu.
- `caretaker_kind`: słownik; `key`, `name`, `roles`, `sort_order`, `is_active`.
- `caretaker`: `company` FK, `kind` FK, `user` FK; unikalne (company, kind).
- `document_kind`: słownik; `key`, `name`, `is_certificate` (samo oznaczenie: znacznik i filtr
  „certyfikat”, bez osobnej tabeli, pól ani ścieżki), `has_expiry` (termin ważności tak/nie, także dla zwykłego
  dokumentu; przy certyfikacie domyślnie tak), `variants`, `roles`, `sort_order`, `is_active`.
- `company_document`: `company` FK, `kind` FK, `variants`, `version`, `valid_until` (tylko rodzaj z `has_expiry`),
  `file` FK do `core_files`, `comment`, `uploaded_by`, `uploaded_at`, `deleted_at`. Wersji zastąpionej nie
  da się usunąć ani nadpisać.
- **Stan dokumentu liczony przy odczycie** (bez kolumny): `superseded`, `expired`, `expiring`, `no_date`, `valid`
  (BR-FIR-016, BR-FIR-017).

**PR-C**
- `requirement_category`, `requirement_group`: słowniki z kolejnością.
- `requirement`: `group` FK, `name`, `mechanism` (typy parametrów, pytanie 2), `options`, `repeatable`, `is_active`.
- `client_requirement`: `company` FK, `requirement` FK, `parameters` JSON zgodny z mechanizmem, `comment`, kto i kiedy.
- INCI: parametr `inci_list` pobiera słownik przez usługę Surowców (`consumes`). Zachowanie bez tej usługi: pytanie 3.

**Historia i kosz:** dziennik audytu powłoki (Z4, `core.audit.api.log` w transakcji) i kosz powłoki
(`core.recycle`, usunięcie objęte koszem ma klasę `internal`, niezmiennik 20).

### 3.5. API (`/api/v1/app/companies/`, JSON w camelCase, typy z drf-spectacular)
- **Lista:**
  - `GET companies/`: `q` (nazwa, NIP, kontakty, komentarz, bez polskich znaków), `role`, `flag`
    (`expired`, `expiring`, `no_date`, `unverified`, `local_only`, `deactivation_requested`), `inactive` (domyślnie ukryte),
    sortowanie po nazwie; `unverified` obejmuje tylko firmy czekające na system matkę;
  - źródło: firmy rejestru z rolą włączoną we wdrożeniu plus firmy z wpisem `company`.
- **Karta:** `GET companies/{uuid}/`: dane rejestru (tylko do odczytu), wpis Intranetu, stan weryfikacji
  i dezaktywacji, etykieta systemu matki. Wchłonięte UUID dają 301.
- **Dodanie:**
  - `POST companies/`: wiersze z nazwą, rolami (≥ 1), opcjonalnym NIP-em, komentarzem i `localOnly`
    (brak pola: prawda, gdy wśród ról jest producent, inaczej fałsz);
  - wynik każdego wiersza: `created`, `exists` (adres istniejącej firmy z tym NIP-em) albo `refused` z powodem;
  - `GET companies/similar/?name=`: podobne nazwy.
- **Zmiana:** `PATCH companies/{uuid}/`:
  - zawsze: komentarz i role nadane w Intranecie;
  - nazwa i NIP: tylko u niezweryfikowanej;
  - `localOnly`: tylko u niezweryfikowanej (propozycja do potwierdzenia przy akceptacji: stan da się zmienić
    na karcie, np. gdy projekt klienta jednak przechodzi do systemu matki);
  - pola z systemu matki: 400 z nazwą pola (BR-FIR-010).
- **Dezaktywacja:** `POST companies/{uuid}/deactivation-request/`:
  - `{reason}` wymagany; każdy z dostępem; tylko firma zweryfikowana i aktywna; 409, gdy nie ma systemu
    matki albo nikt nie ma roli `companies.master_data`;
  - wysyła powiadomienie `companies.deactivation_request` do tej roli: nazwa, NIP, karta w systemie matce,
    powód, zgłaszający, adres karty Firm;
  - stan przycisku podaje karta (`deactivationAvailable`), więc ekran go ukrywa, a nie tylko blokuje.
- **Kosz:** `DELETE companies/{uuid}/`: tylko `companies.admin` i tylko firma niezweryfikowana. Przywrócenie:
  kosz powłoki. Innej drogi usunięcia firmy nie ma.
- **Kontakty, opiekunowie, dokumenty:**
  - `GET|POST companies/{uuid}/contacts/`, `PATCH|DELETE …/contacts/{id}/`;
  - `PUT|DELETE companies/{uuid}/caretakers/{kind}/`;
  - `GET|POST companies/{uuid}/documents/` (multipart), `GET …/documents/{id}/file/`;
  - `DELETE …/documents/{id}/` (do kosza; wersja zastąpiona: 409).
- **Łączenie:**
  - `POST companies/{uuid}/merge/` z `{absorb, reason}`, tylko `companies.admin`, woła `identity.merge`;
  - `GET …/merge-candidates/`: niezweryfikowane i bez NIP-u, podobne nazwy.
- **Historia i słowniki:**
  - `GET companies/{uuid}/history/`;
  - `GET|POST|PATCH dictionaries/caretaker-kinds/`, `…/document-kinds/` (zapis tylko admin).
- **PR-C:** `GET|POST|PATCH requirements/…` (zapis admin), `GET|PUT|DELETE companies/{uuid}/requirements/…`.

### 3.6. Ekrany (komponenty z `web/src/ui`, tokeny marki, status nie tylko kolorem)
- **Lista:**
  - kafle Wszystkie, Klienci, Dostawcy, Przewoźnicy, Producenci (tylko włączone role) i „Z uwagami”;
  - jedno pole wyszukiwania, przełącznik „Pokaż nieaktywne”;
  - kolumny: Nazwa (znaczniki „czeka na <etykieta>”, „tylko w Intranecie”, „zgłoszona do dezaktywacji”), Role,
    Kontakt główny, Uwagi;
  - uwagi: „po terminie”, „wygasa za N dni”, „nie wpisano daty”.
- **Karta:**
  - nagłówek: nazwa, NIP i adres z dopiskiem „z <etykieta>”, role, stan;
  - przycisk „Poproś o dezaktywację” (okno z wymaganym powodem); u niezweryfikowanej administrator
    widzi „Przenieś do kosza”;
  - zakładki:
    - „Dane i kontakty”, „Historia zmian” (zawsze);
    - „<etykieta systemu matki>” (podgląd kart);
    - „Opiekunowie”;
    - „Dokumenty”: jedna lista (rodzaje dopasowane do ról, znacznik i filtr „certyfikat”, wersje zastąpione rozwijane);
    - „Wymagania klienta” (PR-C);
  - edycja w kopii roboczej z licznikiem zmian. Odebranie roli ukrywa zakładki, dane zostają.
- **Dodanie firmy:** formularz wielowierszowy, ostrzeżenie o podobnej nazwie, przy istniejącym NIP-ie link do firmy;
  w wierszu pole „Tylko w Intranecie”, zaznaczane samo po wybraniu roli producent (da się odznaczyć), przy innych
  rolach puste (ukryte bez systemu matki).
- **Łączenie (admin):** wybór firmy docelowej, podgląd przenoszonych danych, powód, potwierdzenie.
- **Słowniki (admin):** rodzaje opiekunów i dokumentów (certyfikat tak/nie, termin ważności tak/nie, warianty,
  role; zaznaczenie „certyfikat” włącza termin ważności, da się go wyłączyć), wyłączanie zamiast usuwania. Włączenie terminu przy istniejącym rodzaju: dotychczasowe dokumenty mają stan
  „nie wpisano”; wyłączenie: wpisane daty zostają w historii, stan „wygasa” znika.

### 3.7. Różnice wobec makiety (świadome)
- Makieta wiąże firmę z WAPRO ręcznie („Powiąż”). Tu łączenie po NIP-ie jest automatyczne, a ręczne tylko bez NIP-u i tylko przez administratora.
- Nazwa z systemu matki jest tylko do podglądu (w makiecie edytowalna).
- Producent zostaje rolą w Firmach (jak zakładka „Producenci” w makiecie), także bez NIP-u i bez opiekunów;
  dostawca może być równocześnie producentem (decyzja PM 15.12.2026, ZAD-070). Przewoźnik jest nowy.
- Makieta nie ma statusu „niezweryfikowana” ani NIP-u przy dodaniu. Tu NIP jest opcjonalny, bo bez niego nie zadziała łączenie.
- Firmy nie da się usunąć (jak w makiecie). Dochodzi prośba o dezaktywację i kosz dla niezweryfikowanych.
- Powiązanie dostawca–producent z komentarzem jak w makiecie, ale jako relacja w Firmach widoczna z obu kart (§3.8).

### 3.8. Powiązanie dostawca–producent (ZAD-119, decyzje PM 20.12.2026)
Zgłoszenie z newLab (newlab-2:ZAD-033): kilku dostawców może sprzedawać surowce tego samego producenta,
każdy w swoim zakresie. Powiązanie jest relacją między firmami w Firmach, a nie polem karty surowca.
- Dane: tabela `app_companies.producer_link` (dostawca, producent, komentarz, kto i kiedy dodał), para unikalna.
- Ekrany: zakładka „Producenci” na karcie firmy z rolą dostawca i „Dostawcy” na karcie producenta, tylko we
  wdrożeniu z obiema rolami. Tabela z komentarzem zmienianym na miejscu i usuwaniem po potwierdzeniu (bez kosza).
- Dodanie jednym polem wyszukiwania: najpierw firmy z potrzebną rolą, potem pozostałe (dostają brakującą rolę,
  wpis w historii), na końcu „+ Dodaj nową firmę” (nowy producent „tylko w Intranecie”). Firma może być swoim
  producentem („ta sama firma”). Dostęp z `companies.user`; każda zmiana w historii obu firm.
- Odebrana rola ukrywa powiązania, nie usuwa ich; przy łączeniu firm przechodzą na firmę zachowaną bez dubli.
- Lista firm: kolumna „Producenci / dostawcy” i wyszukiwanie po nazwie firmy powiązanej.
- Usługa wspólna `companies.producenci_dostawcy@1` dla Surowców: aktywni producenci dostawcy z komentarzem
  i adresem karty, bez importu kodu Firm i złączeń między schematami. Karta surowca wybiera dostawcę,
  potem producenta z jego listy (po stronie Surowców).
- Reguły BR-FIR-042…047 w `apps/companies/RULES.md` (numery do potwierdzenia przy scalaniu z ZAD-117/118/120).

## 4. Reguły biznesowe (do `apps/companies/RULES.md`, testy `test_br_fir_0xx` w `tests/test_rules.py`)

| ID | Reguła | Scenariusz |
|:---|:---|:---|
| BR-FIR-001 | Firma dodana w Intranecie, bez żywej karty systemu matki, jest „niezweryfikowana” | **Zakładając** wdrożenie z systemem matką, **kiedy** pracownik dodaje firmę spoza niego, **wtedy** firma jest niezweryfikowana i ma oznaczenie stanu „czeka na <etykieta>” albo „tylko w Intranecie” (tekst i ikona) |
| BR-FIR-002 | Karta systemu matki z tym samym NIP-em łączy się sama | **Zakładając** niezweryfikowaną firmę z NIP-em, **kiedy** nocny przebieg przynosi kartę systemu matki z tym NIP-em, **wtedy** to jedna firma, oznaczenie znika, opiekunowie i dokumenty zostają, historia ma wpis, a dodający dostaje powiadomienie |
| BR-FIR-003 | NIP, który już jest w rejestrze, nie tworzy drugiej firmy | **Zakładając** firmę z NIP-em w rejestrze, **kiedy** ktoś dodaje firmę z tym NIP-em, **wtedy** dostaje odnośnik do istniejącej, a nowa nie powstaje |
| BR-FIR-004 | Firmy bez NIP-u nigdy nie łączą się same | **Zakładając** dwie firmy bez NIP-u o tej samej nazwie, **kiedy** mija nocny przebieg, **wtedy** są dwie firmy; przy dodawaniu jest tylko ostrzeżenie o podobnej nazwie |
| BR-FIR-005 | Ręcznie łączy tylko administrator Firm, gdy co najmniej jedna strona nie ma NIP-u | **Zakładając** administratora Firm, **kiedy** łączy firmę bez NIP-u z firmą z systemu matki, **wtedy** kontakty, opiekunowie, dokumenty i karty przechodzą do zachowanej, a stary adres prowadzi do niej |
| BR-FIR-006 | Dwóch firm z różnymi NIP-ami nie da się połączyć | **Zakładając** dwie firmy z różnymi NIP-ami, **kiedy** administrator próbuje je połączyć, **wtedy** dostaje odmowę i nic się nie zmienia |
| BR-FIR-007 | Łączenie, kosz i słowniki są tylko dla administratora Firm | **Zakładając** pracownika z samym dostępem, **kiedy** woła łączenie, kosz, przywracanie albo zmianę słownika, **wtedy** dostaje odmowę (403) i wpis nie powstaje |
| BR-FIR-008 | Każdy z dostępem przegląda, dodaje firmę i uzupełnia kontakty, opiekunów i dokumenty | **Zakładając** pracownika z rolą `companies.user`, **kiedy** dodaje firmę i certyfikat, **wtedy** oba zapisy się udają i są w historii z jego nazwiskiem |
| BR-FIR-009 | Dostęp do Firm dostaje automatycznie każdy pracownik | **Zakładając** nowe konto pracownika, **kiedy** loguje się pierwszy raz, **wtedy** widzi kafel i listę Firm bez nadawania roli |
| BR-FIR-010 | NIP, nazwa i adres z systemu matki są tylko do podglądu | **Zakładając** firmę zweryfikowaną, **kiedy** ktoś wysyła zmianę nazwy albo NIP-u, **wtedy** dostaje odmowę z nazwą pola |
| BR-FIR-011 | Nową firmę dodaje się z co najmniej jedną rolą włączoną we wdrożeniu | **Zakładając** wdrożenie z rolami klient i przewoźnik, **kiedy** ktoś dodaje firmę jako dostawcę albo bez roli, **wtedy** dostaje odmowę |
| BR-FIR-012 | Firmie z systemu matki można nadać rolę, której system matka nie zna | **Zakładając** dostawcę z systemu matki, **kiedy** pracownik nadaje mu rolę przewoźnik, **wtedy** firma ma obie role także po kolejnych nocnych przebiegach, a aktywność dalej wynika z systemu matki |
| BR-FIR-013 | Usunięcie firmy to prośba o dezaktywację w systemie matce, wysłana do roli master data, z powodem | **Zakładając** firmę zweryfikowaną i co najmniej jedną osobę z rolą `companies.master_data`, **kiedy** pracownik prosi o dezaktywację z powodem, **wtedy** każda osoba z tą rolą dostaje powiadomienie (mail według swoich ustawień), firma ma oznaczenie „zgłoszona do dezaktywacji” (kto, kiedy, powód), a historia ma wpis; bez powodu jest odmowa; gdy nie ma systemu matki albo nikt nie ma tej roli, przycisku nie ma |
| BR-FIR-014 | Oznaczenie dezaktywacji znika samo, gdy system matka wyłączy firmę | **Zakładając** firmę zgłoszoną do dezaktywacji, **kiedy** nocny przebieg przynosi jej wyłączenie, **wtedy** firma jest nieaktywna, oznaczenie znika, historia ma wpis, a lista pokazuje ją tylko z filtrem nieaktywnych |
| BR-FIR-015 | Firmy nie usuwa się w Intranecie, tylko niezweryfikowaną administrator przenosi do kosza | **Zakładając** firmę zweryfikowaną, **kiedy** ktokolwiek próbuje ją usunąć, **wtedy** dostaje odmowę; **kiedy** administrator usuwa niezweryfikowaną, **wtedy** trafia ona do kosza, a przywrócenie przywraca ją z danymi |
| BR-FIR-016 | Stan dokumentu z terminem ważności wynika z daty, bez powiadomień | **Zakładając** próg 30 dni, **kiedy** zostało 30 dni lub mniej, **wtedy** lista i karta pokazują „wygasa”, po dacie „wygasł”, bez daty „nie wpisano”, i nikt nie dostaje powiadomienia |
| BR-FIR-017 | Nowy dokument tego samego rodzaju zastępuje poprzedni, bez względu na warianty | **Zakładając** certyfikat rodzaju X, **kiedy** ktoś dodaje kolejny rodzaju X, **wtedy** starszy jest „zastąpiony” i nie liczy się do uwag |
| BR-FIR-018 | Zastąpione wersje zostają na stałe | **Zakładając** wersję zastąpioną, **kiedy** ktoś próbuje ją usunąć albo mija dowolny czas, **wtedy** wersja i plik dalej są w karcie (GMP) |
| BR-FIR-019 | Rodzaj z wariantami wymaga co najmniej jednego wariantu | **Zakładając** rodzaj z wariantami, **kiedy** ktoś dodaje dokument bez wariantu, **wtedy** dostaje odmowę |
| BR-FIR-020 | Plik dokumentu spełnia limit typu dokumentu | **Zakładając** limit 20 MB i formaty PDF, Word, Excel i obraz, **kiedy** ktoś wgrywa większy plik albo inny format, **wtedy** dostaje odmowę z powodem |
| BR-FIR-021 | Usunięty dokument leży w koszu do decyzji administratora Firm | **Zakładając** usunięty dokument, **kiedy** mija dowolny czas, **wtedy** dalej jest w koszu; **kiedy** administrator go przywraca, **wtedy** wraca z wersjami i stanem |
| BR-FIR-022 | Na rodzaj opiekuna przypada jedna osoba, a rodzaj pasuje do roli firmy | **Zakładając** firmę-dostawcę, **kiedy** ktoś przypisuje opiekuna rodzaju tylko dla klientów, **wtedy** dostaje odmowę; drugi opiekun tego samego rodzaju zastępuje pierwszego |
| BR-FIR-023 | Odebranie roli ukrywa jej zakładki, ale nie kasuje danych | **Zakładając** klienta z wymaganiami, **kiedy** rola klient zostaje odebrana i nadana ponownie, **wtedy** wymagania wracają bez zmian |
| BR-FIR-024 | Kontakt ma imię, a firma najwyżej jeden kontakt główny | **Zakładając** kontakt główny, **kiedy** ktoś oznacza inny jako główny, **wtedy** poprzedni przestaje nim być |
| BR-FIR-025 | Każda zmiana jest w historii firmy | **Zakładając** dowolny zapis w Firmach, **kiedy** transakcja się kończy, **wtedy** historia ma wpis: kto, kiedy, co |
| BR-FIR-026 | Bez ustawień wdrożenia aplikacja działa i nie zna nazw firmy | **Zakładając** brak ustawień i słowników, **kiedy** aplikacja startuje, **wtedy** nazywa się „Firmy”, ma trzy role i puste słowniki, a bez systemu matki nie ma statusu „niezweryfikowana” ani prośby o dezaktywację |
| BR-FIR-027 | Zadanie tożsamości firmy trafia do administratora Firm | **Zakładając** włączone Firmy, **kiedy** rejestr zakłada zadanie duplikatu albo łączenia, **wtedy** adresatem jest `companies.admin` |
| BR-FIR-031 | Firma dodana z rolą producent jest domyślnie „tylko w Intranecie” | **Zakładając** wdrożenie z systemem matką i włączoną rolą producent, **kiedy** pracownik dodaje firmę z rolą producent i nie zmienia ustawienia, **wtedy** firma ma oznaczenie „tylko w Intranecie” i nie liczy się do „Firm z uwagami” |
| BR-FIR-032 | Przy innych rolach „tylko w Intranecie” ustawia się ręcznie | **Zakładając** dodawanie firmy z rolą klient, **kiedy** pracownik nie zaznaczy „tylko w Intranecie”, **wtedy** firma czeka na system matkę i liczy się do uwag; **kiedy** zaznaczy, **wtedy** nie liczy się do uwag |
| BR-FIR-033 | Firma „tylko w Intranecie” łączy się z systemem matką jak każda niezweryfikowana | **Zakładając** firmę „tylko w Intranecie” z NIP-em, **kiedy** nocny przebieg przynosi kartę systemu matki z tym NIP-em, **wtedy** łączy się sama jak w BR-FIR-002; bez NIP-u łączy ją administrator Firm (BR-FIR-005) |
| BR-FIR-034 | Dostawca może być równocześnie producentem | **Zakładając** dostawcę z systemu matki, **kiedy** pracownik nadaje mu rolę producent, **wtedy** to jedna firma z obiema rolami, a dokumenty obu ról są w jednej karcie |
| BR-FIR-035 | Termin ważności ustawia administrator Firm przy rodzaju, także dla zwykłego dokumentu | **Zakładając** administratora Firm, **kiedy** dodaje rodzaj dokumentu producenta „Umowa jakościowa” z terminem ważności, **wtedy** pracownik od razu, bez wdrożenia, dodaje taki dokument z datą „ważny do”, a stan liczy się jak w BR-FIR-016 |
| BR-FIR-036 | Certyfikat to dokument z oznaczeniem rodzaju, bez osobnej ewidencji | **Zakładając** rodzaj „ISO 9001” oznaczony przez administratora jako certyfikat, **kiedy** pracownik dodaje taki dokument, **wtedy** wpis trafia na tę samą listę „Dokumenty” ze znacznikiem „certyfikat”, z tymi samymi wersjami, koszem i stanami ważności, a filtr „certyfikat” pokazuje tylko takie dokumenty |
| BR-FIR-028 (PR-C) | Wymaganie przy kliencie ma parametry zgodne z mechanizmem | **Zakładając** wymaganie z limitem procentowym, **kiedy** ktoś włącza je bez wartości, **wtedy** dostaje odmowę |
| BR-FIR-029 (PR-C) | Wiele razy przy jednym kliencie można włączyć tylko wymaganie powtarzalne | **Zakładając** wymaganie niepowtarzalne włączone u klienta, **kiedy** ktoś włącza je drugi raz, **wtedy** dostaje odmowę |
| BR-FIR-030 (PR-C) | Katalog zmienia tylko administrator Firm, a wycofane wymaganie zostaje u klientów | **Zakładając** wymaganie włączone u klienta, **kiedy** administrator je wycofuje, **wtedy** klient je zachowuje z oznaczeniem „wycofane”, a nowym nie da się go włączyć |

**Rdzeń (PR-A)**, testy w `api/tests/test_contractors.py`, dopisane do kontraktu §10:
- rola `supplier` zapisuje się i sumuje z innymi; dwie karty jednej kartoteki w dwóch rolach to jedna firma;
- `merge` odmawia przy dwóch NIP-ach i przenosi karty, kontakty i atrybuty; wyszukiwanie idzie za `merged_into`;
- `declare_identity_role` przy konflikcie zatrzymuje start;
- `card_attached` przychodzi raz na zmianę, drugi przebieg nic nie wysyła.

**Rdzeń (R7, osobny PR)**: rola `producer` zapisuje się i sumuje z innymi, a karta dostawcy i karta producenta
jednej kartoteki to jedna firma.

## 5. Przykładowa konfiguracja

**Canexpol** (pakiet `canexpol`, praca wdrożenia, poza PR-A–C)
- `apps.json`: dochodzi `"companies"`.
- `configure()`:
  - `COMPANIES_NAME="Firmy"`, `COMPANIES_ROLES="client,supplier,carrier,producer"` (decyzja PM; producent
    od 15.12.2026, ZAD-070);
  - `CONTRACTORS_LEADING_SOURCE="wapro"`;
- Łącznik WAPRO (dziś tylko artykuły: `canexpol/wapro/widoki.py`, `rejestry.py`) potrzebuje widoku kontrahentów:
  - `Provider("wapro", "WAPRO", kind="connector")` i `connector_sinks`;
  - karta na rolę: odbiorca to `client`, dostawca to `supplier`; przewoźnika nadaje pracownik w Firmach (BR-FIR-012);
  - adres w `payload["address"]`;
  - kolumny ról kartoteki WAPRO są niepotwierdzone (zadanie wdrożenia z dostępem do bazy).
- Słowniki startowe w `canexpol.dane_startowe`:
  - opiekunowie: „Dodał(a) i pierwszy kontakt” (dostawca), „Opiekun technologiczny (R&D)”, „Opiekun handlowy” (klient);
  - dokumenty (dostawca), oznaczone jako certyfikat: RSPO (MB, SG, IP, B&C), COSMOS (Certified, Approved), ECOCERT,
    ISO 9001, GMP/ISO 22716, Halal, Kosher, Vegan;
  - dokumenty (dostawca), bez oznaczenia: Oferta / lista surowców, Ankieta dostawcy, Umowa / NDA, Inne;
  - producent: bez opiekunów; rodzaje dokumentów producenta (także certyfikatów) nie są zamknięte w słowniku startowym:
    administrator Firm dodaje i zmienia je w każdej chwili, każdy rodzaj może mieć termin ważności (decyzja PM
    15.12.2026, BR-FIR-035); listę na start podaje Mikołaj Piętka, gdy zechce (nie blokuje kodu ani włączenia);
  - PR-C: katalog wymagań z Z007 (44 pozycje).
- Rola `companies.admin`: Mikołaj Piętka i Paweł Mazek.
- Rola `companies.master_data`: osoby, które aktualizują kontrahentów w WAPRO; kto dokładnie, ustala
  Canexpol (osobne zadanie, nie blokuje kodu). Do tego czasu prośba o dezaktywację jest ukryta.

**FEBO**
- Do czasu włączenia Firm nic się nie zmienia: migracja 0003 dodaje puste pola, zadania tożsamości idą
  do `shell.admin_biz`, sygnały nie mają odbiorców.
- Po włączeniu:
  - `"companies"` w `apps.json`, `CONTRACTORS_LEADING_SOURCE="optima"` (decyzja PM: system matka to Optima);
  - dostępne są wszystkie cztery role, a FEBO wybiera w `COMPANIES_ROLES` (wg Z1 np. `client,carrier`);
  - własne słowniki i osoby z rolą `companies.master_data` (aktualizujące kontrahentów w Optimie).
- Warunek: łącznik kontrahentów Optimy (karta T-56, kontrakt §13) nie istnieje. W kodzie przewoźników
  zasila dziś `logtms`. To praca wdrożenia FEBO przed włączeniem Firm.

## 6. Plan testów i podział na PR

**Testy**
- pytest, rdzeń: lista z końca sekcji 4; migracja 0003 w przód i wstecz; dotychczasowe testy rejestru bez zmian.
- pytest, aplikacja:
  - `apps/companies/src/apps/companies/tests/test_rules.py`: jeden test na BR-FIR; `test_api_shapes.py` jak w Standardach;
  - uprawnienia na każdym punkcie API (user, admin, konto bez roli po odebraniu);
  - „bez ustawień” (BR-FIR-026) i z ustawieniami Canexpolu i FEBO;
  - nocny przebieg z łącznikiem testowym z `sources_kit` (BR-FIR-002, 004, 012, 014);
  - prośba o dezaktywację: powiadomienie do roli master data, ukrycie bez roli i bez systemu matki (BR-FIR-013).
- vitest + axe: lista, karta, dodanie, łączenie, prośba o dezaktywację, słowniki; stan widoczny tekstem.
- Playwright:
  - dodanie firmy z NIP-em i certyfikatem, przebieg łącznika testowego, weryfikacja i powiadomienie;
  - łączenie firmy bez NIP-u; prośba o dezaktywację i wyłączenie w łączniku testowym.
- `make schema` i `make check` na dev Canexpolu (`lab`), bez danych produkcyjnych (niezmiennik 26).

**Kolejność**
1. **PR-A** „Canexpol ZAD-061: rejestr kontrahentów dla Firm”: R1–R6 z kontraktem 1.4.
   Ocena intranet2.0 przed scaleniem.
2. **PR rdzenia R7** „Canexpol ZAD-073: rola producent w rejestrze”: po scaleniu PR-A, przed PR-B.
3. **PR-B** „Canexpol ZAD-061: aplikacja Firmy”: szkielet `apps/companies`, model, API, ekrany, BR-FIR-001…027
   i 031…036. Startuje po scaleniu PR-A i R7.
4. **PR-C** „Canexpol ZAD-061: Firmy, wymagania klientów”: katalog, wymagania przy kliencie, BR-FIR-028…030,
   punkt zaczepienia INCI. Pytania 2 i 3 rozstrzygnięte przed startem.
5. **Wdrożenia** (osobne repozytoria): Canexpol (łącznik kontrahentów WAPRO, ustawienia, słowniki,
   administratorzy), FEBO (łącznik Optimy, gdy włączy Firmy).

## 7. Pytania otwarte do PM

1. Producent: **rozstrzygnięte 15.12.2026** (ZAD-070, odpowiedź Mikołaja Piętki i decyzja PM). Producent to osobna
   rola w Firmach (R7, BR-FIR-031…034), firmę-producenta zakłada się w Intranecie bez systemu matki
   („tylko w Intranecie” domyślnie), a dostawca bywa równocześnie producentem. Ten sam stan „tylko w Intranecie”
   ustawia się ręcznie przy klientach, którzy mogą nie trafić do systemu matki. Dokumenty producenta
   są w słowniku zmienianym przez administratora Firm, z terminem ważności (BR-FIR-035); certyfikat to dokument
   z oznaczeniem rodzaju (BR-FIR-036).
2. Mechanizmy wymagań A–G z Z007 (przy PR-C): stały zbiór w produkcie czy wdrożenie może dodać własny typ?
3. INCI w wymaganiach do czasu usługi Surowców (przy PR-C): parametr ukryty czy wpisywany ręcznie jako tekst?
