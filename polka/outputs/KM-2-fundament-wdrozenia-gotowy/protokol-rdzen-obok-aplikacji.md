<!--
opis: Protokół podpięcia rdzenia Intranetu pod intranet.canexpol.redai.pl na lab obok 9 aplikacji: brama nginx, porty, PostgreSQL bez portu, limity pamięci, sprawdzenie z zewnątrz.
rodzaj: wynik
zadanie: ZAD-032
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad032LabRdzenObokAplikacji
zmiana: 02.12.2026, zad032LabRdzenObokAplikacji
status: do akceptacji
slowa: lab, nginx, brama, intranet.canexpol.redai.pl, porty, postgresql, limity pamięci, compose, aplikacje lab
-->
# Rdzeń Intranetu obok aplikacji na lab (ZAD-032)

**Data:** 02.12.2026 · **Maszyna:** lab (canexpol-lab) · **Rdzeń:** projekt Compose `canexpol-intranet` (ZAD-030)

## Wynik w skrócie

| Kryterium | Stan |
|---|---|
| Intranet pod https://intranet.canexpol.redai.pl | działa: strona, `/healthz`, logowanie, sesja, CSRF |
| app1 bez zmian (Reklamacje, newLab, raport produkcyjny, KJPG) | działa jak przed zmianą |
| Porty: Compose 127.0.0.1:8080, aplikacje 8001–8009 | bez kolizji |
| PostgreSQL rdzenia obok systemowego PostgreSQL 17 | bez kolizji: baza rdzenia nie ma portu na hoście |
| Limity pamięci wszystkich kontenerów rdzenia | ustawione |
| Aplikacje lab po zmianie | 9 z 9 odpowiada tak samo jak przed zmianą |

## Decyzje (Paweł Mazek, 02.12.2026)

1. **PostgreSQL rdzenia bez portu na hoście.** Baza jest dostępna tylko w sieci Compose, a systemowy PostgreSQL 17
   zostaje na `127.0.0.1:5432`. Dostęp do bazy rdzenia: `docker compose exec postgres psql`. To spełnia warunek
   „bez kolizji z PostgreSQL 17” bezpieczniej niż drugi port.
2. **Limity pamięci** w nakładce Canexpolu: PostgreSQL 1 GB, Redis 256 MB, nginx 128 MB. api, worker i ClamAV
   mają limity z rdzenia (1,6 GB, 1,5 GB, 2 GB). Suma limitów około 7 GB z 8 GB; to górne granice, nie rezerwacja.
3. **Intranet otwarty od razu**, chroniony tylko logowaniem rdzenia, bez dodatkowego hasła w nginx.

## Układ ruchu

| Adres | Brama systemowa (nginx na lab, :80) | Cel |
|---|---|---|
| intranet.canexpol.redai.pl | blok `intranet.conf` | Compose `127.0.0.1:8080` → nginx rdzenia → api |
| app1.canexpol.redai.pl i każda inna nazwa | blok `reklamacje.conf` (domyślny, bez zmian) | Reklamacje 8001, ścieżki /newlab/, /raport-produkcyjny/, /kjpg/ |

HTTPS kończy się u redAi (certyfikat do 28.02.2027, ZAD-034). Brama przekazuje nagłówek `X-Forwarded-Proto`
od redAi bez zmian, tak jak app1. Rdzeń rozpoznaje po nim HTTPS, więc ciasteczka sesji i CSRF mają flagę Secure.

## Co zmieniono na lab

