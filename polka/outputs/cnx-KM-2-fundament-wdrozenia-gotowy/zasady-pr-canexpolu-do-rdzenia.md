<!--
opis: Zasady, na jakich zmiany rdzenia z wdrożenia Canexpol trafiają przez PR do SmallBigSteps/intranet: podział zmian, przebieg od gałęzi do scalenia, opis PR, przegląd intranet2.0.
rodzaj: wynik
zadanie: ZAD-027
kamien: KM-2 Fundament wdrożenia gotowy
rozmowa: zad027ZasadyPrCanexpoluDo
zmiana: 02.12.2026, zad027ZasadyPrCanexpoluDo
status: do akceptacji
slowa: PR, pull request, rdzeń, intranet, gałąź, canexpol, przegląd FEBO, make check, scalenie, wdrożenie
instancja: canexpol
-->
# Zasady PR Canexpolu do rdzenia Intranet

Ustalenia z 30.11, 01.12 i 02.12.2026 (decyzje Pawła Mazka, PM rdzenia).
Dla rozmów projektu intranet (Canexpol) i rozmowy intranet2.0 (FEBO).

Rdzeń to repozytorium `git@github.com:SmallBigSteps/intranet.git`: produkt wspólny dla FEBO i Canexpolu,
prowadzony przez intranet2.0. Canexpol zgłasza do niego zmiany wyłącznie przez PR.

## 1. Co idzie do rdzenia

Rozmowa Canexpolu sprawdza to, **zanim utworzy gałąź**.

| Rodzaj zmiany | Dokąd |
|---|---|
| Usterka powłoki albo jej nowa zdolność, która ma sens dla każdej firmy | rdzeń, PR według tych zasad |
| Marka, nazwa systemu, struktura i role, lista aplikacji, ustawienia, łączniki WAPRO i LAB5 | pakiet wdrożenia Canexpolu (projekt 86) |
| Ekrany i logika konkretnej aplikacji (np. Kontrola Jakości) | repozytorium tej aplikacji |

- W zmianie rdzenia nie może być nazwy Canexpolu ani jego danych, marki, ról ze struktury firmy ani łączników.
- **Zmianę mieszaną dzielimy.** Do rdzenia trafia ogólna zdolność (np. nowe ustawienie albo punkt zaczepienia),
  a resztę robimy w pakiecie albo w aplikacji.
- **Gdy nie wiadomo, gdzie zmiana należy:** rozmowa pyta Pawła Mazka, zanim zacznie kodować.
- **Najpierw sprawdzamy, czy rdzeń już tego nie ma:** najnowszy `main`, otwarte PR oraz plan i karty zadań
  intranet2.0 w repozytorium. Poprawka albo zdolność może być już zrobiona albo zaplanowana.

## 2. Przebieg krok po kroku

1. **Zadanie Canexpolu** z rodzajem „kod” w backlogu projektu intranet (zwykle w kamieniu KM-4).
2. **Gałąź `canexpol/zad-xxx-opis`** od najnowszego `origin/main`, w osobnej kopii roboczej (`git worktree`)
   obok kopii głównej w portalu (`projects/intranet/zadxxx`). Kopia główna `projects/intranet/kod` stoi zawsze na `main`
   i nikt w niej nie pracuje.
3. **Commity „Canexpol ZAD-xxx: opis po polsku”.** Prefiks odróżnia nasze numery zadań od numerów FEBO,
   które mają ten sam zakres.
4. **Zmiana zgodna z regułami repozytorium:** `CLAUDE.md` rdzenia, kontrakty w `docs/contract/` i reguły BR.
   Zmiana tego, co sprawdza CI (reguły, `tools/checks/`, `.github/workflows/`), oznacza zawsze przegląd FEBO.
5. **Wysyłka gałęzi z portalu,** bo klucz na `lab` daje tylko odczyt. Wysyłka na `main` jest zablokowana.
6. **`make check` na dev Canexpol (`lab`)**, w osobnej kopii gałęzi, bez ruszania działającego dev. Musi być zielony
   na ostatnim commicie gałęzi. Jeśli po teście zmienił się kod, test robimy jeszcze raz.
