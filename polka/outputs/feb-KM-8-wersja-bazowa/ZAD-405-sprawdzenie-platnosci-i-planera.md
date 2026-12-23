<!--
opis: Sprawdzenie Płatności i Planera z zasadami ról dla każdego z PR #367: obie spełniają, bez zmian w kodzie.
rodzaj: wynik
zadanie: ZAD-405
kamien: KM-8 Wersja bazowa
rozmowa: ZAD-405 Płatności i Planer po ZAD-398
zmiana: 23.12.2026, ZAD-405 Płatności i Planer po ZAD-398
status: do akceptacji
instancja: febo
-->
# ZAD-405: Płatności i Planer a zasady ról „dla każdego”

**Wynik:** obie aplikacje spełniają zasady z PR #367 (ZAD-398). Zmiany w kodzie nie są potrzebne.
Sprawdzono 23.12.2026, tylko odczytem: kod obu repozytoriów i baza rejestru na dev.

## Sprawdzone wersje

| Co | Wersja |
|---|---|
| Powłoka na dev | `da194fe` (v1.5.0), zawiera `7a30512` i PR #367 |
| Płatności, `febo-platnosci` | `main` `91cfbed`, ta sama na dev |
| Planer, `febo-planer` | `main` `068b025`, ta sama na dev |

## Zasady

| Zasada | Płatności | Planer |
|---|---|---|
| Rola nadawana każdemu (`auto_grant`) | brak | brak |
| Droga przez `implies` od roli „dla każdego” do `all` | brak | brak |
| Decyzja `everyone_sees_all` | niepotrzebna | niepotrzebna |
| `max_data_class` | `commercial` | `commercial` |
| Zadania do roli „dla każdego” (BR-TSK-033) | brak | brak, nie tworzy zadań |

## Role z pełnym zakresem

Wszystkie są nadawane imiennie:

- Płatności: `payments.operator`, `payments.viewer`, `payments.maintainer`
- Planer: `planner.user`

Jedyny typ zadania, `payment_writeback_failed` w Płatnościach, trafia do `payments.operator`.

## Stan w rejestrze na dev

| Aplikacja | Manifest | Status |
|---|---|---|
| Płatności | ważny, bez błędu | produkcyjna |
| Planer | ważny, bez błędu | w budowie |

Stan odczytano z bazy rejestru, a nie z ekranu Rejestru aplikacji.

## Na przyszłość

Decyzja `everyone_sees_all` działa tylko przy danych do poziomu `internal`. Obie aplikacje mają
`commercial`, więc rola „dla każdego” z pełnym zakresem spowoduje odrzucenie manifestu, nawet z decyzją.
