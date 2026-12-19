<!--
opis: Retest poprawek P14, P15, P17 i BR-FIR-014 w PR-B2 (commit 07f0213): wszystkie punkty OK, nowa niska uwaga B13, werdykt gotowe do PR.
rodzaj: wynik
zadanie: ZAD-105
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad074prbaplikacjafirmyTester
zmiana: 19.12.2026, zad074prbaplikacjafirmyTester
status: do akceptacji
slowa: firmy, PR-B2, retest, P14, P15, P17, BR-FIR-014, role, kosz, konto usunięte, system matka, e2e, make check
instancja: canexpol
-->

# Retest PR-B2: P14, P15, P17 i BR-FIR-014 (commit 07f0213)

Gałąź `canexpol/zad-074-firmy-ekrany`, commit 07f0213 (zawartość kopii testowej na lab sprawdzona: drzewo plików
identyczne z 07f0213). Osobny stos `cnx-zad074t`, pakiet Canexpolu z `companies`,
`COMPANIES_ROLES=client,supplier,carrier,producer`. Kod i gałąź bez zmian, bez push i PR. Zrzuty: `12-zrzuty/`
(punkty P14, P15, P17, BR014; regresja z przedrostkiem `R-`). Logi: `12-make-check.log`, `12-e2e.log`.

## Werdykt

**Gotowe do PR.** Wszystkie 5 punktów zlecenia sprawdzone w przeglądarce i w odpowiedziach serwera, wynik OK.
Jedna nowa uwaga **B13 (niska, ekran)**: zakładka systemu matki pokazuje „Stan w WAPRO Mag: aktywna” przy firmie,
której karty już nie ma w pliku. Serwer liczy to dobrze, myli tylko jedna etykieta na zakładce. PR nie musi na nią
czekać. Można ją poprawić w tym PR albo zapisać na później. Decyzja PM.

## Tabela punktów

| Punkt | Wynik | Dowód |
|---|---|---|
| 1. P14 dokumenty i opiekun roli odebranej | OK | P14-* (14 zrzutów), API |
| 2. P15 firma w koszu bez wglądu w kosz | OK | P15-* (6 zrzutów), API |
| 3. P17 „konto usunięte” | OK | P17-* (4 zrzuty), API |
| 4. BR-FIR-014 nocny przebieg | OK | BR014-* (8 zrzutów), stan w bazie |
| 5. Regresja, make check, e2e Firm | OK | R-* (22 zrzuty), logi 12-* |

## 1. P14: dokumenty i opiekun roli odebranej

Dane: firma „T105 Klient i Dostawca” (klient + dostawca, tylko w Intranecie). Rodzaj dokumentu „T105 Ankieta
dostawcy” tylko dla roli dostawcy, 2 wersje: v1 sprzed 40 dni, v2 z terminem sprzed 5 dni. Do tego certyfikat
bez przypisanej roli, ważny 200 dni, i opiekun rodzaju „T105 Opiekun zakupów” (rola dostawcy) w osobie Adeli.

| Krok | Przed | Po zdjęciu roli dostawcy | Po przywróceniu |
|---|---|---|---|
| Dokumenty na karcie | ankieta v2 „wygasł”, cert „ważny”, „Pokaż poprzednie wersje (1)” | tylko cert, bez przycisku wersji | ankieta v2 i v1 (1), cert |
| Opiekunowie | handlowy + zakupów (Adela) | tylko handlowy | handlowy + zakupów (Adela) |
| Uwagi na liście (API) | „T105 Ankieta dostawcy: wygasł”, flagged = tak | brak uwag, flagged = nie | jak przed |
| Filtr „wygasły” / „Z uwagami” (API) | 1 / 1 | 0 / 0 | 1 / 1 |
| Kafle Dostawcy / Z uwagami | 4 / 63 | 3 / 62 | 4 / 63 |
| Plik ankiety v1, v2 (adres wprost) | 200 | 404 „Nie ma takiego dokumentu.” | 200 |
| Plik certyfikatu | 200 | 200 | 200 |

Dodatkowo po zdjęciu roli:
- Zmiana roli w „Dane i kontakty” (pole „dostawca” + „Zapisz zmiany”) bez okna potwierdzenia.
- API karty: role [klient], opiekunowie roli dostawcy: brak.
- Administrator Firm też widzi tylko certyfikat. Usunięcie ankiety v2 i jej plik dają mu 404.
- Usunięcie opiekuna zakupów przez API: 404 „Ta firma nie ma opiekuna tego rodzaju.”
- Ekran „Z uwagami” nie pokazuje tej firmy.
- Historia: „Zmiana ról … klient, dostawca → klient”, po przywróceniu drugi wpis „klient → klient, dostawca”.
  Bez surowych kodów.

Zrzuty: P14-przed-dokumenty, P14-przed-opiekunowie, P14-lista-przed, P14-zdjecie-roli, P14-bez-roli-dokumenty,
P14-bez-roli-dokumenty-admin, P14-bez-roli-opiekunowie, P14-lista-bez-roli, P14-historia-bez-roli,
P14-przywrocenie-roli, P14-po-przywroceniu-dokumenty, P14-po-przywroceniu-opiekunowie, P14-lista-po-przywroceniu,
P14-historia-po-przywroceniu.

