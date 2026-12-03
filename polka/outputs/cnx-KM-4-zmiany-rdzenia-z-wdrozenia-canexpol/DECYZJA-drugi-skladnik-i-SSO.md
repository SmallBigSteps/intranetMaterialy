<!--
opis: Decyzja o logowaniu: kod z aplikacji tylko dla administratorów, bez zapamiętywania urządzenia, SSO w kolejnym etapie; rdzeń bez zmian.
rodzaj: wynik
zadanie: ZAD-011
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad011DecyzjaDrugiSkladnikI
zmiana: 03.12.2026, zad011DecyzjaDrugiSkladnikI
status: do akceptacji
slowa: logowanie, drugi składnik, TOTP, SSO, Entra ID, D-05, P-02, zapamiętaj urządzenie, makieta, ARCHITECTURE
instancja: canexpol
-->
# Decyzja: drugi składnik i SSO

Zadanie ZAD-011 (KM-4 Zmiany rdzenia z wdrożenia Canexpol). Decyzja PM Pawła Mazka z 02–03.12.2026.
Źródło pytań: makieta Intranetu (ZAD-007, kroki 1.1–1.2) i założenia produkcyjne P-02 / D-05.

## Ustalenia

| Pytanie | Decyzja |
|---|---|
| Kod 6 cyfr z aplikacji czy SSO na start? | Na start **bez SSO**: konto Intranetu z hasłem, kod z aplikacji tylko dla ról, które go wymagają. |
| Kto podaje kod z aplikacji (TOTP)? | Według decyzji o rolach (intranetwdrozeniecanexpol, ZAD-005): **administrator techniczny i biznesowy** (Kamil, Paweł Mazek). Role operacyjne logują się hasłem. |
| Kiedy SSO kontem firmowym Canexpol (Entra ID)? | **Kolejny etap.** Termin ustala IT Canexpol (Kamil) po pierwszym kwartale eksploatacji (D-05). |
| Czy zostaje „Zapamiętaj to urządzenie na 30 dni”? | **Nie.** Kod przy każdym logowaniu osoby z rolą wymagającą TOTP; sesja trwa 12 godzin. |

## Uzasadnienie

- **Bez SSO na start:** rdzeń ma gotowe miejsce na drugi sposób logowania (wymienialny mechanizm logowania, pole na identyfikator konta firmowego), więc SSO dojdzie później bez przebudowy logowania. Start nie czeka na konfigurację po stronie Microsoft.
- **Kod tylko dla administratorów:** ich konta mają największe uprawnienia. Włączenie kodu dla kolejnej roli to ustawienie w panelu, bez wdrożenia.
- **Bez zapamiętywania urządzenia:** kod podają na start dwie osoby, więc koszt jest mały; zapamiętanie na 30 dni osłabiłoby ochronę właśnie tych kont. Rdzeń tego nie ma, a dodanie wymagałoby zapisu w przeglądarce, wbrew zasadzie rdzenia, że nie trzyma swoich danych w przeglądarce.

## Skutki

- **Rdzeń Intranetu: bez zmian.** Obecne zachowanie (kod na roli, przy każdym logowaniu, kody zapasowe, sesja 12 h) odpowiada decyzji. Brak zadania kodu w KM-4.
- **Makieta** (`outputs/cnx-KM-1-makieta-html/intranet-canexpol-makieta.html`) poprawiona 03.12.2026: Marta loguje się hasłem, krok z kodem pokazany jako wariant administratora, bez pola „Zapamiętaj to urządzenie”, scenariusz 1.1–1.2 i wnioski zaktualizowane.
- **Architektura wdrożenia** (intranetwdrozeniecanexpol, `ARCHITECTURE.md`): sekcje 8, 10 i 13 zaktualizowane o tę decyzję.

## Na później

- Przy SSO: zapamiętywanie urządzenia i drugi składnik po stronie konta firmowego (Microsoft), nie Intranetu.
- Przy SSO albo wcześniej: przegląd ról administratora kont i pełnego dziennika, które na start działają bez kodu (ryzyko opisane w decyzji ZAD-005).
