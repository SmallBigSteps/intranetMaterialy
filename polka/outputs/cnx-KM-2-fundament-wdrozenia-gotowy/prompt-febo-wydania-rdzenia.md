<!--
opis: Gotowe polecenie dla rozmowy intranet2.0 (FEBO): wydania rdzenia (szablon PR, CHANGELOG, docs/wydania.md) i skrypty deploy/ pod tag pakietu wdrożenia.
rodzaj: wynik
zadanie: ZAD-025
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad025PlanWersjiRdzenia
zmiana: 04.12.2026, zad025PlanWersjiRdzenia (adnotacja: wykonane)
status: do akceptacji
slowa: prompt, FEBO, intranet2.0, wydanie, tag, changelog, szablon PR, deploy, rdzen.wersja
instancja: canexpol
-->
# Polecenie dla rozmowy intranet2.0 (portal FEBO)

> **Wykonane 03.12.2026** przez intranet2.0 w ZAD-368 (PR #315 i #316). PM zmienił przy tym format tagu pakietu
> na `vRRRR-MM-DD.n` i listę niewydanych zmian na pliki `changelog/<gałąź>.md`. Obowiązujący opis: `docs/wydania.md`
> w repozytorium rdzenia i `plan-wersji-rdzenia.md` obok. Polecenia nie wklejać ponownie.

Do wklejenia w nowej rozmowie zadania w projekcie intranet2.0. Wszystko poniżej linii to treść polecenia.

---

Zadanie: **wydania rdzenia Intranet**. Repozytorium `SmallBigSteps/intranet`, gałąź `main`.

## Kontekst

Rdzeń jest wspólny dla dwóch wdrożeń: FEBO i Canexpol. Na `main` trafia około 130 PR miesięcznie, a repozytorium
nie ma ani jednego tagu, listy zmian ani szablonu opisu PR. Dziś `deploy/wdroz.sh <env> <tag>` buduje z tagu
**rdzenia**, a pakiet wdrożenia i aplikacje bierze z najnowszego `main`. Tag rdzenia oznacza więc całe wdrożenie
jednej firmy, a `.github/workflows/release.yml` po tagu `v*` buduje obraz z pakietem FEBO.

PM (Paweł Mazek) ustalił 02–03.12.2026 plan wersji rdzenia. Twoje zadanie to wprowadzić go do repozytorium.
Zrób to w dwóch PR.

## Ustalenia (nie zmieniaj ich bez PM)

1. **Tag rdzenia oznacza tylko rdzeń** i jest wspólny dla FEBO i Canexpolu. Wersję tego, co działa u firmy,
   oznacza tag w repozytorium jej pakietu wdrożenia. Pakiet wskazuje rdzeń w pliku `rdzen.wersja` w swoim
   katalogu głównym (dwie linie: `tag=vX.Y.Z` i `commit=<pełny SHA>`).
2. **Numeracja `vX.Y.Z`:**
   - X: zmiana łamiąca zgodność (nowe obowiązkowe ustawienie, zmiana formatu pakietu lub aplikacji, migracja bez powrotu, usunięta funkcja);
   - Y: nowe funkcje zgodne wstecz;
   - Z: same poprawki.

   Pierwsze wydanie to `v1.0.0`. Tagu nie przesuwa się ani nie usuwa.
3. **Wydania na żądanie z limitem.** Wydanie robi się, gdy zajdzie którekolwiek z poniższych:
   - Z od razu przy poprawce bezpieczeństwa albo błędzie blokującym produkcję;
   - Y, gdy wdrożenie potrzebuje funkcji z `main`;
   - X osobnym wydaniem po scaleniu zmiany łamiącej;
   - najpóźniej 2 tygodnie od poprzedniego wydania, gdy na `main` są niewydane zmiany.

   Wydanie robi strona, która go potrzebuje (intranet2.0 albo Canexpol). Numeracja jest wspólna. Tag stawia się tylko na `main` z zielonym `make check`, przed numerem trzeba zrobić `git fetch --tags`.
4. **Lista zmian:**
   - szablon opisu PR z sekcją „Wpływ na wdrożenia”, obowiązkową w każdym PR;
   - plik `CHANGELOG.md` po polsku, na górze z sekcją „Niewydane”, do której każdy PR dopisuje jedną linię z numerem PR;
   - sekcja wydania ma trzy grupy: „Zmiany łamiące” (każda z instrukcją dla wdrożeń), „Nowe funkcje”, „Poprawki”;
   - ta sama treść trafia do opisu Release na GitHubie.
5. **Przebieg wydania:**
   - rozmowa przygotowuje gałąź `wydanie/vX.Y.Z`: przenosi „Niewydane” pod numer i datę, porównuje z opisami PR od ostatniego tagu i sprawdza `make check`;
   - PR zakłada i scala Paweł Mazek;
   - tag nadaje człowiek. **Rozmowy nie wysyłają tagów**, nie zakładają PR i nie scalają.
6. **Starsze wydania:** wspierane jest tylko najnowsze. Wyjątek to poprawka bezpieczeństwa albo błąd blokujący produkcję u wdrożenia na poprzedniej wersji głównej:
   - powstaje gałąź `wydanie/X.x` od ostatniego tagu tej linii;
   - poprawka idzie tam i na `main`;
   - wychodzi wydanie Z.

   Starą linię utrzymuje się 30 dni od wydania nowej wersji głównej.

## PR 1: proces wydań (bez zmian w kodzie)

Gałąź `zad-xxx-wydania-rdzenia` (numer zadania z Twojego backlogu).

1. `.github/pull_request_template.md` z tym układem:
   ```
   ## Co i dlaczego
   <1–2 zdania>. Zadanie: <instancja> ZAD-xxx.

   ## Wpływ na wdrożenia
   - Rodzaj: łamiąca / funkcja / poprawka
   - Łamie zgodność: tak/nie (<co przestaje działać po staremu>)
   - Co musi zrobić wdrożenie: nic / <ustawienie, zmiana pakietu, krok przy aktualizacji>
   - Migracja bazy: tak/nie (odwracalna: tak/nie)
   - Nowe lub zmienione ustawienia: tak/nie (<nazwy>)

   ## Przegląd drugiej strony
   tak/nie — <obszar: logowanie, role, format aplikacji, dane wspólne, CI i testy>

   ## make check
   <zielony>, <liczba testów>, commit <skrót>

   ## Jak sprawdzić
   <co uruchomić albo kliknąć>
   ```
2. `CHANGELOG.md` w katalogu głównym:
   - krótki wstęp z odesłaniem do `docs/wydania.md`;
   - sekcja „Niewydane” z trzema pustymi grupami;
   - bez przepisywania historii sprzed pierwszego wydania. Pierwsza sekcja wydania `v1.0.0` powstanie w osobnej gałęzi wydania z jednym zdaniem „Pierwsze wydanie: stan rdzenia na <data>”.
3. `docs/wydania.md` (po polsku, styl `docs/decisions/`) z ustaleniami 1–6, tabelą przebiegu wydania i przykładem `rdzen.wersja`.
4. Wpis w `00-INDEKS.md`.
5. Zasada w `CLAUDE.md` rdzenia dla agentów: każdy PR wypełnia „Wpływ na wdrożenia” i dopisuje linię w „Niewydane” `CHANGELOG.md`. Agent nie tworzy ani nie wysyła tagów.
6. Jeśli CI ma kontrolę opisu PR albo plików dokumentacji, dopasuj ją. Nowej kontroli w CI nie dodawaj w tym PR, tylko zaproponuj ją w opisie.

## PR 2: skrypty pod tag pakietu wdrożenia

Osobna gałąź, po scaleniu PR 1. Ta zmiana dotyka ścieżki produkcyjnej FEBO (niezmiennik 37: test i prod wdraża człowiek), dlatego najpierw opisz plan zmian w rozmowie i poczekaj na zgodę PM.

1. `deploy/wdroz.sh <test|prod> <tag-pakietu>`:
   - przełącza kopię pakietu (`INTRANET_DEPLOYMENT_DIR`) na tag pakietu;
   - czyta `rdzen.wersja`;
   - przełącza kopię rdzenia na wskazany tag;
   - sprawdza, że tag wskazuje podany commit i leży na `main`. Przy niezgodności przerywa z nazwaną przyczyną;
   - obrazy dostają tag pakietu;
   - zapis `/srv/intranet/<env>.wersja` i `.historia` podaje tag pakietu i tag rdzenia;
   - aplikacje z osobnych repozytoriów nadal z `main` (bez zmian).
2. `deploy/wycofaj.sh`: powrót do poprzedniego tagu pakietu. Zasada się nie zmienia: cofa obrazy, nie bazę.
3. `.github/workflows/release.yml`: tag rdzenia nie buduje już obrazu z pakietem FEBO. Zaproponuj, gdzie przenieść budowanie obrazu FEBO (np. automat w `febo-intranet-wdrozenie` po tagu pakietu) i jak tag rdzenia tworzy Release z sekcją `CHANGELOG.md`.
4. `docs/wdrozenie-test-prod.md`: krok 5 opisuje tag pakietu. „Nowa wersja aplikacji = nowy tag pakietu”.
5. Testy skryptów (jeśli są w `tools/` albo `e2e/`) oraz próba na kopii, bez dotykania testu i produkcji FEBO.
6. W opisie PR: lista kroków, które FEBO musi zrobić u siebie (plik `rdzen.wersja` w `febo-intranet-wdrozenie`, pierwszy tag pakietu, zmiana polecenia wdrożenia).

## Czego nie robisz

- Nie tworzysz ani nie wysyłasz tagów, nie zakładasz PR, nie scalasz i nie wysyłasz na `main`.
- Nie wdrażasz na test ani prod.

## Wynik

Dla każdego PR podaj link do założenia PR, gotowy opis według nowego szablonu i wynik `make check`.
Na koniec napisz w 3–5 zdaniach, co zostaje do zrobienia po stronie FEBO i czy coś w ustaleniach koliduje z obecnym procesem wdrożeń FEBO.
