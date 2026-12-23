<!--
opis: Notka zadania kodu ZAD-085: https://github.com/canexpol/controllingCanexpolDev/pull/14
rodzaj: wynik
zadanie: ZAD-085
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad085ControllingZdublowanyPrzyciskZamkniecia
zmiana: 23.12.2026, zad085ControllingZdublowanyPrzyciskZamkniecia
status: do akceptacji
instancja: canexpol
-->
# ZAD-085: Controlling: zdublowany przycisk zamknięcia (zmiana w kodzie)

- PR: https://github.com/canexpol/controllingCanexpolDev/pull/14
- Co zmieniono: Ekran Struktura w Controllingu ma jeden przycisk „Zamknij okno” (krzyżyk okna rdzenia); własny przycisk ekranu usunięty, a test sprawdza, że kliknięcie w tło nie zamyka okna. Zmianę wniosło ZAD-063 projektu controlling (PR #14, scalony 17.12.2026); w ZAD-085 potwierdzona testem, bez nowych zmian w kodzie.
- Jak sprawdzić: Controlling › Struktura: kliknięcie linii otwiera okno z jednym krzyżykiem; kliknięcie w tło nie zamyka okna, krzyżyk i Esc zamykają. Testy ekranów Controllingu 23.12.2026 na lab z powłoką v1.5.0: 67 z 67 zielonych.