## 2. P15: firma w koszu

| Kto | Ekran pod adresem firmy w koszu | Odpowiedź serwera | „Przywróć” (POST) |
|---|---|---|---|
| Pracownik | „Firma została usunięta. Nie ma jej na liście ani w wyszukiwaniu.” + „Wróć do listy firm” | 410 tylko `detail` | 403 |
| Master data | jak pracownik | 410 tylko `detail` | 403 |
| Administrator Firm | „Ta firma jest w koszu. Przeniesiona do kosza 19.12.2026 przez Adela Administratorka…” + „Przywróć firmę” | 410 z wpisem kosza | dostępne |

Szczegóły:
- 410 dla pracownika i master data: `{"detail":"Firma została usunięta."}`, bez kto/kiedy/kosza. Tak samo
  odpowiadają podadresy karty: historia, dokumenty, kontakty, kandydaci do łączenia.
- POST przywrócenia od pracownika: 403 „To może zrobić tylko administrator Firm.”
- Administrator: 410 z wpisem kosza (kto usunął, czy może przywrócić), nagłówek ekranu = nazwa firmy, jak dotąd.
- Nieistniejący adres, wszystkie trzy role: ekran „Nie ma takiej firmy” z przyciskiem powrotu, API 404
  „Nie ma takiej firmy.”
- Konsola: tylko komunikaty przeglądarki o odpowiedziach 410/404, oczekiwane.

**Nagłówek „FIRMA”: w porządku.** Tekst nagłówka to „Firma”, wielkie litery robi styl. Ścieżka: „Firmy ← FIRMA”.
To ten sam ogólny nagłówek co na ekranie „Nie ma takiej firmy” i przy wczytywaniu. Nie zdradza nazwy firmy z kosza,
a o to w P15 chodzi. Propozycja kosmetyczna, nie błąd: tytuł „Firma usunięta”, spójny z komunikatem.

Zrzuty: P15-user-kosz, P15-master-kosz, P15-admin-kosz, P15-user-nieistniejaca, P15-master-nieistniejaca,
P15-admin-nieistniejaca.

## 3. P17: konto usunięte

- Firma z wpisem konta zanonimizowanego: „Zmiana danych · … · konto usunięte”. Treść komentarza jest
  „[zanonimizowane]”, bo anonimizacja czyści też treść. To znane ograniczenie rdzenia, nie część P17.
- Firma „T98 Klient i Dostawca”, osoba w zmianie: „Zmiana opiekuna … opiekun (Opiekun handlowy): przypisany konto
  usunięte” i „zdjęty konto usunięte”.
- Odpowiedź API historii dla pracownika i administratora: 0 wystąpień `anon-`, „konto usunięte” 1 i 2 razy.
  Na ekranie (historia i opiekunowie) 0 wystąpień `anon-`.
- Uwaga B12 z retestu 10 jest tym samym zamknięta.

Zrzuty: P17-user-historia-zapamietana, P17-admin-historia-zapamietana, P17-user-historia-t98-klient-dostawca,
P17-admin-historia-t98-klient-dostawca.

## 4. BR-FIR-014: karta firmy zgłoszonej do dezaktywacji znika z pliku

Dane: firma „T105 Drogeria Do Zamknięcia” dodana z NIP i zweryfikowana nocnym przebiegiem (karta WAPRO Mag
E2E-72703). Potem prośba o dezaktywację („Firma zamyka sklepy (test ZAD-105)”). Następny przebieg nocny dostaje
plik bez tej karty. Wykonano dwa razy, na dwóch świeżych zestawach danych, z tym samym wynikiem.

| Co | Przed nocą | Po nocy |
|---|---|---|
| Przebieg nocny | — | zakończony powodzeniem, bez błędu |
| Karta: stan | „zgłoszona do dezaktywacji”, ramka z osobą i datą | „zweryfikowana w WAPRO Mag”, „nieaktywna”, bez ramki |
| Znacznik prośby (API karty) | jest | brak (`deactivationRequest` null), `isActive` false |
| Powiązanie z WAPRO Mag | aktywne | nieaktywne, z datą zniknięcia z pliku |
| Lista bez nieaktywnych / z „Pokaż nieaktywne” | wiersz ze znacznikiem | 0 / 1 wiersz „nieaktywna” |
| Historia | dodanie, weryfikacja, prośba | + „Dezaktywacja w systemie matce · WAPRO Mag” |

Wpis historii po nocy (pracownik i master data):
- „Dezaktywacja w systemie matce · … · WAPRO Mag prośba o dezaktywację: powód: Firma zamyka sklepy (test ZAD-105),
  zgłoszono: 19.12.2026, 12:19, zgłosił(a): Felicja Firmowa → —”.

Zrzuty: BR014-przed-karta, BR014-po-user-karta, BR014-po-user-historia, BR014-po-user-lista-nieaktywne,
BR014-po-master-karta, BR014-po-master-historia, BR014-po-master-lista-nieaktywne, BR014-po-zakladka-wapro.

