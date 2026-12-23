<!--
opis: Notka zadania kodu ZAD-404: https://github.com/SmallBigSteps/intranet/pull/383
rodzaj: wynik
zadanie: ZAD-404
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-404 Komunikat przy wzajemnym poszerzeniu
zmiana: 23.12.2026, ZAD-404 Komunikat przy wzajemnym poszerzeniu
status: do akceptacji
instancja: febo
-->
# ZAD-404: Komunikat przy wzajemnym poszerzeniu (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/383
- Co zmieniono: Komunikat odmowy przy wzajemnym poszerzeniu ról mówi, że droga do wszystkich danych powstałaby dopiero razem z drugą, też odrzuconą aplikacją. Aplikacja z odrzuconym manifestem nie zostawia po sobie zadeklarowanych automatów i powiadomień, a jej automaty nie ruszają z harmonogramu, dopóki manifest nie będzie poprawny (BR-JOB-019). Ręczny start zostaje.
- Jak sprawdzić: Testy reguł: api/tests/rules/test_coc.py i api/tests/rules/test_job_schedule.py.
