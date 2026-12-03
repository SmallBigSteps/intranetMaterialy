<!--
opis: Notka z projektu PPWR: narzędzie PPWR będzie modułem Intranetu, dostępnym z kafla Kontrola Jakości (decyzja 29.11.2026); makieta HTML.
rodzaj: zalozenie
rozmowa: zad100UzgodnieniePowlokiZIntranetem
zmiana: 29.11.2026, zad100UzgodnieniePowlokiZIntranetem; 02.12.2026, ZAD-021 (Paweł Mazek): kafel „Kontrola Jakości” zamiast „KJ 2.0 Domi”
status: roboczy
slowa: PPWR, lokator, moduł, logowanie, wygląd, makieta, KJ 2.0 Domi, KJ 2.0, Kontrola Jakości, Ewidencje, KJPG, kafel, menu, pulpit
-->
# Nowy lokator Intranetu: moduł PPWR

**Skąd:** projekt PPWR (dostosowanie opakowań do rozporządzenia UE 2025/40), czat ustaleń, 18.11.2026.

## Co ustalono

Narzędzie projektu PPWR nie będzie osobną aplikacją. Powstanie jako **moduł w Intranecie Canexpol**:

- **wspólne logowanie** — użytkownicy wchodzą tym samym kontem co do reszty intranetu;
- **wspólny wygląd** — ten sam układ i system wizualny co platforma;
- **własny moduł** — PPWR ma swój zakres, ekrany i dane, a platforma daje mu powłokę.

## Miejsce PPWR w Intranecie (decyzja 29.11.2026, nazwa kafla 30.11.2026, zmieniona 02.12.2026)

Decyzja Dominiki Urbaniak (PO projektu PPWR, prowadzi moduł PPWR):

- Na pulpicie i w katalogu aplikacji Intranetu ma być kafel **Kontrola Jakości** (kontrola jakości prowadzona przez Dominikę Urbaniak).
  30.11.2026 kafel nazwano „KJ 2.0 Domi”; od 02.12.2026 (ZAD-021, decyzja PM Pawła Mazka) wraca nazwa „Kontrola Jakości”.
- Nazwy się nie mieszają, bo aplikacja Kamila Lesinskiego (projekt KJ 2.0, rejestry kontroli) ma osobny kafel
  **Ewidencje** (nazwa robocza), a działająca aplikacja KJPG (Mikołaj Piętka) osobny kafel **KJPG**.
- **PPWR jest wewnątrz kafla Kontrola Jakości**, a nie osobnym kaflem na pulpicie.
- Dzisiejszy kafel „PPWR — opakowania” w makiecie Intranetu Canexpol (24.11.2026) przechodzi do kafla Kontrola Jakości.
- Powód: modułem zajmuje się teraz Dominika Urbaniak i ma mieć go pod ręką, razem z pozostałymi sprawami jakości.
- Dla makiety PPWR: bazą jest makieta Intranetu Canexpol z 24.11.2026. Wzorzec z repozytorium produktu
  (makieta 07, wytyczne wyglądu z 19.11.2026) służy tam, gdzie makieta Canexpol czegoś nie rozstrzyga.
  Jeśli makieta Intranetu zmieni się przy akceptacji 02.12.2026, PPWR podmienia tylko nagłówek i menu.

Po stronie Intranetu: kafel Kontrola Jakości jest w makiecie (02.12.2026, z PPWR w środku); zostaje konfiguracja
wdrożenia Canexpol (lista aplikacji, ZAD-020).

## Co to znaczy dla Intranetu

- Platforma (poziom A: logowanie z rolami, pulpit, uruchamianie serwisów) dostaje drugiego lokatora,
  obok modułu „Zamówienia Surowców”. Warto to uwzględnić przy projektowaniu ról, uprawnień i menu.
- Pierwszy punkt kontrolny po stronie PPWR to **makieta HTML modułu, termin 02.12.2026**
  (kamień zgłoszony w projekcie PPWR, czeka na akceptację PM). Makieta powinna używać wyglądu intranetu.
- Moduł PPWR zbiera dane opakowaniowe od dostawców i dokumentację zgodności opakowań.
  Dane PPWR są trzymane poza WAPRO (WAPRO zostaje systemem danych podstawowych).

## Co jeszcze otwarte

- W projekcie PPWR trzeba jeszcze potwierdzić, kto podjął tę decyzję i czy rozstrzyga ona
  „budować czy kupić” moduł PPWR (zadanie w backlogu PPWR).
- Po stronie Intranetu: kiedy platforma będzie gotowa przyjąć moduł. Odpowiedź (ZAD-022, 02.12.2026): od 09.12.2026
  na dev, jeśli istnieje repozytorium aplikacji w formacie produktu; notka `odpowiedz-dla-PPWR-przyjecie-Kontroli-Jakosci.md`
  w outputs KM-3. Role PPWR (zgodność/QA, zakupy, handel) i ekrany modułu przekaże projekt PPWR osobno (ZAD-023).

Źródło po stronie PPWR: koncepcja wdrożenia (plik 06), decyzja architektoniczna ADR-006.