7. **Link dla Pawła:** rozmowa podaje link do założenia PR i gotowy opis PR (punkt 3).
   Rozmowa sama nie zakłada PR.
8. **Paweł zakłada PR.** Gdy w opisie jest „przegląd FEBO: tak”, robimy przegląd według punktu 4.
9. **Scalenie:** Paweł Mazek, po zielonym `make check` i, gdy był wymagany, po ocenie „bez uwag” od intranet2.0.
   Rozmowy niczego nie scalają.
10. **Wynik zadania:** `pmo:odloz --pr=<adres PR>`. Zadanie przechodzi na DO AKCEPTACJI.
11. **Po scaleniu:** rozmowa usuwa swoją kopię roboczą (`git worktree remove`). Zmiana dociera do Canexpolu dopiero
    w wydaniu rdzenia, które wdrożenie świadomie przyjmuje (plan wersji rdzenia, ZAD-025), a nie w chwili scalenia.

**Gałąź za `main`.** Gdy przed scaleniem `main` poszedł do przodu, rozmowa scala `origin/main` do swojej gałęzi
(bez nadpisywania historii i bez `push --force`), powtarza `make check` i podaje nowy wynik.
Ta sama zasada obowiązuje dev FEBO: gałąź pokazywana na wspólnym dev musi zawierać aktualny `main`.

## 3. Tytuł i opis PR

Tytuł: **„Canexpol ZAD-xxx: opis po polsku”**. Opis PR, czyli notka dla wdrożeń, ma zawsze ten układ:

```
## Co i dlaczego
<1–2 zdania>. Zadanie Canexpolu: ZAD-xxx (projekt intranet, portal Canexpol).

## Wpływ na wdrożenia
- Łamie zgodność: tak/nie (<co przestaje działać po staremu>)
- Zmiana w pakiecie wdrożenia FEBO / Canexpol: tak/nie (<co trzeba dopisać>)
- Migracja bazy: tak/nie
- Nowe lub zmienione ustawienia: tak/nie (<nazwy>)

## Przegląd FEBO
tak/nie — <obszar: logowanie, role, format aplikacji, dane wspólne, CI i testy>

## make check (dev Canexpol)
<zielony>, <liczba testów>, commit <skrót>

## Jak sprawdzić
<co uruchomić albo kliknąć>
```

Sekcja „Wpływ na wdrożenia” jest materiałem do listy zmian wydania rdzenia (ZAD-025).

## 4. Przegląd przez intranet2.0

**Kiedy jest wymagany:** gdy zmiana dotyka tego, czego używa FEBO: logowania, ról, formatu aplikacji, danych wspólnych
albo tego, co sprawdza CI. W razie wątpliwości przyjmujemy, że przegląd jest wymagany.

1. Rozmowa Canexpolu podaje w opisie PR „przegląd FEBO: tak” i obszar.
2. Paweł wkleja link PR do rozmowy intranet2.0 w portalu FEBO. Rozmowy obu portali nie widzą się nawzajem,
   więc łączy je PM.
3. Rozmowa intranet2.0 pobiera gałąź, robi `make check` u siebie i oddaje ocenę: **„bez uwag”** albo lista uwag.
4. Ocena trafia do komentarza PR albo do notatki zadania Canexpolu.
5. Uwagi poprawia rozmowa Canexpolu na tej samej gałęzi. Po poprawce powtarza `make check`, a ocenę wydaje się od nowa.
6. Scalenie dopiero po ocenie „bez uwag”.

## 5. Czego rozmowy nie robią

- Nie wysyłają niczego na `main`, nie zakładają PR i nie scalają.
- Nie wkładają do rdzenia niczego, co jest właściwe tylko dla Canexpolu.
- Nie podmieniają kodu działającego dev Canexpol na gałąź zadania; test robi się w osobnej kopii.
- Nie używają w tytułach i commitach samego „ZAD-xxx” bez prefiksu „Canexpol”.
