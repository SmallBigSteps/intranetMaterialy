<!--
opis: Decyzja: producent osobną rolą w Firmach, stan „tylko w Intranecie”, rola w rdzeniu osobnym PR (ZAD-073), dokumenty (certyfikat jako dokument z oznaczeniem) w zmiennym słowniku z terminem ważności; zmiany w specyfikacji ZAD-061
rodzaj: wynik
zadanie: ZAD-070
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad070PotwierdzicProducentaZMikolajem
zmiana: 15.12.2026, zad070PotwierdzicProducentaZMikolajem
status: do akceptacji
slowa: producent, firmy, companies, tylko w Intranecie, niezweryfikowana, WAPRO, Surowce, Mikołaj Piętka
instancja: canexpol
-->

# Producent w aplikacji Firmy: decyzja

Pytanie 1 ze specyfikacji Firm (ZAD-061, sekcja 7): czy producent to powiązanie dostawcy w Surowcach (A),
osobna rola w Firmach (B) czy coś innego (C).

## Odpowiedź Mikołaja Piętki (15.12.2026)

- Wariant B: w Firmach mają być także producenci.
- Większości producentów nie ma w WAPRO; to informacja do dokumentacji, certyfikatów i ich dokumentów.
  Zwykle nie mają opiekunów i nie wprowadza się ich NIP-u.
- Klienci mają wymagania do produktów i własne dokumenty. Trzeba móc dodawać klientów, których nie ma w WAPRO
  i którzy mogą do niego nie trafić (projekt nie musi przejść).
- Dostawca może być równocześnie producentem.
- Rozwiązanie zastępcze, gdyby B bardzo mieszało: producenci tylko w aplikacji laboratoryjnej. Nie przyjęte.

Mail źródłowy: `raw/2026-12-15-mikolaj-pietka-producent-w-firmach.md`.

## Decyzje PM (Paweł Mazek, 15.12.2026)

| Nr | Decyzja |
|:---|:---|
| D1 | Producent to osobna rola w Firmach (czwarta, obok klienta, dostawcy i przewoźnika). Firmę-producenta zakłada się w Intranecie bez integracji z systemem matką. |
| D2 | Przy dodawaniu firmy spoza systemu matki wybiera się stan: „tylko w Intranecie” (bez uwag, nikt nie czeka na system matkę) albo „czeka na <system matkę>” (jak dotychczasowa „niezweryfikowana”, liczy się do „Firm z uwagami”). |
| D3 | Rola producent ustawia „tylko w Intranecie” domyślnie; przy pozostałych rolach trzeba to zaznaczyć ręcznie. |
| D4 | Firma „tylko w Intranecie”, która pojawi się w systemie matce z tym samym NIP-em, łączy się sama; bez NIP-u łączy ją administrator Firm. |
| D5 | Rola „producent” wchodzi do rdzenia osobnym małym PR po scaleniu PR-A (ZAD-069), przed aplikacją Firmy (PR-B), żeby PR-A i jego test nie wracały do poprawki. |
| D6 | Dokumenty i certyfikaty (także producenta) muszą być elastycznie modyfikowane, z terminem ich ważności: administrator Firm dodaje i zmienia ich rodzaje w każdej chwili, bez wdrożenia, a termin ważności może mieć każdy rodzaj, nie tylko certyfikat. |
| D7 | Certyfikat to dokument z oznaczeniem „certyfikat” przy rodzaju, a nie osobna ewidencja, żeby nie dublować informacji: jedna lista „Dokumenty” na karcie, jeden słownik, te same wersje, kosz i stany ważności; zaznaczenie „certyfikat” domyślnie włącza termin ważności. |

Dostawca, który jest też producentem, to jedna firma z dwiema rolami (działa już według R2 i BR-FIR-012).

## Zmiany w specyfikacji Firm (ZAD-061, 15.12.2026)

Kopia sprzed zmiany: `storage/backups/ZAD-061-specyfikacja-aplikacji-firmy.md.bak-20261215-zad070` w portalu.

| Miejsce | Zmiana |
|:---|:---|
| 1. Cel i zakres | rola producent w PR-B; dwa stany firmy niezweryfikowanej; z „Poza zakresem” zniknął producent w Surowcach |
| 2. Rdzeń | nowa sekcja R7 (rola `producer`, migracja 0004, osobny PR), wiersz w tabeli migracji |
| 3.2–3.4 | metryka uwag pomija „tylko w Intranecie”; `COMPANIES_ROLES` zna `producer`; pole `local_only` w `company` |
| 3.5–3.7 | filtr `local_only`, pole `localOnly` przy dodaniu, kafel „Producenci”, znaczniki stanu, przełącznik w formularzu; makieta: producent zostaje w Firmach |
| 4. Reguły | BR-FIR-001 z dwoma stanami; nowe BR-FIR-031…034; test rdzenia R7 |
| 5. Konfiguracja | Canexpol: `COMPANIES_ROLES` z `producer`; producent bez opiekunów; FEBO: cztery role do wyboru |
| 6. Kolejność | PR R7 (ZAD-073) po PR-A, przed PR-B; PR-B obejmuje BR-FIR-031…034 |
| 7. Pytania | pytanie 1 rozstrzygnięte |
| 1, 3.4, 3.6, 4, 5 (D6, D7) | słownik `document_kind` z polem `has_expiry` (termin ważności tak/nie), `valid_until` dla każdego rodzaju z terminem; nowa BR-FIR-035; słowniki producenta bez listy zamkniętej na start; `is_certificate` tylko jako znacznik i filtr, zakładka „Dokumenty” z jedną listą, nowa BR-FIR-036 |

## Skutki poza Firmami

- **Surowce:** bez zmiany kierunku. Surowiec wskazuje dostawcę i producenta jako firmy z rejestru; producent to
  firma z rolą producent. Osobnej kartoteki producentów w Surowcach nie ma.
- **Backlog:** ZAD-073 „Rola producent w rdzeniu” (kod, KM-4, czeka na ZAD-069).

## Do ustalenia (nie blokuje kodu)

- Lista startowa rodzajów dokumentów i certyfikatów producenta: od Mikołaja Piętki, gdy zechce. Po D6 nie blokuje
  ani kodu, ani włączenia Firm, bo administrator Firm dopisuje rodzaje sam.
- Zmiana stanu „tylko w Intranecie” na karcie firmy niezweryfikowanej (np. projekt klienta jednak przechodzi
  do WAPRO): w specyfikacji jako propozycja, do potwierdzenia przy akceptacji.
