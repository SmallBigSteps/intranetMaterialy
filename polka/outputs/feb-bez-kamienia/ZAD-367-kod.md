<!--
opis: Notka zadania kodu ZAD-367: https://github.com/SmallBigSteps/intranet/pull/360
rodzaj: wynik
zadanie: ZAD-367
rozmowa: ZAD-367 Automatyczne wystawianie main na dev
zmiana: 18.12.2026, ZAD-367 Automatyczne wystawianie main na dev
status: do akceptacji
instancja: febo
-->
# ZAD-367: Automatyczne wystawianie main na dev (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/pull/360
- Co zmieniono: Dev sam wystawia main po każdym scaleniu: timer systemd co 5 minut (deploy/dev-auto.sh, make dev-auto-on/off), gałęzi nie rusza, nieudanego commita nie ponawia, bez makiety LogTMS; kontrakt sesji 1.8, decyzja 4.0, CLAUDE.md 6.12. Powiadomienia o awarii: narzędzie portalu „Wystawianie na dev”.
- Jak sprawdzić: Na dev: systemctl list-timers intranet-dev-auto.timer, sudo journalctl -u intranet-dev-auto, cat ~/.local/state/intranet-dev-auto/stan (wynik=ok). Po kolejnym scaleniu dev ma nowy commit w ciągu 5 minut, brama https://dev.febo.redai.pl odpowiada 200. W portalu ekran Wystawianie na dev (po włączeniu w Moduły).
