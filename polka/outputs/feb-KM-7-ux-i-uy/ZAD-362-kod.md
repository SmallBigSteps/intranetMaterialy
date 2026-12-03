<!--
opis: Notka zadania kodu ZAD-362: https://github.com/SmallBigSteps/intranet/pull/new/zad-362-dymek-nazwa-zrodla
rodzaj: wynik
zadanie: ZAD-362
kamien: KM-7 UX i UY
rozmowa: ZAD-362 Dymek: nazwa źródła powłoki
zmiana: 01.12.2026, ZAD-362 Dymek: nazwa źródła powłoki
status: do akceptacji
-->
# ZAD-362: Dymek: nazwa źródła powłoki (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-362-dymek-nazwa-zrodla
- Co zmieniono: Dymek powiadomień i karta Powiadomienia na pulpicie podpisują źródło powłoki nazwą systemu z wdrożenia (Intranet FEBO) zamiast surowego 'shell'; nieznany klucz nie pokazuje podpisu, zostaje godzina. Wspólna funkcja dla obu miejsc, test komponentu dymka (gałąź zad-362-dymek-nazwa-zrodla, commit c8a88fc).
- Jak sprawdzić: Po scaleniu na dev: dzwonek w nagłówku i karta Powiadomienia na pulpicie; pozycja wysłana przez samą powłokę ma pod tytułem 'Intranet FEBO · godzina', nigdzie nie widać 'shell'. Lokalnie: vitest src/notify, src/dashboard, src/ui (79 zielonych).