| Element | Zmiana |
|---|---|
| `/etc/nginx/sites-available/intranet.conf` (+ dowiązanie w `sites-enabled`) | nowy blok `server` dla intranet.canexpol.redai.pl, według wzoru rdzenia `deploy/nginx/intranet.conf.example` bez części TLS: nagłówki bezpieczeństwa (nosniff, Referrer-Policy, X-Frame-Options), limit plików 50 MB, czas odpowiedzi 160 s |
| `/srv/intranet-dev/rdzen/.env` | `DJANGO_ALLOWED_HOSTS` + intranet.canexpol.redai.pl; `DJANGO_CSRF_TRUSTED_ORIGINS` + https://intranet.canexpol.redai.pl (adresy lokalne zostają); `PUBLIC_BASE_URL` = https://intranet.canexpol.redai.pl |
| `/srv/intranet-dev/canexpol/compose.canexpol.yml` | limity pamięci postgres, redis, nginx |
| Kontenery rdzenia | przebudowane `make up` (3 min), log `up-zad032.log`; dane bazy zostały |

Kod rdzenia i `reklamacje.conf` bez zmian.

**Kopia sprzed zmiany:** `~/kopie/20261202-przed-zad032/` na lab: cały `/etc/nginx`, `.env` rdzenia, nakładka compose,
zrzut bazy dev (`baza-dev.dump`) i odpowiedzi aplikacji przed zmianą. Cofnięcie: usunąć dowiązanie `intranet.conf`,
przywrócić `.env` i nakładkę z kopii, `make up`.

## Sprawdzenie

**Z zewnątrz (z internetu, przez HTTPS):**

| Sprawdzenie | Wynik |
|---|---|
| `/` | 200, strona „Intranet”, nagłówki bezpieczeństwa obecne |
| `/healthz` | 200 |
| `/api/v1/accounts/me/` bez logowania | 403 |
| Logowanie kontem testowym ZAD-030 | 200, potem `/me/` 200 |
| Wylogowanie z tokenem CSRF | 204, potem `/me/` 403 |
| Żądanie z obcej strony (inne Origin) z tokenem | 403 „Origin checking failed” |
| app1: `/`, `/newlab/`, `/raport-produkcyjny/`, `/kjpg/` | 302 do własnych ekranów logowania, jak przed zmianą |

Do testu logowania konto testowe dostało na chwilę losowe hasło, które po teście unieważniono. Hasło nie jest nigdzie zapisane.

**Aplikacje na lab (przed i po zmianie, identycznie):**

| Port | Usługa | Odpowiedź |
|---|---|---|
| 8001 | Reklamacje (reklamacje-api) | 302 |
| 8002–8008 | newlab-brama, newlab-firmy, newlab-surowce, newlab-zaplecze, raport-produkcyjny-brama, raport-produkcyjny-makieta, stany-wapro | 404 albo 401 na `/`, każda tak samo jak przed zmianą |
| 8009 | KJPG (kontrola jakości produktu gotowego, od 02.12.2026) | 302 |
| 8080 | rdzeń Intranetu | 200 |

Opis zadania mówił o 8 aplikacjach; od 02.12.2026 jest ich 9 (doszło KJPG na 8009), sprawdzone wszystkie.

## Zasoby po zmianie

| Kontener | Zużycie | Limit |
|---|---|---|
| clamav | 891 MB | 2 GB |
| api | 145 MB | 1,6 GB |
| worker | 73 MB | 1,5 GB |
| postgres | 55 MB | 1 GB |
| redis | 7 MB | 256 MB |
| nginx | 7 MB | 128 MB |

Maszyna: RAM używany 2,3 GB z 8 GB (dostępne 5,9 GB), swap 85 MB (budowa obrazów), dysk 14 GB z 80 GB.

## Otwarte

- Nakładka compose (z limitami) i `GNUmakefile` dalej leżą tylko na lab; przeniesienie do repozytorium wdrożenia: ZAD-009 projektu 86.
- Blok nginx `intranet.conf` jest konfiguracją maszyny lab, nie rdzenia; przy przejściu na serwer produkcyjny powstaje od nowa ze wzoru rdzenia.
- Administrator techniczny z migracji rdzenia jest w stanie „zaproszony”, a poczta dev idzie na konsolę: zaproszenie nie wyjdzie mailem.
  Pierwsze prawdziwe konta to osobne zadanie.
