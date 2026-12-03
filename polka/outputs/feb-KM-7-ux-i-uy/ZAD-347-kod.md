<!--
opis: Notka zadania kodu ZAD-347: https://github.com/SmallBigSteps/intranet/pull/new/zad-347-poprawki-ekranow-konta-i-logowania
rodzaj: wynik
zadanie: ZAD-347
kamien: KM-7 UX i UY
rozmowa: ZAD-347 Poprawki ekranów konta i logowania
zmiana: 30.11.2026, ZAD-347 Poprawki ekranów konta i logowania
status: do akceptacji
-->
# ZAD-347: Poprawki ekranów konta i logowania (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-347-poprawki-ekranow-konta-i-logowania
- Co zmieniono: U9: nowy adres sprawdzenia sesji (zawsze 200, user albo null), start powłoki z niego, więc ekran logowania nie zostawia 403 w konsoli; /accounts/me/ i 400 przy złym haśle bez zmian; kontrakt core-accounts 3.16. U8: ekran Drugi składnik logowania z nagłówkiem ekranu (okruszki, tytuł z kropką, pas) i kartami. U7: e-mail na profilu łamie się tylko po @ albo przed kropką.
- Jak sprawdzić: Na dev po scaleniu: 1) wylogowany, /logowanie z otwartą konsolą: brak 403 (po złym haśle zostaje 400, zgodnie z decyzją); 2) profil przy 1440 px: adres e-mail w jednej linii albo złamany przy @/kropce; 3) Profil › Drugi składnik logowania: okruszki System › Mój profil › Drugi składnik logowania, tytuł z kropką, czerwona linia. CI: pytest test_auth (3 nowe testy session/), vitest.
