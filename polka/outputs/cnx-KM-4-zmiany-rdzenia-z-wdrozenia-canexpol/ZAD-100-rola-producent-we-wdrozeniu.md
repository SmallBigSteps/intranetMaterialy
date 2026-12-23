<!--
opis: Wynik ZAD-100: rola producent włączona w Firmach w pakiecie wdrożenia Canexpolu (PR #30, commit 9b00210), dowód z testu ZAD-113 na dev.
rodzaj: wynik
zadanie: ZAD-100
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad100FirmyRolaProducentWe
zmiana: 21.12.2026, zad100FirmyRolaProducentWe
status: do akceptacji
slowa: Firmy, companies, COMPANIES_ROLES, producent, producer, pakiet wdrożenia, dev Canexpol
instancja: canexpol
-->

# ZAD-100: Firmy, rola producent we wdrożeniu Canexpolu

## Skąd zadanie

Test ZAD-098 (PR-B2, ekrany aplikacji Firmy) wykazał, że domyślne role Firm to klient, dostawca i przewoźnik,
a pakiet wdrożenia Canexpolu nie ustawiał `COMPANIES_ROLES`. Dodanie producenta (decyzja ZAD-070) kończyło się
komunikatem „Ta rola nie jest włączona w tym wdrożeniu: producent”.

## Co zmieniono

Zmiana jest w pakiecie wdrożenia Canexpolu, nie w rdzeniu Intranetu. Weszła razem z włączeniem Firm na dev
(zadanie ZAD-041 projektu wdrożenia):

| Pozycja | Wartość |
|---|---|
| PR | https://github.com/canexpol/intranetWdrozenieCanexpolDev/pull/30 |
| Commit | 9b00210 |
| Ustawienie | `COMPANIES_ROLES=client,supplier,carrier,producer` |

## Dowód z dev (test ZAD-113, 20.12.2026)

| Miejsce | Wynik |
|---|---|
| Filtr listy Firm | klient, dostawca, przewoźnik, producent |
| Karta firmy, pole „Role” | te same cztery |
| Formularz „Dodaj firmę” | te same cztery |
| API `enabledRoles` | client, supplier, carrier, producer |
| Konfiguracja w kontenerze | `config.roles()` = client, supplier, carrier, producer |

## Uwagi

- Kafel „Producenci” pokazuje 0 firm, bo WAPRO Mag nie oznacza tej roli. Rolę nadaje się ręcznie na karcie firmy.
- W rdzeniu nic nie zmieniamy: domyślne role Firm zostają bez producenta, a każde wdrożenie włącza własne role w pakiecie.
