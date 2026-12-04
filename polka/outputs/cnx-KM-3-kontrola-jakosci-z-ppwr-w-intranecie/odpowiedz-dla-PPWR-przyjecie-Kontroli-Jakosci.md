<!--
opis: Odpowiedź dla PPWR: powłoka przyjmie aplikację Kontrola Jakości (z PPWR) od 09.12.2026 na dev, jeśli istnieje repozytorium w formacie produktu; format, instalacja, dane PPWR poza WAPRO, ograniczenia.
rodzaj: wynik
zadanie: ZAD-022
kamien: KM-3 Kontrola Jakości z PPWR w Intranecie
rozmowa: zad022GotowoscPowlokiDlaPpwr
zmiana: 02.12.2026, zad022GotowoscPowlokiDlaPpwr
status: do akceptacji
slowa: PPWR, Kontrola Jakości, lokator, powłoka, gotowość, termin, warunki, repozytorium, apps.json, schemat, WAPRO, łącznik
-->
# Kiedy Intranet przyjmie aplikację Kontrola Jakości z PPWR

**Dla:** projekt PPWR (Dominika Urbaniak, PO). **Od:** projekt intranet, PM Paweł Mazek, 02.12.2026.
**Odpowiada na:** `zalozenia/PPWR-lokator-intranetu.md`, „Co jeszcze otwarte”: kiedy platforma będzie gotowa przyjąć moduł.
**Nazwa:** od 02.12.2026 aplikacja Dominiki Urbaniak nazywa się w Intranecie **„Kontrola Jakości”** (zamiast „KJ 2.0 Domi”);
aplikacja Kamila Lesinskiego to „Ewidencje”, a KJPG zostaje „KJPG”. PPWR jest pozycją w środku Kontroli Jakości, bez własnego kafla.

## Krótko

Powłoka przyjmie aplikację Kontrola Jakości **od 09.12.2026 na środowisku dev** (https://intranet.canexpol.redai.pl),
pod jednym warunkiem po stronie PPWR: **do 09.12.2026 istnieje repozytorium aplikacji w formacie produktu Intranet**.
Kafel na pulpicie, wspólne logowanie i role PPWR wchodzą w zadaniu intranet ZAD-024 (kamień KM-3, 11.12.2026).

## Co do 09.12.2026 robi Intranet

| Co | Gdzie | Termin |
|---|---|---|
| Minimalny pakiet wdrożenia Canexpol i próbna instalacja pustej aplikacji z osobnego repozytorium na dev | projekt wdrożeniowy, ZAD-010 | 09.12.2026 |
| Zasady instalacji aplikacji z osobnego repozytorium | projekt wdrożeniowy, `zalozenia/instalacja-aplikacji-z-osobnego-repozytorium.md` | gotowe 02.12.2026 |
| Odwzorowanie ról PPWR (zgodność/QA, zakupy, handel) na role Intranetu | intranet ZAD-023 | po przesłaniu ról i ekranów przez PPWR |

## Warunki po stronie PPWR

1. **Repozytorium** w organizacji `canexpol` na GitHubie, prywatne, gałąź `main`, zmiany przez PR scalane przez człowieka.
   Klucz aplikacji (nazwa katalogu i etykieta w Django) do ustalenia przy zakładaniu; propozycja: `kontrola_jakosci`.
2. **Format produktu:** katalog główny repozytorium = pakiet aplikacji: część serwerowa z modelami, migracjami,
   testami reguł i manifestem, ekrany w `web/` (React z TypeScriptem), `RULES.md`, `pyproject.toml`.
   Manifest podaje nazwę „Kontrola Jakości”, kafel, role aplikacji i format bazowy (komputer, tablet albo telefon).
   Wzór: aplikacje ogólne w `apps/` repozytorium `SmallBigSteps/intranet` i Płatności FEBO.
3. **Bez własnego logowania i wyglądu:** konta, role, wygląd, zadania, powiadomienia i pliki daje powłoka.
   Makiety PPWR na makiecie Intranetu zostają wzorem ekranów (ustalenie PPWR UST-023).
4. **CI aplikacji** na pełnym składzie (powłoka i wdrożenie z `main`, aplikacja z PR); klucze tylko do odczytu
   do powłoki i do wdrożenia przekazuje PM.
5. **README** z listą zmiennych środowiska aplikacji (sekrety tylko w `.env` środowiska, nie w repozytorium).
6. **Role i ekrany** przesłane do projektu intranet (ZAD-023), żeby zdążyć z KM-3.

## Instalacja (robi wdrożenie, nie PPWR)

Wpis `{"key": "<klucz>", "repo": "git@github.com:canexpol/<repozytorium>.git"}` w liście aplikacji pakietu wdrożenia,
klucz tylko do odczytu na serwerze, `make deploy` na dev. Instalowany jest zawsze najnowszy `main` aplikacji:
scalenie do `main` = nowa wersja na dev. Szczegóły: założenie w projekcie wdrożeniowym (wyżej).

## Dane PPWR poza WAPRO

- Dane opakowaniowe od dostawców, dokumentacja zgodności i dokumenty PPWR są **danymi aplikacji** w jej własnym
  schemacie `app_<klucz>` w bazie Intranetu. Klucze obce tylko do tabel powłoki (np. użytkownicy), nie do innych aplikacji.
- **WAPRO tylko do odczytu i tylko przez łącznik wdrożenia** (widoki `cnx`). Aplikacja nie łączy się z WAPRO sama
  i nic do niego nie zapisuje.
- **Ograniczenie:** łącznika WAPRO na dev jeszcze nie ma (projekt wdrożeniowy ZAD-008, kamień 31.12.2026).
  Do tego czasu ekrany korzystające z WAPRO (komponenty opakowań, dostawy PZ, definicje wyrobów) działają
  w Intranecie na danych przykładowych w aplikacji, bez danych z WAPRO. Listę potrzebnych widoków i kolumn
  (z `zalozenia/wapro-tabele-i-pola-makiety.md` PPWR) przekazujecie do ZAD-008.

## Czego jeszcze nie ma

- Środowisk test i prod (VPS Canexpol): kamień „Środowiska dev i test” projektu wdrożeniowego, 31.12.2026.
  Do tego czasu Kontrola Jakości działa tylko na dev.
- Domknięcia kart przenośności produktu (intranet2.0 ZAD-134, ZAD-135). Nie blokuje to dev: rdzeń działa
  u Canexpol bez aplikacji FEBO od 30.11.2026.
