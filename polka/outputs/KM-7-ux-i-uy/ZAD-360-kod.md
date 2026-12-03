<!--
opis: Notka zadania kodu ZAD-360: https://github.com/SmallBigSteps/intranet/pull/new/zad-360-podpowiedz-szukania-1024
rodzaj: wynik
zadanie: ZAD-360
kamien: KM-7 UX i UY
rozmowa: ZAD-360 Struktura: podpowiedź szukania 1024
zmiana: 01.12.2026, ZAD-360 Struktura: podpowiedź szukania 1024
status: do akceptacji
-->
# ZAD-360: Struktura: podpowiedź szukania 1024 (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-360-podpowiedz-szukania-1024
- Co zmieniono: Pole szukania w Strukturze (widok Lista) nie jest węższe niż pole filtra (224 px). Przy 1024 px przyciski Rozwiń wszystkie i Zwiń schodzą do drugiego wiersza, a podpowiedź mieści się w całości. Przy 1280 i 1440 px bez zmian. Nowy test e2e mierzy podpowiedź przy 1024, 1280 i 1440 px.
- Jak sprawdzić: Po scaleniu na dev: Struktura i kontakty, Lista, okno 1024 px, jasny i ciemny tryb. Podpowiedź Imię, nazwisko, dział… widoczna w całości, przyciski pod polem. Przy 1440 px pole i przyciski w jednym wierszu jak dotąd.
