<!--
opis: Protokół instalacji Dockera i Compose na lab i testów zgodności z dev FEBO
rodzaj: wynik
zadanie: ZAD-029
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: km2FundamentWdrozeniaGotowy
zmiana: 30.11.2026, km2FundamentWdrozeniaGotowy
status: do akceptacji
slowa: docker, compose, lab, dev, srodowisko, febo, postgresql
-->
# Docker na maszynie lab (ZAD-029)

Data: 30.11.2026. Maszyna: `canexpol-lab` (kontener LXC, Ubuntu 24.04, 4 vCPU, 8 GB RAM, 8 GB swap).

## Co zainstalowano

| Składnik | Wersja | Źródło |
|---|---|---|
| Docker Engine | 29.10.1 | oficjalne repozytorium Docker dla Ubuntu |
| Docker Compose (wtyczka) | 5.8.1 | jw. |
| Buildx, containerd | z pakietu | jw. |

Sterownik dysku `overlayfs`, cgroup v2 ze sterownikiem systemd: ten sam układ co na zwykłym VPS.

## Testy

| Test | Wynik |
|---|---|
| Uruchomienie kontenera | działa |
| Własna sieć Compose (blokada z dawnego `febo-lab`) | działa: kontener łączy się z PostgreSQL 17 w innym kontenerze po nazwie |
| Port kontenera wystawiony tylko na `127.0.0.1` | działa |
| Limit pamięci kontenera (`deploy.resources.limits`) | działa |
| Internet z kontenera (pobieranie pakietów) | działa |
| 8 działających aplikacji (porty 8001–8008) i `app1` | odpowiadają tak samo jak przed instalacją |

Zagnieżdżanie po stronie redAi nie było potrzebne.

## Stan maszyny po pracy

- Dysk: 6,3 GB z 80 GB zajęte; obrazy testowe usunięte.
- Logowanie SSH tylko kluczem (hasło wyłączone już wcześniej).
- Strefa czasu hosta zostaje UTC: zmiana dotknęłaby harmonogramów 8 działających aplikacji. Kontenery Intranetu
  dostaną strefę w swojej konfiguracji (ZAD-030).
- Kopia stanu sprzed instalacji (reguły zapory, lista pakietów, odpowiedzi aplikacji): `~/kopie/20261130-przed-docker/` na lab.

## Co przeszło do innych zadań

- Brama nginx dla Intranetu (nazwa `intranet.canexpol.redai.pl`, przekazanie do Compose na `127.0.0.1:8080`):
  ZAD-032, po potwierdzeniu adresu przez redAi (ZAD-034).
- Uruchomienie rdzenia: ZAD-030.
