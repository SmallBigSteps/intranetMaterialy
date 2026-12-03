<!--
opis: Ponowny odbiór wyglądu na dev po ZAD-342–ZAD-348 i ZAD-353: U1–U9 i dymek naprawione, dwie nowe drobne usterki (ZAD-359, ZAD-360), test 08-widths zielony na dev.
rodzaj: wynik
zadanie: ZAD-350
kamien: KM-7 UX i UY
rozmowa: ZAD-350 Ponowny odbiór wyglądu po poprawkach
zmiana: 01.12.2026, ZAD-350 Ponowny odbiór wyglądu po poprawkach
status: do akceptacji
slowa: odbiór, wygląd, U1-U9, dymek powiadomień, tryb ciemny, 1024, telefon, 08-widths, e2e
-->

# ZAD-350 — ponowny odbiór wyglądu po poprawkach

Środowisko: dev (https://dev.febo.redai.pl), main `000bb2f`, 01.12.2026.
Przebieg: Chromium (Playwright 1.55.1), tryb jasny i ciemny, 1440 i 1024 px, telefon 390 px (U6 i dymek).
Konta: `e2e.odbior.*` (zadania, struktura, płatności). Kolory mierzone z wyliczonego stylu, kontrast według WCAG.
Zrzuty (32 pliki, bez danych pracowników): `raw/ZAD-350-zrzuty.zip` na półce projektu.

## Wynik w skrócie

- **Wszystkie usterki U1–U9 z ZAD-308 są naprawione**, dymek powiadomień i panel też.
- **Dwie nowe usterki**, obie drobne i założone w KM-7: **ZAD-359** (Standardy, kolumna Rodzaj w dwóch liniach) i **ZAD-360** (Struktura przy 1024 px, ucięta podpowiedź w polu szukania).
- **Test e2e „card labels…” przechodzi na dev** w tej samej przeglądarce co CI (WebKit, iPad landscape). Ani kod powłoki, ani sam test nie są zepsute. Przyczyna czerwieni w CI leży poza wyglądem i bez logu CI jej nie ustalę.
- W konsoli przeglądarki nie było błędów na żadnym ekranie po zalogowaniu.

## Usterki z ZAD-308

| Nr | Wynik | Co zmierzone | Zrzut |
|---|---|---|---|
| U1 | naprawiona | Zadania przy 1024 px (karty): etykiety pól pisane krojem treści (DM Sans), identyfikatory zostają w kroju stałej szerokości. Oba tryby. | `U1-U2-zadania-1024-*` |
| U2 | naprawiona | Nagłówki kolumn wyrównane do lewej jak treść, przesunięcie 0 px przy 1440 w Zadaniach i Standardach. | `U1-U2-zadania-1440-*`, `standardy-tabela-1440-*` |
| U2b | naprawiona | Kolumna Aplikacja w Zadaniach mieści się w jednej linii. | `U1-U2-zadania-1440-*` |
| U3 | naprawiona przy 1440 | Podpowiedzi w polach szukania mieszczą się: belka (potrzeba 145 px, jest 164), Standardy (129 / 198), Struktura (153 / 412). Przy 1024 px nowa usterka, patrz ZAD-360. | `U3-struktura-szukaj-1024-*` (samo pole) |
| U4 | naprawiona | Płatności, „Wgraj wykaz” nieaktywny. Ciemny: tło #333333, napis #A3A3A3, kontrast 5,01:1. Jasny: #737373 na #FAFAFA, 4,54:1. Wyraźnie słabszy niż „Wybierz plik”, zgodnie z decyzją ZAD-344. | `U4-platnosci-1440-*` |
| U5 | naprawiona | Logowanie, „Dalej” po najechaniu. Ciemny: wypełnienie #D63939 bez zmiany, krawędź #E7726B 1 px, kontrast krawędzi 5,06:1 na #262626 (w spoczynku 3,25:1). Jasny: przyciemnienie do #B63030, 6,08:1. | `U5-logowanie-dalej-hover-*` |
| U6 | naprawiona | Telefon 390 px, oba tryby: szerokość strony 390 px, pusta karta osoby się nie pokazuje. Po wyborze osoby lista znika, karta ma 342 px, jest „Wróć do listy”, a szukanie jest ukryte. Po powrocie lista i szukanie wracają. | bez zrzutu (dane pracowników), opis słowami |
| U7 | naprawiona | Mój profil: adres e-mail łamie się przed „.com”, nie wychodzi poza kolumnę. | `U7-profil-1440-*` |
| U8 | naprawiona | Drugi składnik: okruszki „Intranet FEBO / Mój profil”, tytuł „DRUGI SKŁADNIK LOGOWANIA” z czerwoną kropką i czerwony pas pod nagłówkiem, tak jak na innych ekranach. | `U8-drugi-skladnik-1440-*` |
| U9 | naprawiona | Wejście na stronę logowania nie daje już 403. Odpowiedź 400 przy złym haśle zostaje (decyzja PM). | `U9-logowanie-blad-*` |

Uwaga do U6: Schemat i Widok działu na telefonie mają 429 px i przewijają się w bok. Tak ustalono w decyzji ZAD-346 (pkt 4), więc to nie jest usterka.

## Dymek powiadomień (ZAD-348) i panel (ZAD-353)

| Element | Wynik | Co zmierzone | Zrzut |
|---|---|---|---|
| Nagłówek dymka | naprawiony | „Powiadomienia” i „Oznacz wszystkie” w jednym wierszu, każde w jednej linii. 1440, 1024 i 390 px, oba tryby. | `dymek-1440-*`, `dymek-1024-*`, `dymek-390-*` |
| Szerokość | naprawiona | 380 px przy 1440 i 1024. Na telefonie cała szerokość ekranu (390 px od lewej krawędzi). Brak przewijania w bok. | jw. |
| Pozycje | naprawione | Treść zawija się, nic nie jest ucięte, pod treścią „Aplikacja · godzina” albo „· data”. | `dymek-pozycje-*` |
| Panel boczny | zgodny z decyzją | Ciemny #0A0A0A, jasny #262626. | widać na każdym zrzucie |

Konta odbioru nie mają powiadomień. Pozycje dymka sprawdziłem na podstawionej odpowiedzi listy powiadomień, tylko w przeglądarce, bez zapisu na dev. Treści na zrzutach `dymek-pozycje-*` są więc przykładowe.

## Nowe usterki

| Zadanie | Co | Pomiar |
|---|---|---|
| ZAD-359 Standardy: Rodzaj w jednej linii | Wartości „procedura krokowa” i „dokument opisowy” łamią się na dwie linie. To krótkie wartości, a reguła 3 z ZAD-342 każe trzymać je w jednej linii. | Kolumna ma 161 px przy 1440, oba tryby. Kolumna Rodzaj nie ma oznaczenia jednej linii. Zrzut `standardy-tabela-*`. |
| ZAD-360 Struktura: podpowiedź szukania 1024 | Przy 1024 px podpowiedź „Imię, nazwisko, dział…” w polu szukania jest ucięta. | Potrzeba 177 px, pole ma 134 px, oba tryby. Zrzut `U3-struktura-szukaj-1024-*` (samo pole, bez danych). |

## Test e2e „card labels are in the text face, identifiers stay monospace”

- Plik `e2e/paths/08-widths.spec.ts`, dziś linia 113 (w zgłoszeniu ZAD-346 było :106).
- Uruchomiony na dev w **WebKit** (projekt „tablet”, iPad gen 7 landscape, tak jak w CI), kontem `e2e.odbior.struktura`: **przechodzi**. Test telefonu 375/390 z tego pliku też przechodzi.
- Ekrany Zadania oraz Struktura i role przy 768, 1024 i 1280 px wyglądają zgodnie z testem. Kod powłoki i test są w porządku.
- **Wniosek:** czerwień w CI bierze się prawdopodobnie z danych albo środowiska CI (zasiane konto administratora struktury, czas logowania), a nie z wyglądu. Bez PR.
- **Propozycja:** puścić CI jeszcze raz na aktualnym main. Jeśli dalej będzie czerwono, wkleić log z CI, wtedy wskażę dokładną przyczynę.

## Pytania do decyzji

1. **Nagłówki tabel:** wersaliki Poppins 700 z odstępem 0,52 px mają widoczne przerwy w niektórych parach liter (np. „ST AN” w „STAN”). Zostawiamy, czy zmniejszyć odstęp liter?
2. **Etykieta źródła w dymku:** pod pozycją z samej powłoki widać surowy klucz „shell” zamiast nazwy, np. „Intranet”. Podstawiłem go w danych przykładowych, ale powłoka naprawdę używa tego klucza. Poprawić?

## Uwagi do kont i bezpieczeństwa

- Konta `e2e.odbior.*` na dev zostają do zamknięcia ZAD-350.
- Przy pierwszym uruchomieniu testu e2e plik diagnostyczny Playwrighta zapisał stan formularza logowania razem z hasłem konta `e2e-struktura`. Plik został usunięty, a kolejne przebiegi szły bez plików diagnostycznych. **Zalecenie:** zmienić hasło tego konta i odnotować to w zakładce Dostępy.
