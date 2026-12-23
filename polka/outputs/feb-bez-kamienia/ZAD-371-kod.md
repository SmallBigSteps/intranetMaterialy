<!--
opis: Notka zadania kodu ZAD-371: https://github.com/SmallBigSteps/intranet/pull/357
rodzaj: wynik
zadanie: ZAD-371
rozmowa: ZAD-371 Odczyt zgłoszeń dla aplikacji
zmiana: 18.12.2026, ZAD-371 Odczyt zgłoszeń dla aplikacji
status: do akceptacji
instancja: febo
-->
# ZAD-371: Odczyt zgłoszeń dla aplikacji (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/357
- Co zmieniono: Funkcja core.feedback.api.reports_for_application: aplikacja czyta numer ZGL, rodzaj, stan i daty swoich zgłoszeń za okres, bez treści; kontrakt core-feedback 1.4 §8.1, reguła BR-FBK-013
- Jak sprawdzić: pytest tests/rules/test_fbk.py -k br_fbk_013
