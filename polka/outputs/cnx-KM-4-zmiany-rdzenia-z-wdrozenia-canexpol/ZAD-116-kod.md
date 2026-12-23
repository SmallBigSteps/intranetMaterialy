<!--
opis: Notka zadania kodu ZAD-116: https://github.com/SmallBigSteps/intranet/pull/377
rodzaj: wynik
zadanie: ZAD-116
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad116FirmyModelWymaganKlientow
zmiana: 21.12.2026, zad116FirmyModelWymaganKlientow
status: do akceptacji
instancja: canexpol
-->
# ZAD-116: Firmy: model wymagań klientów (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/377
- Co zmieniono: Firmy: katalog wymagań klientów (kategorie, grupy, wymagania sześciu stałych rodzajów) i wymagania włączone przy kliencie z parametrami, BR-FIR-028…030; gałąź scalona z main po ZAD-111, ZAD-117…121 i ZAD-125, migracja wymagań przenumerowana na 0003.
- Jak sprawdzić: make check na dev Canexpol: lint i typy zielone, 2607 testów API zielonych, 1396 testów ekranów zielonych; jedyny czerwony test API dotyczy właściciela procesu w kopii wdrożenia (poza zakresem). Testy Firm, audytu, seed i Standardów po scaleniu ZAD-125: 358 zielonych.
