<!--
opis: Notka zadania kodu ZAD-361: https://github.com/SmallBigSteps/intranet/pull/new/zad-361-odstep-liter-wersalikow
rodzaj: wynik
zadanie: ZAD-361
kamien: KM-7 UX i UY
rozmowa: ZAD-361 Nagłówki tabel: odstęp liter
zmiana: 01.12.2026, ZAD-361 Nagłówki tabel: odstęp liter
status: do akceptacji
-->
# ZAD-361: Nagłówki tabel: odstęp liter (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/new/zad-361-odstep-liter-wersalikow
- Co zmieniono: Wersaliki w całym systemie: tracking-caps 0,02 em zamiast 0,04 em i text-rendering: geometricPrecision obok każdego użycia (przerwa 'ST ATUS' wynikała z zaokrąglania pozycji liter). core-ui 2.49 §2.2, decyzja odstep-liter-wersalikow-zad361, gałąź zad-361-odstep-liter-wersalikow (commit 5c837bc).
- Jak sprawdzić: Po wdrożeniu na dev: Zadania i Płatności, oba tryby, 1440 i 1024 px; 'STATUS', 'WGRAJ WYKAZ', 'PRZYPISANE' bez przerw i w jednej linii w kolumnach. Przed PR sprawdzone na dev z nałożonym wariantem: Zadania, Standardy, Płatności bez wyjścia poza kolumnę; vitest 751/751, brand-lint OK.
