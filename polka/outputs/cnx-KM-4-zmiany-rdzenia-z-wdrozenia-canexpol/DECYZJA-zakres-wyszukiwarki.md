<!--
opis: Decyzja o zakresie wyszukiwarki Intranetu w pierwszej wersji: osoby, zadania po tytule i numerze, załączniki po nazwie i rodzaju dokumentu, w granicach uprawnień; bez treści dokumentów i numerów wewnętrznych.
rodzaj: wynik
zadanie: ZAD-015
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad015ZakresWyszukiwarkiIntranetu
zmiana: 03.12.2026, zad015ZakresWyszukiwarkiIntranetu
status: do akceptacji
slowa: wyszukiwarka, search, osoby, zadania, załączniki, pliki, uprawnienia, telefon służbowy, numer wewnętrzny, makieta
instancja: canexpol
-->
# Decyzja: zakres wyszukiwarki w pierwszej wersji

Zadanie ZAD-015 (KM-4 Zmiany rdzenia z wdrożenia Canexpol). Decyzja PM Pawła Mazka z 03.12.2026.
Źródło pytania: makieta Intranetu (ZAD-007, krok 4.1). Pole wyszukiwania zapowiadało „ludzi i zadania”, a makieta szukała tylko ludzi.

## Stan rdzenia przed decyzją

Wyszukiwarka rdzenia (`main`, 03.12.2026) znajduje aplikacje z katalogu, procedury Standardów i zadania wyłącznie po numerze (ZAD-n).
Osób nie znajduje: Struktura i kontakty zapowiada je w manifeście, ale nie zgłasza ich do indeksu. Plików nie znajduje wcale.

## Ustalenia

| Co szukamy | Decyzja |
|---|---|
| Osoby | **Tak.** Po imieniu i nazwisku, stanowisku, dziale, mailu i telefonie służbowym. Bez nieobecności, przełożonego i danych prywatnych. Wynik widzi ten, kto ma dostęp do Struktury i kontaktów. |
| Zadania | **Tak, po tytule i numerze.** Tylko zadania, które dana osoba widzi na swojej liście. |
| Załączniki | **Tak, po nazwie pliku i rodzaju dokumentu.** W wyniku widać, do czego plik jest przypięty; otwiera się w aplikacji, do której należy. |
| Pliki osobowe i poufne | **Jak pozostałe, w granicach uprawnień** (także imiennej zgody). Bez dostępu nie widać ani wyniku, ani nazwy pliku. |
| Treść dokumentów, pytania zwykłymi słowami | **Poza pierwszą wersją.** Osobna decyzja firmy: dostawca AI, umowa powierzenia, zasady wysyłki danych. |
| Numer wewnętrzny | **Nie ma.** Canexpol nie używa numerów wewnętrznych; kontakt to telefon służbowy (komórkowy). Rdzeń go nie ma, więc bez zmiany rdzenia. |
| Podpowiedź w polu | „Szukaj osoby, zadania, dokumentu…” |

## Uzasadnienie

- **Osoby, zadania i załączniki** to rzeczy, których pracownik szuka na co dzień. Dziś musiałby wiedzieć, w której aplikacji leżą, albo znać numer zadania.
- **Uprawnienia są granicą wyszukiwarki.** Wyszukiwarka nie może pokazać niczego, czego osoba nie otworzyłaby sama. To zasada kontraktu wyszukiwarki rdzenia i dotyczy też samych nazw plików.
- **Bez treści dokumentów:** kontrakt rdzenia zakazuje indeksowania treści plików. Szukanie w treści i pytania zwykłymi słowami wymagają decyzji o dostawcy AI i o danych, więc nie blokują startu.
- **Bez numerów wewnętrznych:** Canexpol ich nie ma, a rdzeń świadomie trzyma tylko telefon komórkowy.

## Skutki

- **Rdzeń Intranetu: trzy zmiany**, każda osobnym PR według zasad PR Canexpolu do rdzenia (ZAD-027):
  - ZAD-038 Osoby w wyszukiwarce: Struktura i kontakty zgłasza osoby do indeksu z polami jak wyżej.
  - ZAD-039 Zadania w wyszukiwarce po tytule: wyszukiwanie zadań po tytule, nie tylko po numerze.
  - ZAD-040 Załączniki w wyszukiwarce po nazwie: pliki po nazwie i rodzaju dokumentu, z uprawnieniami i imienną zgodą; dotyka danych wspólnych, więc przed scaleniem ocena intranet2.0.
  - Przed każdą z nich: sprawdzenie najnowszego `main`, otwartych PR i planu intranet2.0, bo zmiana może już powstawać.
- **Aplikacje Canexpolu** (Kontrola Jakości, Ewidencje, KJPG) zgłaszają swoje obiekty do wyszukiwarki same, według kontraktu rdzenia. To praca tych aplikacji, nie tego zadania.
- **Makieta** (`outputs/cnx-KM-1-makieta-html/intranet-canexpol-makieta.html`) poprawiona 03.12.2026: podpowiedź „Szukaj osoby, zadania, dokumentu…”, krok 4.1 opisuje ten zakres, telefon służbowy zamiast numerów wewnętrznych (lista, karta osoby, edycja własnych danych, kroki 4.3 i 4.4), wnioski scenariusza uzupełnione. Makieta nadal pokazuje wyniki tylko dla osób.

## Na później

- Szukanie w treści dokumentów i pytania zwykłymi słowami: po decyzji firmy o dostawcy AI i umowie powierzenia.
- Ekran wyników wyszukiwania z podziałem na osoby, zadania i dokumenty w makiecie, gdy powstaną zmiany w rdzeniu.
