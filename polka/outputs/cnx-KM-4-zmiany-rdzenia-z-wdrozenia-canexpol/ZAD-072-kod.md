<!--
opis: Notka zadania kodu ZAD-072: https://github.com/SmallBigSteps/intranet/pull/336
rodzaj: wynik
zadanie: ZAD-072
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad028WidokKontrahentowWaproW
zmiana: 15.12.2026, zad028WidokKontrahentowWaproW
status: do akceptacji
instancja: canexpol
-->
# ZAD-072: Wydanie rdzenia v1.2.0 (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/336
- Co zmieniono: Wydanie rdzenia v1.2.0: sekcja w CHANGELOG.md z #335 (rola dostawca, canexpol ZAD-067) i #334 (febo ZAD-381); tag v1.2.0 (obiekt 6cc7ee8) na scaleniu 7806d0fb107288a7977d8746dd04e72e0f08e0a7.
- Jak sprawdzić: git ls-remote --tags git@github.com:SmallBigSteps/intranet.git v1.2.0 wskazuje 7806d0f; make check zielony na lab z pakietem Canexpol (2254 testy backendu, 1108 interfejsu); Release v1.2.0 na GitHubie z treścią sekcji (zakłada release.yml).
