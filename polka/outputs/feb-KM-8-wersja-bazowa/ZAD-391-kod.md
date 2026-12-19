<!--
opis: Notka zadania kodu ZAD-391: https://github.com/SmallBigSteps/intranet/pull/new/zad-391-pulpit-bez-pustych-kafelkow
rodzaj: wynik
zadanie: ZAD-391
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-391 Pulpit bez pustych kafelków
zmiana: 17.12.2026, ZAD-391 Pulpit bez pustych kafelków
status: do akceptacji
instancja: febo
-->
# ZAD-391: Pulpit bez pustych kafelków (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-391-pulpit-bez-pustych-kafelkow
- Co zmieniono: Pulpit ukrywa puste kafelki: Zadania zespołu i Nieprzypisane u osoby bez grupy, Wskaźniki roli gdy nic nie pokazują. Pole „Pokaż puste kafelki” pod rzędem kafelków, wybór zapamiętany przy koncie (empty_tiles_shown). Reguła BR-COC-024, core-cockpit 3.28, rules 3.47, decyzja puste-kafelki-zad391. Commit e8b04d0.
- Jak sprawdzić: Na dev: 1) konto bez grupy: pulpit bez kafelków zespołu i bez Wskaźników roli; 2) zaznaczyć „Pokaż puste kafelki”: kafelki wracają, po odświeżeniu i na innym urządzeniu wybór zostaje; 3) konto w grupie: Zadania zespołu i Nieprzypisane widoczne, także z zerami.
