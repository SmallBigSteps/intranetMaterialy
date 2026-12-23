<!--
opis: Przepusty sieciowe Intranetu FEBO, wersja 1.2 (23.12.2026): dopisany FW-052, bezpośredni tunel środowiska deweloperskiego (OVH) do LogTMS, poza siecią FEBO.
rodzaj: zalozenie
rozmowa: ZAD-026 Tunel i adres NAT
zmiana: 23.12.2026, ZAD-026 Tunel i adres NAT
status: roboczy
slowa: siec,przepusty,porty
instancja: febo
-->
# Przepusty sieciowe — Intranet FEBO

**Wersja:** 1.2 · **Data:** 23.12.2026 · **Dotyczy:** wdrożenia Intranetu FEBO na serwerze lokalnym
**Przygotował:** redAi / Small Big Steps · **Adresat:** pewne.it (administracja infrastruktury)

Kolumny z adresami IP pozostawiono puste — uzupełnia je administrator infrastruktury po nadaniu
adresacji. Numeracja prowadzona z przerwami, żeby dało się dopisywać wiersze bez przenumerowania
całości.

**Zmiany w wersji 1.2 (23.12.2026):** dopisany FW-052, czyli bezpośredni tunel środowiska deweloperskiego
(OVH) do LogTMS. Wiersz ma charakter ewidencyjny: nie wymaga zmian na zaporze FEBO.

**Zmiany w wersji 1.1 (18.12.2026):** FW-050 obejmuje także port 3307 (replika produkcyjna LogTMS);
w FW-050/051 wpisany adres LogTMS w tunelu; FW-070 i jego opis w punkcie 4 uwzględniają bezpośredni
tunel środowiska deweloperskiego (OVH) do LogTMS, poza siecią FEBO.

---

## 1. Czego dotyczy zestawienie

Cztery maszyny wirtualne w jednym nowym VLAN-ie przeznaczonym dla aplikacji, poza siecią serwerową.

| Maszyna | Rola | Pamięć | Wątki | Internet |
|---|---|---|---|---|
| `febo-prod-app` | Aplikacja produkcyjna: nginx, aplikacja, worker, scheduler, Redis | 8 GB | 6 | tylko przez pośrednika |
| `febo-prod-db` | PostgreSQL 17 produkcji | 12 GB | 4 | brak (poza aktualizacjami — patrz FW-032) |
| `febo-test-app` | Aplikacja testowa oraz budowanie wersji | 8 GB | 4 | tylko przez pośrednika |
| `febo-test-db` | PostgreSQL 17 środowiska testowego | 6 GB | 2 | brak (poza aktualizacjami — patrz FW-032) |

System na wszystkich czterech maszynach: **Debian 13**. Baza: **PostgreSQL 17** wraz z rozszerzeniem
wektorowym, oba z podstawowego zestawu pakietów dystrybucji.

Środowisko deweloperskie **nie stoi w FEBO** — pracuje u dostawcy (redAi) i występuje w tym zestawieniu
wyłącznie w wierszach FW-052, FW-070 i FW-071.

## 2. Zasady, z których wynika ta tabela

1. **Produkcja nie ma dostępu do internetu.** Pobiera wyłącznie gotowe, ponumerowane wersje z rejestru
   obrazów stojącego po stronie FEBO.
2. **Maszyna testowa jest jedyną, która buduje.** Pobiera kod z GitHuba oraz biblioteki i obrazy bazowe —
   w całości przez pośrednika z listą dozwolonych adresów.
3. **Cały ruch wychodzący idzie przez pośrednika.** Żadna maszyna nie ma drogi wprost do internetu.
   Listę dozwolonych adresów prowadzi Mateusz Majchrzak (FEBO).
4. **Systemy źródłowe czytamy wyłącznie przez dedykowane widoki**, kontami tylko do odczytu, osobnymi
   dla produkcji i dla testu. Nigdy z tabel źródłowych.
5. **Do sieci FEBO nie wpuszczamy ruchu z internetu.** Jedyne połączenie wychodzące poza sieć firmy
   (FW-070) zestawia strona FEBO i może je w każdej chwili wyłączyć.
6. **Czego nie ma w tabeli, tego nie potrzebujemy.** Maszyny baz nie widzą sieci biurowej, produkcja
   i test nie mają powodu się widzieć.

## 3. Tabela przepustów

