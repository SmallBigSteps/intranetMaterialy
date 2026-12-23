<!--
opis: Notka zadania kodu ZAD-406: https://github.com/SmallBigSteps/intranet/pull/382
rodzaj: wynik
zadanie: ZAD-406
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-406 make schema a indeks gita
zmiana: 23.12.2026, ZAD-406 make schema a indeks gita
status: do akceptacji
instancja: febo
-->
# ZAD-406: make schema a indeks gita (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/382
- Co zmieniono: make schema bierze listę aplikacji z ostatniego commita i z indeksu gita, więc nieaktualny indeks nie gubi aplikacji; folder w apps/, którego git nie zna, zatrzymuje make schema i make lint z komunikatem
- Jak sprawdzić: utworzyć apps/proba/pyproject.toml bez git add i uruchomić make schema: zatrzymuje się z komunikatem o apps/proba
