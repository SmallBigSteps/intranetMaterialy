<!--
opis: Decyzja: zamknięte zadania 3 miesiące, potem archiwum u administratora; zadania cykliczne zakładają aplikacje, na start żadnych; rdzeń bez zmian.
rodzaj: wynik
zadanie: ZAD-016
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad016ZadaniaZamknieteICykliczne
zmiana: 03.12.2026, zad016ZadaniaZamknieteICykliczne
status: do akceptacji
slowa: zadania, zamknięte, rozstrzygnięte, archiwum, retencja, zadania cykliczne, harmonogram, cron, US-25, makieta, krok 6.3
instancja: canexpol
-->
# Decyzja: zadania zamknięte i cykliczne

Zadanie ZAD-016 (KM-4 Zmiany rdzenia z wdrożenia Canexpol). Decyzja PM Pawła Mazka z 03.12.2026.
Źródło pytań: makieta Intranetu (ZAD-007, krok 6.3) i US-25 z PRD (zadania cykliczne, priorytet Could w BRD §4).

## Ustalenia

| Pytanie | Decyzja |
|---|---|
| Jak długo widać zadania zamknięte? | **3 miesiące** pod filtrem zadań rozstrzygniętych; na domyślnej liście ich nie ma. Tak jak w rdzeniu. |
| Czy jest archiwum? | **Tak, bez zmian w rdzeniu.** Po 3 miesiącach zadanie z historią, komentarzami i przypisaniami trafia do kopii (jeden plik na miesiąc) i znika z tabel roboczych. Przywraca je ręcznie administrator techniczny; użytkownicy archiwum nie przeglądają. |
| Gdzie zostaje ślad dla GMP? | W **dzienniku audytu**, który ma własną retencję, niezależną od archiwizacji zadań. |
| Kto zakłada zadania cykliczne dla ludzi (np. przegląd co N miesięcy)? | **Aplikacja, której zadanie dotyczy**, własnym zadaniem okresowym na harmonogramie rdzenia. Rdzeń nie dostaje ogólnej funkcji „zadanie co N miesięcy dla roli”. |
| Jakie zadania cykliczne na start? | **Żadne.** Ani przegląd danych kontaktowych, ani przegląd certyfikatów dostawców. |

## Uzasadnienie

- **Zamknięte i archiwum bez zmian:** okres 3 miesięcy wystarcza do bieżącej pracy, a to, co musi przetrwać (kto, co i kiedy zdecydował), jest w dzienniku audytu, nie na liście zadań. Zmiana okresu byłaby zmianą rdzenia wspólnego z FEBO bez potrzeby po stronie Canexpolu.
- **Cykliczne w aplikacjach:** termin i treść przeglądu wynikają z danych aplikacji (np. data ważności certyfikatu, data przeglądu procedury), a nie ze stałego kalendarza. Rdzeń daje już to, czego aplikacja potrzebuje: harmonogram zadań okresowych, zmianę godziny przez administratora bez wdrożenia i zapis każdego przebiegu (cicha awaria jest widoczna).
- **Nic na start:** żadna aplikacja planowana na start nie wymaga przeglądu cyklicznego; dodanie go później to zmiana w tej jednej aplikacji.

## Co rdzeń ma dziś (stan `main` z 02.12.2026)

- Archiwizacja rozstrzygniętych zadań: zadanie okresowe codziennie o 3:20, okres 90 dni.
- Harmonogram zadań okresowych: wyrażenie cron albo `daily` / `hourly`, nadpisanie godziny przez administratora, rejestr przebiegów, ostrzeżenie po trzech pominięciach z rzędu.
- Procedury: data następnego przeglądu (domyślnie co 12 miesięcy); po terminie procedura dostaje oznaczenie, zadanie nie powstaje.
- Struktura i kontakty: bez okresowego przeglądu danych.

## Skutki

- **Rdzeń Intranetu: bez zmian.** Brak zadania kodu w KM-4.
- **US-25** w rozumieniu Canexpolu: zadania w tle (synchronizacje, przeliczenia) obsługuje harmonogram rdzenia; zadania cykliczne dla ludzi to wymaganie konkretnej aplikacji, zgłaszane przy jej projektowaniu.
- **Makieta** (`outputs/cnx-KM-1-makieta-html/intranet-canexpol-makieta.html`, krok 6.3): pytanie „Jakie zadania cykliczne mają być na start?” ma odpowiedź „żadne”.

## Na później

- Przegląd certyfikatów dostawców: wymaganie do rozważenia przy aplikacji, która będzie prowadzić dostawców (np. Zamówienia Surowców).
- Przegląd danych kontaktowych co 6 miesięcy: zmiana w aplikacji „Struktura i kontakty” (wspólnej z FEBO), jeśli Canexpol zechce go po starcie.
- Gdyby GMP wymagało wglądu w zamknięte zadania dłużej niż 3 miesiące: najpierw sprawdzić, czy wystarczy dziennik audytu, dopiero potem zmieniać okres w rdzeniu.
