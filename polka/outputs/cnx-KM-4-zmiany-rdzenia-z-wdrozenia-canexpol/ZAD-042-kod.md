<!--
opis: Notka zadania kodu ZAD-042: https://github.com/SmallBigSteps/intranet/pull/322
rodzaj: wynik
zadanie: ZAD-042
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad042KafleDzialuNaPulpicie
zmiana: 09.12.2026, zad042KafleDzialuNaPulpicie
status: do akceptacji
instancja: canexpol
-->
# ZAD-042: Kafle działu na pulpicie (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/322
- Co zmieniono: Pulpit rdzenia: przełącznik Moje zadania / Zadania zespołu, za nim kafle Po terminie, Termin dziś i karta na dziś; nowy kafel Nieprzypisane (zespołu, najstarsze od); liczniki dashboard.mine/team w /api/v1/tasks/counters/; „Moje” = przejęte + przypisane z nazwiska nieprzejęte (lista, pigułka, pulpit). Kontrakty core-tasks 4.23, rules 3.42, core-cockpit 3.25, core-ui 2.52; reguły BR-TSK-030/031, BR-COC-023. Scalone 09.12.2026 (5a08826).
- Jak sprawdzić: Pulpit jako osoba w grupie odbiorców: przełączenie na Zadania zespołu zmienia Po terminie, Termin dziś i kartę na dziś (podpis: kto trzyma / dla: osoba / nieprzypisane), adres /?zakres=zespol; liczby kafli = listy pod linkami; osoba bez grupy: puste stany i nieaktywny przełącznik. make check zielony na ceb25c2 (1909 API + 943 web).