### B13 (niska, ekran): zakładka WAPRO Mag mówi „aktywna” o karcie, której nie ma w pliku

Kroki:
1. Firma zweryfikowana w WAPRO Mag, prośba o dezaktywację.
2. Przebieg nocny z plikiem bez jej karty.
3. Karta firmy, zakładka „WAPRO Mag”.

Oczekiwane: stan karty w systemie matki „nieaktywna” albo „nie ma jej już w pliku WAPRO Mag”, spójnie
z nagłówkiem karty.

Faktyczne: zielone „Stan w WAPRO Mag: aktywna” przy „Ostatnio odczytana 19.12.2026, 12:27”. Nagłówek karty mówi
„nieaktywna”. Zrzut: BR014-po-zakladka-wapro.

Przyczyna: zakładka bierze stan tylko z ostatniego odczytu karty, a pomija to, że powiązanie jest nieaktywne i ma
datę zniknięcia z pliku. Dla porównania karta wyłączona w pliku (pole aktywności = nie) pokazuje „nieaktywna”
poprawnie. Serwer działa dobrze: BR-FIR-014 przechodzi.

Zakres poprawki: jeden warunek na zakładce systemu matki, plus test ekranu.

## 5. Regresja

### Punkty z retestu 10 (szybkie przejście)

| Punkt | Wynik |
|---|---|
| B1 dwu- i trzykrotne „Dodaj” | ✔ po 1 żądaniu POST i 1 firmie |
| B2 historia po polsku (ekran, łączenie, API trzech ról) | ✔ 0 surowych śladów w 5 historiach, łączenie bez podwojenia |
| B3 testy ekranów | ✔ w make check (vitest 1352/1352) |
| B5 „Wczytywanie…” przy wolnym serwerze | ✔ 1× „Wczytywanie…”, 0× „Nic tu nie ma” |
| B6 lista przy pisaniu | ✔ 50 wierszy i kafle zostają, 7 znaków = 1 żądanie |
| B7 kafle | ✔ Wszystkie 66, Klienci 63, Dostawcy 5, Przewoźnicy 1, Producenci 1, Z uwagami 63 |
| B8 konto bez roli Firm | ✔ „Nie masz dostępu do Firm” na liście, „nowa”, „słowniki” |
| B9 niezapisane zmiany | ✔ 5 rund, okno przy wyjściu, Wstecz, odświeżeniu, „Wyjdź bez zapisywania” |
| B11 powód prośby | ✔ jedna kropka na karcie, bez „.,” w historii |

Liczby kafli różnią się od retestu 10 (61 firm), bo doszły firmy testowe P14 i BR-FIR-014.

B9, jedna uwaga do własnego skryptu testu, nie do aplikacji. Krok „Wstecz” w starszym skrypcie cofa poza aplikację,
na stronę sprzed jej wczytania. Przeglądarka pokazuje wtedy własne ostrzeżenie (beforeunload), a skrypt kończy się
błędem nawigacji. Tak samo było przy reteście 10, kod ostrzeżenia w 07f0213 się nie zmienił. Właściwy przypadek,
czyli Wstecz w obrębie aplikacji, sprawdza osobny test i przechodzi:
- okno „Masz niezapisane zmiany”, a „Wróć do karty” zostawia wpisaną wartość;
- odświeżenie daje ostrzeżenie przeglądarki;
- „Wyjdź bez zapisywania” prowadzi na listę i zostawia wcześniej zapisaną wartość;
- bez zmian wyjście odbywa się bez okna.

### make check (07f0213, pakiet Canexpolu)

| Część | Wynik |
|---|---|
| Lint | All checks passed |
| pytest | 2490 passed, 6 skipped, pokrycie 93,14% (próg 80%) |
| vitest | 94 pliki, 1352 testy, wszystkie zielone |
| Kod wyjścia | 0 (19 min 22 s) |

### e2e

- 30 passed, 1 failed, 1 did not run.
- Firmy 9/9, w tym nowe przypadki: dokumenty roli odebranej, komunikat kosza dla pracownika, zmiana przy koncie
  usuniętym.
- Jedyny czerwony: `paletyzacja.spec.ts:103`. Ten sam test pada na `main`, poza zakresem Firm.

## Rdzeń wspólny z FEBO

Zmiany 07f0213 dotyczą tylko `apps/companies` oraz opisu API i wspólnych typów (nowa odpowiedź 410 karty).
Wdrożenie bez `companies` w `apps.json` nie ładuje tych tras, więc jego zachowanie się nie zmienia.

## Dane testowe i założenia

- Konta testowe: pracownik Felicja Firmowa (rola Firm użytkownika), master data, administratorka Firm Adela.
- „Dziś” = 19.12.2026. Terminy dokumentów liczone względem tej daty.
- Nocny przebieg uruchomiony na osobnej tabeli testowej, żeby nie ruszać kart ze ścieżki e2e.
- Po teście stos testowy i dane tymczasowe usunięte. Kopie `zad074` i `zad074-e2e` nietknięte.
