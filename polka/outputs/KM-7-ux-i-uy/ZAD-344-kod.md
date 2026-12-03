<!--
opis: Notka zadania kodu ZAD-344: https://github.com/SmallBigSteps/intranet/compare/main...zad-344-przyciski-w-trybie-ciemnym?expand=1
rodzaj: wynik
zadanie: ZAD-344
kamien: KM-7 UX i UY
rozmowa: ZAD-344 Przyciski w trybie ciemnym
zmiana: 30.11.2026, ZAD-344 Przyciski w trybie ciemnym
status: do akceptacji
-->
# ZAD-344: Przyciski w trybie ciemnym (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...zad-344-przyciski-w-trybie-ciemnym?expand=1
- Co zmieniono: Powłoka: własne tokeny przycisku nieaktywnego (disabled, on-disabled, disabled-edge) i krawędzi czerwonego po najechaniu (accent-hover-edge). Tryb ciemny: nieaktywny ma tło #333333, napis #a3a3a3 i ramkę #404040; czerwony po najechaniu zostaje czerwony z krawędzią #e7726b (5,1:1 na karcie). Tryb jasny bez zmian. Test kontrastu z nowymi parami, core-ui 2.47, decyzja przyciski-w-trybie-ciemnym-zad344.
- Jak sprawdzić: Na dev po wdrożeniu: tryb ciemny, Płatności bez pliku, 'Wgraj wykaz' ciemniejszy od 'Wybierz plik'; logowanie w ciemnym trybie systemu, najechanie na 'Dalej': przycisk czerwony z jasnoczerwoną ramką. CI: npm test w web z marką FEBO (contrast.test.ts).
