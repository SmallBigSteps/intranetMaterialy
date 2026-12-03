<!--
opis: Notka zadania kodu ZAD-356: https://github.com/SmallBigSteps/intranet/commit/0eca01e
rodzaj: wynik
zadanie: ZAD-356
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-356 Testy plików Compose w make test
zmiana: 01.12.2026, ZAD-356 Testy plików Compose w make test
status: do akceptacji
-->
# ZAD-356: Testy plików Compose w make test (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/commit/0eca01e
- Co zmieniono: make test montuje tylko do odczytu oba pliki Compose i deploy/ pod /repo; testy BR-JOB-018 i przekierowania poczty szukają plików obok api/ (CI) albo w /repo (tests/repository_kit.py), brak pliku = błąd z powodem; prod.py czytany względem api/. Gałąź zad-356-pliki-compose-w-make-test, PR do założenia: https://github.com/SmallBigSteps/intranet/pull/new/zad-356-pliki-compose-w-make-test
- Jak sprawdzić: Na dev: make test DEPLOYMENT_DIR= DEPLOYMENT= — 1636 zaliczonych, 0 błędów; make test z wdrożeniem — testy test_mail_redirect i test_job_worker_stop zielone (pozostałe błędy to ZAD-355 i niestabilny test_jobs_health).
