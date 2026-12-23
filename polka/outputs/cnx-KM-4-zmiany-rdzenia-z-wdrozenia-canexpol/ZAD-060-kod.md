<!--
opis: Notka zadania kodu ZAD-060: https://github.com/SmallBigSteps/intranet/pull/331
rodzaj: wynik
zadanie: ZAD-060
kamien: KM-4 Zmiany rdzenia z wdrożenia Canexpol
rozmowa: zad060NiezmiennikPocztyLokatorowW
zmiana: 17.12.2026, zad060NiezmiennikPocztyLokatorowW
status: do akceptacji
instancja: canexpol
-->
# ZAD-060: Niezmiennik poczty lokatorów w CLAUDE.md (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/331
- Co zmieniono: Niezmiennik 10 w CLAUDE.md powłoki (wersja 6.9) ma zasadę: lokator wysyła pocztę tylko przez powłokę (notify.send), nigdy własnym SMTP; pilnuje jej reguła BR-NOT-014 z ZAD-056. Wpis 6.9 w docs/decisions/claude-md-changelog.md i notka changelog/canexpol-zad-060-niezmiennik-poczty.md. PR #331 scalony do main 09.12.2026 (commit 0e7313c).
- Jak sprawdzić: Na main: CLAUDE.md, niezmiennik 10, punkt 'A tenant sends mail only through the shell' (BR-NOT-014); docs/decisions/claude-md-changelog.md, wiersz 2026-12-09 | 6.9 | ZAD-060.
