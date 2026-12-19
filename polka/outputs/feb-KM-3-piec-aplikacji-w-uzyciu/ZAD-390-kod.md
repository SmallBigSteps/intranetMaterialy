<!--
opis: Notka zadania kodu ZAD-390: https://github.com/SmallBigSteps/intranet/pull/new/zad-390-oddanie-bez-ponownego-podjecia
rodzaj: wynik
zadanie: ZAD-390
kamien: KM-3 Pięć aplikacji w użyciu
rozmowa: ZAD-383 Zadania: podejmowanie i historia
zmiana: 15.12.2026, ZAD-383 Zadania: podejmowanie i historia
status: do akceptacji
instancja: febo
-->
# ZAD-390: Oddanie bez ponownego podjęcia (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-390-oddanie-bez-ponownego-podjecia
- Co zmieniono: Szczegóły zadania: „Oddaj do grupy” przy zadaniu, które było już u osoby przy wejściu, nie podejmuje go z powrotem; decyzja o podjęciu przy wejściu zapada raz. Test vitest, 900/900.
- Jak sprawdzić: Na dev: wejść w zadanie podjęte wcześniej przez siebie, kliknąć „Oddaj do grupy” — zadanie zostaje wolne (bez ponownego podjęcia), komunikat „Zadanie wróciło do puli.”