| ID | Źródło / aplikacja | Source IP / subnet | Cel / aplikacja | Destination IP / FQDN | Protokół | Port docelowy | Kierunek | Cel komunikacji | Środowisko | Uwagi |
|---|---|---|---|---|---|---|---|---|---|---|
| FW-001 | Sieć biurowa (użytkownicy) |  | `febo-prod-app` |  | TCP | 443 | biuro → APP | Korzystanie z Intranetu | PROD | TLS |
| FW-002 | Sieć biurowa (użytkownicy) |  | `febo-test-app` |  | TCP | 443 | biuro → TEST | Odbiór wersji przed wdrożeniem | TEST | TLS |
| FW-003 | Stacja Mateusza (wydzielony adres) |  | `febo-prod-app` |  | TCP | 22 | admin → APP | Administracja, wdrożenia | PROD | Jedyny adres z dostępem SSH |
| FW-004 | Stacja Mateusza (wydzielony adres) |  | `febo-test-app` |  | TCP | 22 | admin → TEST | Administracja, budowanie wersji | TEST | Jedyny adres z dostępem SSH |
| FW-005 | Paweł Mazek, przez OpenVPN do sieci FEBO |  | `febo-prod-app` |  | TCP | 22 | admin → APP | Administracja zastępcza, ciągłość | PROD | Adres z puli VPN, najlepiej przypisany na stałe |
| FW-006 | Paweł Mazek, przez OpenVPN do sieci FEBO |  | `febo-test-app` |  | TCP | 22 | admin → TEST | Administracja zastępcza, ciągłość | TEST | Adres z puli VPN, najlepiej przypisany na stałe |
| FW-010 | `febo-prod-app` |  | `febo-prod-db` |  | TCP | 5432 | APP → DB | PostgreSQL: dane i kolejka zadań | PROD | Brak ruchu zwrotnego inicjowanego przez bazę |
| FW-011 | `febo-test-app` |  | `febo-test-db` |  | TCP | 5432 | TEST → DB | PostgreSQL: dane i kolejka zadań | TEST | Brak ruchu zwrotnego inicjowanego przez bazę |
| FW-020 | `febo-test-app` |  | Rejestr obrazów |  | TCP | 443 | TEST → rejestr | Publikowanie zbudowanych wersji | TEST | Zapis, z uwierzytelnianiem |
| FW-021 | `febo-prod-app` |  | Rejestr obrazów |  | TCP | 443 | APP → rejestr | Pobieranie zatwierdzonych wersji | PROD | Tylko odczyt |
| FW-030 | `febo-test-app` |  | Pośrednik (Squid) |  | TCP | 3128 | TEST → proxy | Budowanie: GitHub, biblioteki, obrazy bazowe; zewnętrzne API; aktualizacje systemu | TEST | Port do potwierdzenia |
| FW-031 | `febo-prod-app` |  | Pośrednik (Squid) |  | TCP | 3128 | APP → proxy | Zewnętrzne API lokatorów, wysyłka poczty przez Microsoft Graph, aktualizacje systemu | PROD | Bez dostępu wprost do internetu |
| FW-032 | `febo-prod-db`, `febo-test-db` |  | Pośrednik (Squid) |  | TCP | 3128 | DB → proxy | Wyłącznie aktualizacje Debiana | PROD/TEST | Wiersz odpada, jeśli maszyny baz są łatane w inny sposób |
| FW-033 | Pośrednik (Squid) |  | Internet | lista dozwolonych adresów | TCP | 443 | proxy → internet | Wyłącznie adresy z listy | PROD/TEST | Listę prowadzi Mateusz Majchrzak |
| FW-040 | `febo-prod-app` |  | Optima (MS SQL) |  | TCP | 1433 | APP → SQL | Odczyt dedykowanych widoków | PROD | Konto tylko do odczytu, bez tabel źródłowych |
| FW-041 | `febo-test-app` |  | Optima (MS SQL) |  | TCP | 1433 | TEST → SQL | Odczyt dedykowanych widoków | TEST | Osobne konto, te same zasady |
| FW-050 | `febo-prod-app` |  | LogTMS (MySQL), przez tunel | 10.90.10.1 | TCP | 3306, 3307 | APP → LogTMS | Odczyt danych spedycyjnych; 3307 = replika produkcyjna LogTMS | PROD | Tunel IPsec site-to-site FEBO ↔ LogTMS, działa od 18.12.2026 |
| FW-051 | `febo-test-app` |  | LogTMS (MySQL), przez tunel | 10.90.10.1 | TCP | 3306 | TEST → LogTMS | Odczyt danych spedycyjnych | TEST | Osobne konto; ten sam tunel co FW-050 |
| FW-052 | Środowisko deweloperskie (OVH), przez tunel | jeden adres /32 w tunelu, nadaje administrator LogTMS | LogTMS (MySQL) | 10.90.10.1 | TCP | 3306 | dev → LogTMS | Odczyt dedykowanych widoków w bazie `febo` | DEV | Planowany. Osobny tunel IPsec OVH (57.131.138.172) ↔ LogTMS, poza siecią FEBO; oba końce konfiguruje administrator LogTMS. Bez zmian na zaporze FEBO. Osobne konto, tylko do odczytu |
| FW-060 | Wszystkie cztery maszyny |  | DNS wewnętrzny |  | UDP/TCP | 53 | maszyny → DNS | Rozwiązywanie nazw | PROD/TEST | Dwa serwery |
| FW-061 | Wszystkie cztery maszyny |  | Serwer czasu |  | UDP | 123 | maszyny → NTP | Synchronizacja czasu | PROD/TEST | Warunek działania drugiego składnika logowania |
| FW-062 | Stacja Mateusza, Paweł Mazek przez OpenVPN |  | Wszystkie cztery maszyny |  | ICMP | — | admin → maszyny | Diagnostyka | PROD/TEST |  |
| FW-070 | Punkt końcowy tunelu w FEBO |  | Środowisko deweloperskie (OVH) | 57.131.138.172 | do uzgodnienia | do uzgodnienia | FEBO → dev | Zestawienie tunelu, inicjowane wyłącznie od strony FEBO; wyłącznie na potrzeby FW-071 | DEV | Np. WireGuard; nic nie jest wpuszczane z internetu. Dostęp dev do LogTMS nie idzie przez FEBO (bezpośredni tunel OVH ↔ LogTMS, FW-052) |
| FW-071 | Środowisko deweloperskie redAi (przez tunel) |  | Optima **testowa** (MS SQL) |  | TCP | 1433 | redAi → SQL test | Odczyt dedykowanych widoków | DEV | Wyłącznie instancja testowa, konto tylko do odczytu |
| FW-080 | Serwer kopii zapasowych |  | Maszyny objęte kopią |  |  |  |  | Wykonanie kopii zapasowych | PROD/TEST | Do uzupełnienia przez administratora infrastruktury |

