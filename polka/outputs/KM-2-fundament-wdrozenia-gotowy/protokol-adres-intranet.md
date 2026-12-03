<!--
opis: Protokół sprawdzenia adresu intranet.canexpol.redai.pl po realizacji przez redAi; brama nginx i ustawienia rdzenia zostają w ZAD-032.
rodzaj: wynik
zadanie: ZAD-034
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: km2FundamentWdrozeniaGotowy
zmiana: 02.12.2026, km2FundamentWdrozeniaGotowy
status: do akceptacji
slowa: adres, intranet.canexpol.redai.pl, DNS, HTTPS, certyfikat, app1, nginx, brama
-->
# Adres intranet.canexpol.redai.pl: protokół sprawdzenia

Sprawdzenie: 02.12.2026, po informacji, że redAi zrealizowało zgłoszenie.

## Wynik sprawdzenia

| Punkt | Stan |
|---|---|
| DNS intranet.canexpol.redai.pl | wskazuje na wejście redAi (to samo co app1) |
| Certyfikat HTTPS | wystawiony na intranet.canexpol.redai.pl, ważny do 28.02.2027 (odnawiany przez redAi) |
| Ruch do lab | dochodzi do nginx na lab, port 80 |
| app1.canexpol.redai.pl | działa bez zmian, prowadzi do logowania Reklamacji |
| Rdzeń Intranetu na lab (ZAD-030) | działa w Compose, brama kontenerów na 127.0.0.1:8080, 6 usług zdrowych |

Część redAi jest zrobiona. Pod nowym adresem odpowiada dziś jeszcze aplikacja Reklamacji
(odpowiedź „Bad Request (400)”), bo nginx na lab ma tylko jeden blok `server` (app1, domyślny).

## Co zostało po stronie projektu (ZAD-032)

1. Kopia konfiguracji nginx na lab, potem osobny blok `server` dla intranet.canexpol.redai.pl → 127.0.0.1:8080
   (nagłówki `Host`, `X-Forwarded-Proto`, limit wielkości plików jak w rdzeniu).
2. Ustawienia rdzenia w `/srv/intranet-dev/rdzen`: dopisać adres do `DJANGO_ALLOWED_HOSTS`
   i `DJANGO_CSRF_TRUSTED_ORIGINS` (https), `PUBLIC_BASE_URL` = https://intranet.canexpol.redai.pl;
   dziś są tylko adresy lokalne.
3. Sprawdzenie z zewnątrz: strona główna, logowanie, API, app1 dalej do Reklamacji, 8 aplikacji lab bez zmian.
