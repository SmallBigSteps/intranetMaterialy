<!--
opis: Notka zadania kodu ZAD-039: https://github.com/SmallBigSteps/intranet/pull/327
rodzaj: wynik
zadanie: ZAD-039
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad039ZadaniaWWyszukiwarcePo
zmiana: 09.12.2026, zad039ZadaniaWWyszukiwarcePo
status: do akceptacji
instancja: canexpol
-->
# ZAD-039: Zadania w wyszukiwarce po tytule (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/327
- Co zmieniono: Wyszukiwarka znajduje zadania także po tytule (otwarte i zamknięte, bez archiwum, tylko widoczne przez visible_to, ze stanem, do 20 wyników z dopiskiem „Pokazano 20 z N”, do 3 podpowiedzi). Reguła BR-TSK-032, core-search 3.10, core-tasks 4.24; scalone w main jako PR #327 (4c0bffb).
- Jak sprawdzić: W wyszukiwarce wpisać fragment tytułu zadania: zadanie ze stanem w grupie Zadania, także zamknięte, bez zarchiwizowanych; konto bez dostępu nie widzi zadania ani w wynikach, ani w podpowiedziach; ZAD-n zarchiwizowanego znajduje się jak dotąd. make check zielony na 31aefc5.
