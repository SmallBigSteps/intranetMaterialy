<!--
opis: Notka zadania kodu ZAD-375: https://github.com/SmallBigSteps/intranet/compare/main...zad-375-sprzatanie-dysku
rodzaj: wynik
zadanie: ZAD-375
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-375 Sprzątanie dysku dev
zmiana: 09.12.2026, ZAD-375 Sprzątanie dysku dev
status: do akceptacji
instancja: febo
-->
# ZAD-375: Sprzątanie dysku dev (zmiana w kodzie)

- PR: https://github.com/SmallBigSteps/intranet/compare/main...zad-375-sprzatanie-dysku
- Co zmieniono: make deploy po udanym wystawieniu uruchamia nowy cel make disk-clean: usuwa obrazy bez nazwy, przycina nieużywaną pamięć budowania do 10 GB i ostrzega przy mniej niż 10 GB wolnego. Na dev ręcznie usunięto 28 starych obrazów po testach (dysk 90% -> 77%).
- Jak sprawdzić: Po scaleniu: na dev git pull i make deploy; na końcu wyjścia linia 'Disk: N GB free' (albo WARNING poniżej 10 GB). Ręcznie: make disk-clean w /home/ubuntu/febo-intranet.