## 4. Pozycje wymagające rozstrzygnięcia

**FW-032 — aktualizacje maszyn baz danych.** We wcześniejszej korespondencji deklarowaliśmy, że maszyny
baz nie mają ruchu wychodzącego w ogóle. Skoro cały ruch wychodzący prowadzimy przez pośrednika, trzeba
wybrać jedno z dwojga: albo maszyny baz sięgają przez niego po poprawki Debiana, albo są łatane w inny
sposób i wiersz zostaje wykreślony. Decyzja należy do administratora infrastruktury.

**FW-070 i FW-071 — droga do środowiska deweloperskiego.** To jedyne połączenie wychodzące poza sieć
FEBO. Powód: środowisko deweloperskie stoi u dostawcy (OVH) i musi widzieć **testową** instancję Optimy,
żeby integracja powstawała na realnym kształcie danych. Połączenie zestawia strona FEBO; z internetu nie
otwiera się nic do środka, a wyłączenie tunelu jest jednostronną decyzją FEBO.

Tunel FW-070 służy wyłącznie Optimie testowej (FW-071). Środowisko deweloperskie łączy się z LogTMS
osobnym tunelem bezpośrednio między OVH a LogTMS (FW-052), a nie przez sieć FEBO (zalecenie pewne.it z 18.12.2026:
bez dodatkowych opóźnień i bez obciążania łącza FEBO). Ten tunel nie wymaga przepustów po stronie FEBO.

**FW-080 — kopie zapasowe.** Kopie pozostają w gestii administratora infrastruktury, więc kierunek
i porty uzupełnia on. Po naszej stronie: zrzut logiczny bazy wykonywany codziennie o 01:30, przed
kopią całych maszyn, oraz zasada „najpierw pliki, potem baza" przy odtwarzaniu.

**Rejestr obrazów.** Zakładamy osobną usługę z uwierzytelnianiem, dostępną po HTTPS, o pojemności około
40 GB, przechowującą kilka ostatnich wydań. Maszyna testowa ma do niej prawo zapisu, produkcyjna
wyłącznie odczytu.
