<!--
opis: Obsada roli master data w Firmach dla Canexpolu: tymczasowo Kamil Lesinski, docelowy skład w ZAD-076.
rodzaj: wynik
zadanie: ZAD-068
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad068UstalicUzytkownikowMasterData
zmiana: 17.12.2026, zad068UstalicUzytkownikowMasterData
status: do akceptacji
slowa: master data, companies.master_data, WAPRO, kontrahenci, dezaktywacja, Firmy, role, Kamil Lesinski
instancja: canexpol
-->

# Użytkownicy master data WAPRO (Canexpol)

## Decyzja

Decyzja PM z 17.12.2026: do czasu ustalenia docelowego składu rolę `companies.master_data` w aplikacji Firmy dostaje
w Canexpolu jedna osoba.

| Osoba | Konto (login Intranetu) | Rola | Status |
|---|---|---|---|
| Kamil Lesinski | kamil.lesinski@canexpol.waw.pl | `companies.master_data` | tymczasowo |

## Co to daje

- Po włączeniu Firm przycisk „Poproś o dezaktywację” jest widoczny, bo co najmniej jedna osoba ma rolę master data
  (BR-FIR-013). Bez tej osoby przycisk byłby ukryty.
- Każda prośba o dezaktywację firmy (`companies.deactivation_request`, pilna) trafia do Kamila Lesinskiego: dzwonek
  w Intranecie zawsze, mail według jego ustawień kanałów w powłoce.
- Kamil Lesinski wyłącza firmę w WAPRO; oznaczenie „zgłoszona do dezaktywacji” znika samo po nocnym przebiegu
  łącznika (BR-FIR-014).

## Konfiguracja wdrożenia

- Rolę przypisuje administrator powłoki albo Firm (rola bez `auto_grant`), po włączeniu Firm w Canexpolu.
- Login przyjęty według konta w portalu firmy; jeśli Kamil Lesinski loguje się do Intranetu innym adresem, przypisanie
  idzie na tamto konto.

## Co dalej

- Docelowe osoby, które aktualizują kontrahentów w WAPRO, ustala ZAD-076 (KM-4). Wtedy rola trafia do nich, a o tym,
  czy Kamil Lesinski ją zachowa, decyduje PM.
