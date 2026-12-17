# Blackjack

## 1. Informacje o projekcie

| Parametry | Opis|
|---|---|
| Autor | Michał Kowal |
| Uczelnia | Akademia Górniczo-Hutnicza im. Stanisława Staszica w Krakowie |
| Przedmiot | Projektowanie Systemów Cyfrowych |
| Rok akademicki | 2026/2027 |
| HDL | Verilog |
| Środowisko programistyczne | Active-HDL  |
| Platforma sprzętowa | NEXYS A7 |
| Układ FPGA | XC7A100T |
| Status projektu | Planowany |

## 2. Opis projektu

Projekt polega na realizacji cyfrowej wersji gry karcianej Blackjack  na płytce NEXYS A7  w języku Verilog, z wykorzystaniem wyłącznie wbudowanych przycisków, przełączników, diod LED oraz 8-cyfrowego wyświetlacza 7-segmentowego.

Gracz steruje przebiegiem rundy (dobranie karty, pas, nowa gra), układ zlicza punkty z uwzględnieniem zasad gry , a wyniki i aktualny stan rozgrywki są prezentowane na elementach płytki.

## 3. Wymagania wstępne

### Wymagania funkcjonalne

- [ ] Losowanie wartości kart w trakcie gry oraz obsługa akcji gracza (dobranie karty, pas, rozpoczęcie nowej rundy)
- [ ] Zliczanie punktów zgodnie z zasadami gry (w tym zakończenie tury po osiągnięciu lub przekroczeniu 21 punktów)
- [ ] Prezentacja aktualnego stanu rozgrywki oraz wyniku na elementach płytki
### Funkcje opcjonalne

- [ ] Kontrola liczby wystąpień danej figury w talii (maksymalnie 4 karty danej wartości w rozdaniu)
- [ ] Rozgrywka przeciwko automatycznemu krupierowi

### Wymagania techniczne

- Częstotliwość zegara systemowego: 100 MHz
- Interfejsy wejściowe: wbudowane przyciski i przełączniki płytki NEXYS A7
- Interfejsy wyjściowe: wbudowane diody LED oraz 8-cyfrowy wyświetlacz 7-segmentowy
- Urządzenia peryferyjne zewnętrzne: brak
- Inne ograniczenia: projekt synchroniczny oparty na pojedynczym zegarze systemowym

## 4. Architektura systemu

Projekt zostanie podzielony na moduły odpowiadające głównym zadaniom w układzie: losowaniu/obsłudze kart, sterowaniu przebiegiem gry (automat stanów) oraz wyświetlaniu informacji na płytce.

Opis głównych modułów HDL, ich zadań oraz interfejsów pomiędzy nimi.

| Moduł | Opis |
|---|---|
| `top` | Moduł nadrzędny łączący wejścia/wyjścia płytki z blokami funkcjonalnymi |
| `Losowanie_Kart` | Moduł generujący wartości kart oraz obsługujący ich dostępność |
| `Sterowanie_Gry` | Główny automat stanów sterujący przebiegiem rozgrywki i punktacją |
| `Sterownik_7SEG` | Moduł sterujący wyświetlaczem 7-segmentowym |

## 5. Symulacja i weryfikacja

Opis sposobu weryfikacji działania systemu.

Uwzględnij:
- Opis testbenchy
- Scenariusze symulacji
- Przebiegi czasowe (timing diagrams)
- Oczekiwane i zaobserwowane wyniki
- Wyniki weryfikacji na układzie fizycznym

## 6. Wyniki implementacji FPGA

| Parametr | Wynik |
|---|---|
| Wykorzystanie LUT | TBD |
| Wykorzystanie przerzutników (Flip-flop) | TBD |
| Wykorzystanie Block RAM | TBD |
| Wykorzystanie DSP | TBD |
| Docelowa częstotliwość zegara | TBD |
| Najgorszy ujemny zapas czasu (WNS) | TBD |
| Spełnienie ograniczeń czasowych | Tak / Nie |

## 7. Źródła i zasoby zewnętrzne

Lista wszystkich zasobów zewnętrznych wykorzystanych w projekcie:

- Dokumentacja i noty katalogowe (datasheets)
- Noty aplikacyjne (application notes)
- Tutoriale
- Zewnętrzne moduły HDL oraz rdzenie IP
- Inne istotne źródła
